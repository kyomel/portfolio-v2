---
title: "Prompt Caching"
termSlug: "prompt-caching"
year: 2026
month: 12
monthName: "December"
day: 7
order: 4
source: "2026/dec-term.md"
sourceUrl: "https://github.com/swegrowthid/daily-term-SE-Growth/blob/main/2026/dec-term.md"
excerpt: "Prompt caching stores the prefill result of a prompt prefix on the provider side. The next request that starts with the same prefix reads that result. The model skips the work it already did."
---
### Definition:

**Prompt caching** stores the prefill result of a prompt prefix on the
provider side. The next request that starts with the same prefix reads
that result. The model skips the work it already did.

Every LLM request runs two phases:

1. **Prefill.** The model reads all input tokens and builds its internal
   state. Prefill takes most of the time and most of the cost.
2. **Decode.** The model writes the answer, one token at a time.

Prompt caching saves the prefill result of the prefix. The match must
start at the very first token. The cached part costs less and arrives
faster. Prefill runs only on the new tail of the request.

```text
WITHOUT PROMPT CACHING              WITH PROMPT CACHING
(prefill every request)             (prefix read from cache)
══════════════════════════          ═══════════════════════════
┌────────────────────────┐          ┌────────────────────────┐
│ request:               │          │ cache holds:           │
│ [system][tools][q]     │          │ [system][tools]        │
└───────────┬────────────┘          └───────────┬────────────┘
            ▼                                   ▼
┌────────────────────────┐          ┌────────────────────────┐
│ full prefill           │          │ prefix match, 28k tok  │
│ 28k tokens at 1.0×     │          │ read at 0.1× price     │
└───────────┬────────────┘          └───────────┬────────────┘
            ▼                                   ▼
┌────────────────────────┐          ┌────────────────────────┐
│ decode answer          │          │ prefill only 2k new    │
│ next request repeats   │          │ decode answer          │
│ the same prefill       │          │ next request: cache    │
└────────────────────────┘          └────────────────────────┘
```

The rules of the mechanism:

- **Prefix match.** The provider compares tokens from position 1. One
  changed byte near the top invalidates everything after it.
- **Stable first, variable last.** Put the system prompt, tool
  definitions, and shared documents at the start. Put the user input and
  timestamps at the end.
- **Minimum size.** The prefix must be long enough. OpenAI needs 1,024
  tokens, Anthropic 512 on current models, Gemini 4,096. A shorter
  request runs without caching and without an error.
- **Write premium, read discount.** A write costs more than normal
  input. A hit costs a fraction of it. Anthropic: 1.25× for a 5-minute
  lifetime, 2× for 1 hour, hits at 0.1× or lower. OpenAI: 1.25× for
  30 minutes, 2.5× for 12 hours, hits at 0.05× to 0.1×. Gemini caches
  implicitly and adds no write fee, but charges storage for explicit
  caches.
- **Lifetime (TTL).** A cache entry dies after a gap with no hits.
  Anthropic refreshes the TTL for free on every hit. Traffic that stops
  for 5 minutes pays the write again.

The break-even point is early. A 5-minute cache pays for itself after
one hit. A 1-hour cache pays after two hits. Every hit after that is a
direct discount.

The classic failure looks like this:

```text
STABLE PREFIX                      UNSTABLE PREFIX
(cache hits)                       (always misses)
═══════════════                    ═══════════════════
┌───────────────────────┐          ┌───────────────────────┐
│ [system prompt]       │          │ [timestamp, 19:00:01] │
│ [tool definitions]    │          │ [system prompt]       │
│ [shared docs]         │          │ [tool definitions]    │
│ [user question]  ←var │          │ [user question]       │
└───────────┬───────────┘          └───────────┬───────────┘
            ▼                                  ▼
   first 28k tokens stable            first token changes
   cache hit on every call            cache miss on every call
            ▼                                  ▼
      up to 95% off input             caching buys nothing
```

One timestamp at position 1 destroys the whole mechanism. The fix is
to move it below the stable block, or drop it.

Prompt caching is not a response cache. It never skips the model call.
The model still runs and still writes a new answer. It only reuses the
read phase of the input. To skip the call itself, you need a different
tool: a response cache with an explicit invalidation rule.

### Example:

A support team runs a chat assistant. The system prompt, tool
definitions, and product documentation add up to 24k tokens. The app
sends 60 requests per minute during business hours. The model is priced
at $2.00 per million input tokens, $2.50 per million for a 5-minute
cache write, and $0.10 per million for a cache hit.

```text
WITHOUT CACHING (ONE HOUR)           WITH CACHING (ONE HOUR)
═══════════════════════════          ═════════════════════════
60 requests/min × 24k tokens         first request: write 24k
= 86.4M tokens per hour              every later request: hit
            │                                    │
            ▼                                    ▼
86.4M × $2.00/MTok                   86.4M × $0.10/MTok
= $172.80 per hour                   = $8.70 per hour
            │                                    │
            ▼                                    ▼
8h workday: $1,382                   8h workday: $70
```

The numbers line up:

- Without caching: 86.4M tokens × $2.00 = $172.80 per hour.
- With caching: one write of 24k tokens at $2.50 = $0.06. The remaining
  ~86.4M tokens at $0.10 = $8.64. Total ≈ $8.70 per hour.
- Saving: about 95%, or roughly 20× cheaper.

The flow of one request:

```text
┌──────────────────────┐
│ app builds request   │
│ stable block first   │
└──────────┬───────────┘
           ▼
┌──────────────────────┐     miss (first call or
│ provider checks      │────▶ TTL expired): full
│ prefix against cache │     prefill, pay write
└──────────┬───────────┘
           │ hit
           ▼
┌──────────────────────┐
│ read prefix at 0.1×  │
│ refresh TTL free     │
│ prefill the tail     │
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ decode answer        │
└──────────────────────┘
```

Two habits keep the hit rate high:

1. Measure it. Log the cached-token count on every response. A hit rate
   near zero means the prefix changes between calls. Find the change.
2. Order the prompt by stability. System prompt, then tools, then
   shared documents, then conversation history, then the user's words.
   Anything that changes on every call goes last.

The team in this example first saw a hit rate of 4%. The cause was a
`generated_at` field inside the system prompt. They moved it to the end
of the request. The hit rate went to 96% in one deploy, and the hourly
bill fell from $172.80 to $8.70.
