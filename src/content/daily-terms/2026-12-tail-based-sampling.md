---
title: "Tail-Based Sampling"
termSlug: "tail-based-sampling"
year: 2026
month: 12
monthName: "December"
day: 18
order: 13
source: "2026/dec-term.md"
sourceUrl: "https://github.com/swegrowthid/daily-term-SE-Growth/blob/main/2026/dec-term.md"
excerpt: "Tail-based sampling decides whether to keep a trace after the request finishes. The collector sees the full trace. It reads latency, error code, and span tags. It then keeps or drops the trace. The..."
---
### Definition:
**Tail-based sampling** decides whether to keep a trace *after* the request finishes. The collector sees the full trace. It reads latency, error code, and span tags. It then keeps or drops the trace. The decision uses the tail of the request. The tail holds the truth.

This differs from head-based sampling. Head sampling decides at the start of the request. The head has no error data yet. The head drops most traces to save cost. A rare error may never enter storage.

Tail sampling flips the choice. Keep a small percent of normal traces. Keep all traces that show error, high latency, or rare paths. You pay to store fewer traces. You still catch the faults that matter.

Three parts carry the work:

1. **Collector.** The collector buffers spans for one trace. A trace ID groups spans from many services. The buffer waits for all spans to arrive. The wait window is short. A common value is 5 to 30 seconds.
2. **Policy chain.** Each policy reads one signal. Latency over p99. HTTP status >= 500. A span tag `checkout.failed = true`. The chain keeps the trace when any policy matches. The chain drops the trace when no policy matches. Order matters. A status policy runs before a probabilistic one.
3. **Release.** The collector writes kept traces to storage. Dropped traces leave memory. No extra copy exists. Buffer memory grows with traffic and wait time. A collector that waits too long uses too much RAM.

```text
HEAD vs. TAIL DECISION POINT
═══════════════════════════════

HEAD-BASED (decision at start, no error yet)
┌──────────┐    ┌──────────┐    ┌──────────┐
│ request  │───▶│ sample?  │───▶│ run      │
│ starts   │    │ roll 5%  │    │          │
└──────────┘    └────┬─────┘    └────┬─────┘
                     │               │
                95% dropped   trace may hold error
                here          but storage never sees it

TAIL-BASED (decision at end, full trace known)
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ request  │───▶│ run      │───▶│ buffer   │───▶│ policy:  │
│ starts   │    │ all spans│    │ trace ID │    │ error?   │
└──────────┘    └──────────┘    └──────────┘    │ slow?    │
                                                └────┬─────┘
                                                     │
                                              error ──▶ keep 100%
                                              p99  ──▶ keep 100%
                                              normal──▶ keep 1%
```

Why it works: errors are rare. Normal traces are many. A fixed 1% head sample keeps 1 error in 100. A tail rule keeps 100 errors in 100. The storage cost stays similar. The signal density for debugging rises by two orders of magnitude.

The trade-off is cost in the collection tier:

- **Memory.** The collector holds all spans for every trace until the wait timer fires. Burst traffic fills memory fast. Size the pool for peak, not average.
- **Network.** Every service sends every span to the collector. Head sampling sends only 5%. Tail sampling sends 100%. The bill moves from storage to network and compute in the collector tier.
- **Wait for late spans.** A span that arrives after the decision leaves no trace. Set `decision_wait` long enough for the slowest service. Set it short enough to keep memory low. A common start is 10s for web, 30s for async jobs.
- **Single decision point.** The tail collector must see all spans for one trace. A collector behind a simple round-robin load balancer may split one trace across two nodes. Both nodes drop it. Use consistent hashing on trace ID, or a two-tier collector: gateway fans in, processor decides per trace ID.

```text
COLLECTOR TIERS WITH HASHED ROUTING

  svc A ─┬─▶┌──────────┐
         │  │ gateway  │  receives all spans
  svc B ─┼─▶│ (stateless)  hashes by trace ID
         │  └────┬─────┘
  svc C ─┘       │
                 ▼
         ┌───────────────┐
         │ processor     │  buffer 10s, one trace ID lives here
         │ policy chain  │  error → keep, slow → keep, else 1%
         └───────┬───────┘
                 │
            keep ▼
         ┌───────────────┐
         │ storage       │  Jaeger / Tempo / vendor
         └───────────────┘
```

Relation to other patterns: Trace Sampling covers head and tail together. Tail sampling complements Structured Logging and Correlation ID. A kept trace shows every service in the path. A dropped trace falls back to logs and metrics.

### Example:
A checkout API receives 10,000 requests per minute. Error rate is 0.5%. p99 latency is 800 ms. Normal latency is 120 ms. The team stores traces in Tempo. A full day of all traces costs $1,000. Budget allows $100 per day.

Without tail sampling, the team uses 10% head sampling. Storage costs $100. But the kept set holds only 5 errors per minute. An error that hits one payment method once per hour appears once, or never. Debugging needs ten deploys to catch it.

The team switches to tail sampling. Two policies run in the collector:

- Policy 1: status = ERROR or span tag `payment.failed`. Keep 100%.
- Policy 2: duration > 700 ms. Keep 100%.
- Policy 3: probabilistic 1% for the rest.

```text
10,000 req/min

  ├── 50 errors/min      ──▶ policy 1 → keep 50
  ├── 100 slow/min       ──▶ policy 2 → keep 100
  └── 9,850 normal/min   ──▶ policy 3 → keep 98 (1%)

kept = 248 traces/min  (2.48% of traffic)
cost ≈ $100/day, same as 10% head
errors kept = 100%, vs. 10% before
```

One incident proves the value. At 14:03 a new fraud check adds 600 ms. Latency crosses policy 2. Every slow trace enters storage. The team opens a trace for order `ord-9f3a`. The trace shows `fraud.check` span at 612 ms. The fix is a cache. Before tail sampling, the trace would have been dropped at the head 90% of the time.

The collector config is small:

```yaml
policies:
  - name: errors
    type: status_code
    status_code: ERROR
  - name: slow
    type: latency
    threshold_ms: 700
  - name: baseline
    type: probabilistic
    sampling_rate: 0.01
decision_wait: 10s
```

The rule is short. Send all spans to the tail collector. Keep every trace that shows pain. Keep a small share of the rest. Debug from signal, not from noise.
