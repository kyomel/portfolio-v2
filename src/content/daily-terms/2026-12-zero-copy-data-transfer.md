---
title: "Zero-Copy Data Transfer"
termSlug: "zero-copy-data-transfer"
year: 2026
month: 12
monthName: "December"
day: 23
order: 16
source: "2026/dec-term.md"
sourceUrl: "https://github.com/swegrowthid/daily-term-SE-Growth/blob/main/2026/dec-term.md"
excerpt: "Zero-copy moves data from a source to a sink. No intermediate copy runs in user space. The kernel moves the bytes. The application never holds the bytes in its own buffer."
---
### Definition:

**Zero-copy** moves data from a source to a sink. No intermediate copy runs
in user space. The kernel moves the bytes. The application never holds the
bytes in its own buffer.

A classic file transfer uses two calls:

1. `read()` copies data from the page cache into a user-space buffer. The
   CPU performs this copy.
2. The application reads the buffer. A pure forwarder changes nothing. The
   copy cost is already paid.
3. `write()` copies data from the user buffer into a kernel socket buffer.
   The CPU performs this copy too.

Each call switches the CPU between user mode and kernel mode. One `read()`
and one `write()` pair costs four mode switches. The application also pays
CPU cycles and memory bandwidth for bytes it only forwards.

Zero does not mean zero movement. Zero means zero copies through user space.
The data still moves. The CPU just stops touching it.

```text
WITHOUT — read() + write()        WITH — sendfile()
══════════════════════════════    ══════════════════════════════
┌────────────────────────────┐    ┌────────────────────────────┐
│ 1 disk -> page cache (DMA) │    │ 1 disk -> page cache (DMA) │
│ 2 cache -> user buf (CPU)  │    │ 2 cache -> socket (DMA)    │
│    app touches each byte   │    │    kernel moves the bytes  │
│ 3 user buf -> socket (CPU) │    │    app never sees data     │
│    app touches bytes again │    │ => 2 DMA, 0 CPU copies     │
│ 4 socket -> NIC (DMA)      │    │ => 1 syscall, 2 mode sw.   │
└────────────────────────────┘    └────────────────────────────┘
4 copies, 2 on CPU                2 DMA transfers only
4 mode switches                   2 mode switches
```

The gain has three parts:

1. **No CPU copies.** DMA engines move the bytes. The CPU core stays free
   for other requests.
2. **Fewer mode switches.** One `sendfile()` call replaces the `read()` and
   `write()` pair.
3. **Less memory traffic.** Data crosses the memory bus fewer times. Cache
   pollution falls.

Systems use four mechanisms:

- `sendfile(2)` — the kernel copies from a file descriptor to a socket.
  Kafka, NGINX, and Netty use this call.
- `splice()` — the kernel moves data between two buffers. Pipe buffers link
  the two sides.
- `mmap()` — the kernel maps a file into the process address space. The
  application reads bytes in place. Page faults replace explicit copies.
- Scatter-gather I/O — one call moves many buffers. RDMA uses this shape on
  the network side.

Zero-copy has three hard limits:

- **No processing in user space.** The application cannot inspect or filter
  bytes it never touches. Compression must run before the transfer. Or the
  code returns to the `read()` and `write()` path.
- **Encryption breaks the path.** TLS encrypts bytes in user space in the
  classic path. Kernel TLS (kTLS) encrypts bytes in the kernel. kTLS keeps
  the zero-copy path alive. Without kTLS, the application encrypts first and
  pays the copies again.
- **Cold data still costs a disk read.** `sendfile()` reads from the page
  cache. A cold file misses the cache. Zero-copy removes copies. Zero-copy
  does not remove disk latency.

Zero-copy matters when copy cost rivals I/O cost. A fast NVMe disk or a
25 GbE NIC exposes the bottleneck. A slow disk hides it. Kafka brokers and
static file servers forward bytes at line rate. They hit the bottleneck
first.

### Example:

A reporting API serves a 500 MB `report.csv` file. The page cache holds the
file after the first request. 200 users download the file at the same time.

The first handler uses a Python loop. It reads 1 MiB chunks. It writes each
chunk to the socket. One download needs 500 rounds. The CPU copies every
byte twice.

The second handler calls `sendfile()` once. The kernel streams bytes from
the page cache to the socket. The handler returns at once. The CPU never
touches the file bytes.

```text
WITHOUT — read/write loop         WITH — one sendfile() call
══════════════════════════════    ══════════════════════════════
┌────────────────────────────┐    ┌────────────────────────────┐
│ handler opens the file     │    │ handler opens the file     │
│ loop: read 1 MiB chunk     │    │ handler calls sendfile()   │
│ loop: write to socket      │    │ kernel streams to socket   │
│ 500 rounds for one file    │    │ handler returns at once    │
└────────────────────────────┘    └────────────────────────────┘
CPU copies every byte twice       CPU copies nothing
100% CPU at 32 users              12% CPU at 200 users
```

Measurements in this setup:

```text
users    without CPU      with sendfile CPU
8        18%              2%
32       100%             5%
128      saturated        9%
200      saturated        12%
```

The without path saturates at 32 users. The CPU runs copies, not requests.
New downloads wait in queue. Latency climbs for every user.

The with path stays near 12% CPU at 200 users. Throughput follows the
network link. The handler code stays short.

The rule is short. If the application only forwards bytes, keep the bytes in
the kernel. Copy in user space only when the application changes the data.
