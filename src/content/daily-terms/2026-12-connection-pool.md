---
title: "Connection Pool"
termSlug: "connection-pool"
year: 2026
month: 12
monthName: "December"
day: 3
order: 3
source: "2026/dec-term.md"
sourceUrl: "https://github.com/swegrowthid/daily-term-SE-Growth/blob/main/2026/dec-term.md"
excerpt: "A connection pool holds a fixed set of open connections to a database or another service. The practice is called pooling. A client takes a connection from the pool. It runs the query. It returns th..."
---
### Definition:

**A connection pool** holds a fixed set of open connections to a database
or another service. The practice is called pooling. A client takes a
connection from the pool. It runs the query. It returns the connection.
The pool reuses the same connections for every request.

Without a pool, every request repeats the full setup:

1. **TCP connect.** One network round trip.
2. **TLS handshake.** One or two more round trips.
3. **Authentication.** One more round trip.

A fresh connection waits 3 to 5 ms before the first query starts. The
query itself may run in under 1 ms. The setup then costs more than the
work.

```text
WITHOUT A POOL                        WITH A POOL
(open, use, close — repeat)           (connections stay open)
════════════════════                  ════════════════════════════════
┌──────────────────┐                  ┌──────────────────────────────┐
│ new request      │                  │ pool holds 8 connections     │
└────────┬─────────┘                  └──────────────┬───────────────┘
         ▼                                           ▼
┌──────────────────┐                  ┌──────────────────────────────┐
│ TCP connect      │                  │ request 1 takes a connection │
│ TLS handshake    │                  │ request 2 takes a connection │
│ authenticate     │                  │ request 3 takes one          │
└────────┬─────────┘                  └──────────────┬───────────────┘
         ▼                                           ▼
┌──────────────────┐                  ┌──────────────────────────────┐
│ run query        │                  │ query runs on the connection │
└────────┬─────────┘                  └──────────────┬───────────────┘
         ▼                                           ▼
┌──────────────────┐                  ┌──────────────────────────────┐
│ close connection │                  │ connection returns to pool   │
└──────────────────┘                  └──────────────────────────────┘
```

The pool also caps the load. PostgreSQL accepts `max_connections = 100`
by default. Each connection holds memory and a process or a thread. The
database slows down long before it reaches that limit.

The number that matters covers the whole fleet:

```text
fleet connections = pool size × number of instances
```

Ten instances with a pool of 20 each open 200 connections. The database
accepts 100 and rejects the rest. Plan the total before you plan the
pool.

Pool size is a trade-off. A pool that is too small makes requests wait
for a free connection. Latency rises when the load rises. A pool that is
too big adds memory, threads, and context switches on the database. Start
at 2 × CPU cores per pool and measure the wait time.

Two failures come from the pool itself:

- **Leak.** A request takes a connection and never returns it. The pool
  shrinks over hours. The service fails hours later. Log the number
  of free connections and alarm when it falls.
- **Stale connection.** The network or the database closes an idle
  connection. The pool still holds it. The next query on it fails. Test
  the connection when you take it from the pool.

The same shape appears outside databases. Thread pools reuse workers the
same way. HTTP clients hold connections open with keep-alive. The rule is
the same: create the expensive resource once, reuse it, cap the total.

### Example:

**An order API meets a connection limit.** The API runs on 10 cloud
instances in one region. Each instance runs 50 queries per second against
one PostgreSQL database. The database sets `max_connections = 100`.

```text
WITHOUT A POOL                          WITH A POOL (8 per instance)
══════════════════════════════          ══════════════════════════════
┌────────────────────────────┐          ┌────────────────────────────┐
│ second 0: limit is 100     │          │ second 0: 80 connections   │
│ connections, all in use    │          │ open, 20 stay free         │
├────────────────────────────┤          ├────────────────────────────┤
│ second 1: 500 connections  │          │ second 1: same 80, each    │
│ per second arrive          │          │ runs about 6 queries/s     │
├────────────────────────────┤          ├────────────────────────────┤
│ second 2: FATAL: too many  │          │ second 2: same 80, all     │
│ connections for role app   │          │ requests pass              │
└─────────────┬──────────────┘          └─────────────┬──────────────┘
              ▼                                       ▼
              service outage                          all 500 queries pass
```

The pool makes the math fit:

- Fleet total: 10 × 8 = 80 connections, below the limit of 100.
- Load: 500 queries per second spread over 80 connections. Each
  connection serves about 6 queries per second.
- Headroom: 20 connections stay free for administrators and batch jobs.
- Alarm: the service sends an alert when fewer than 3 connections stay
  free for 5 minutes.

The pool adds no capacity. The database still runs 100 connections at
most. The pool adds reuse and a limit on the load.
