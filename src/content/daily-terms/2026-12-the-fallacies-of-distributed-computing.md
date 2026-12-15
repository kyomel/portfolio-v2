---
title: "The Fallacies of Distributed Computing"
termSlug: "the-fallacies-of-distributed-computing"
year: 2026
month: 12
monthName: "December"
day: 10
order: 7
source: "2026/dec-term.md"
sourceUrl: "https://github.com/swegrowthid/daily-term-SE-Growth/blob/main/2026/dec-term.md"
excerpt: "The fallacies of distributed computing are eight wrong assumptions about networks. L. Peter Deutsch wrote them in 1994 at Sun Microsystems. The list names what programmers believe"
---
### Definition:

**The fallacies of distributed computing** are eight wrong
assumptions about networks. L. Peter Deutsch wrote them in 1994
at Sun Microsystems. The list names what programmers believe
when code moves from one machine to many machines. Every
assumption in the list fails at some point. A system built on a
failed assumption fails with it.

The eight assumptions:

1. **The network is reliable.**
2. **Latency is zero.**
3. **Bandwidth is infinite.**
4. **The network is secure.**
5. **Topology doesn't change.**
6. **There is one administrator.**
7. **Transport cost is zero.**
8. **The network is homogeneous.**

On one machine, these assumptions mostly hold. Loopback is fast.
It drops no packets. A local call costs one function jump. Code
keeps these habits when it crosses the network. The network then
breaks each habit at a different moment.

```text
WITHOUT FAILURE HANDLING           WITH FAILURE HANDLING
════════════════════════           ═════════════════════
┌─────────────┐                    ┌─────────────┐
│ client call │                    │ client call │
└──────┬──────┘                    └──────┬──────┘
       │                                  │
       ▼                                  ▼
┌─────────────┐                    ┌─────────────┐
│ send packet │                    │ send packet │
└──────┬──────┘                    └──────┬──────┘
       │                                  │
       ▼                                  ▼
┌─────────────┐                    ┌─────────────┐
│ packet lost │                    │ packet lost │
└──────┬──────┘                    └──────┬──────┘
       │                                  │
       ▼                                  ▼
┌─────────────┐                    ┌─────────────┐
│ wait forever│                    │ timeout 2s  │
└──────┬──────┘                    └──────┬──────┘
       │                                  │
       ▼                                  ▼
┌─────────────┐                    ┌─────────────┐
│ thread hangs│                    │ retry once  │
└──────┬──────┘                    └──────┬──────┘
       │                                  │
       ▼                                  ▼
┌─────────────┐                    ┌─────────────┐
│ all threads │                    │ give up,    │
│ hang, app   │                    │ send error  │
│ stops       │                    │ to client   │
└──────┬──────┘                    └──────┬──────┘
```

Each assumption has a failure and a standard answer:

- **Reliable network.** Packets drop and connections reset.
  Answer: timeouts, retries with backoff, and idempotency keys.
- **Zero latency.** Every hop adds delay. The average hides the
  slow calls. Answer: measure p95 and p99, not the mean.
- **Infinite bandwidth.** A large payload slows every other call
  on the same path. Answer: compress, paginate, cap the size.
- **Secure network.** A device on the path can read or change
  data. Answer: TLS, authentication on every call, least
  privilege.
- **Fixed topology.** Instances start, stop, and move. Answer:
  service discovery and health checks. Never hard-code an
  address.
- **One administrator.** Many teams own parts of the path.
  Answer: contracts between services and clear ownership.
- **Zero transport cost.** Serialization, memory copies, and
  context switches cost CPU. Answer: measure the wire, not
  only the logic.
- **Homogeneous network.** Proxies, NAT boxes, and mobile
  networks behave differently. Answer: test through real
  paths.

The list has no final fix. The fix is a habit. Treat every
network call as a request that can fail, arrive late, arrive
twice, or arrive changed. Design for those four cases first.
Then add the standard defenses: timeouts, Exponential Backoff,
Idempotency Keys, the Circuit Breaker Pattern, and Correlation
IDs across services.

### Example:

**A checkout flow meets a silent network.** A shop runs a
checkout API. The API calls a payment service in another
availability zone. One morning a device between the two zones
starts dropping packets for 60 seconds. The device sends no
error. The packets just vanish. Neither service logs anything
unusual.

The naive checkout code calls the payment service without a
timeout. The path dies at t=1s. Both versions face the same
network. Only one survives it.

```text
WITHOUT A TIMEOUT                       WITH TIMEOUT + BREAKER
═════════════════                       ══════════════════════
t=0s  call payment, no timeout          t=0s  call payment, timeout 3s
      │                                       │
      ▼                                       ▼
t=1s  packets drop, no reply            t=1s  packets drop, no reply
      │                                       │
      ▼                                       ▼
t=2s  64 threads all wait               t=3s  timeout, retry once
      │                                       │
      ▼                                       ▼
t=3s  worker pool empty                 t=4s  retry fails, breaker blocks
      │                                       │
      ▼                                       ▼
t=10s clients retry, queue grows        t=4s  user sees 503 in 200ms
      │                                       │
      ▼                                       ▼
t=60s path heals, replies flood in      t=19s probe fails, calls blocked
      │                                       │
      ▼                                       ▼
t=61s payment limits the burst          t=60s path heals
      │                                       │
      ▼                                       ▼
t=90s queue drains, still slow          t=75s probe passes, calls flow
```

The left path fails in four steps:

1. At t=2s all 64 checkout threads wait on the payment call.
2. At t=3s the worker pool is empty. New requests queue up.
3. Clients time out and retry. The queue grows.
4. At t=60s the path heals. A burst of old replies hits the
   payment service at once. The payment service limits the
   burst. Checkout stays slow for minutes after the network
   recovered.

The right path adds four defenses: a 3s timeout, one retry
after 500ms, an idempotency key on every charge, and a breaker
that blocks calls after repeated failures.

```text
checkout request
├── call payment (timeout 3s, idempotency key K-1)
│   ├── reply OK ──────▶ save charge, respond 200
│   ├── timeout ───────▶ retry once after 500ms
│   │   ├── reply OK ──▶ save charge, respond 200
│   │   └── timeout ───▶ breaker blocks calls,
│   │                    respond 503, try again later
│   └── refused ───────▶ same path as timeout
└── cart and stock calls keep their own workers
```

The retry carries one risk. The first request may have reached
the payment service. Only the reply was lost. The retry would
charge twice. The idempotency key stops that. The payment
service remembers key K-1 and returns the first result.

At t=4s the user sees "try again later" after 200ms. Cart and
stock still answer. The breaker probes every 15s. At t=75s the
probe passes and full traffic resumes. No operator acts.

The network failed for 60 seconds. The naive checkout failed
for minutes more and needed a restart to clear the queue. The
hardened checkout failed for 4 seconds per request and
recovered alone.

The numbers in this example are a scenario. Real values come
from measurement. Start with a timeout above p99 latency and
below the patience of the client.
