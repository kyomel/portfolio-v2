---
title: "Watermark (Stream Processing)"
termSlug: "watermark-stream-processing"
year: 2026
month: 12
monthName: "December"
day: 25
order: 18
source: "2026/dec-term.md"
sourceUrl: "https://github.com/swegrowthid/daily-term-SE-Growth/blob/main/2026/dec-term.md"
excerpt: "A watermark is a timestamp in event time. The system promises one thing. No more events will arrive with an event time before the watermark. An event before the watermark counts as late data."
---
### Definition:

**A watermark** is a timestamp in event time.
The system promises one thing.
No more events will arrive with an event time before the watermark.
An event before the watermark counts as late data.
The watermark only moves forward.
The watermark never moves backward.

Event time is the time inside the event.
Processing time is the wall clock on the machine.
A window result must not depend on processing time.
Arrival order changes with every network delay.
Event time stays fixed for each event.
The watermark connects the two clocks.
The watermark tells the system when event time is complete enough.

Without a watermark, the system has two bad choices.
Choice one waits for all data.
The result never arrives.
Choice two closes the window by wall clock.
A slow event lands in the wrong window.
The same input gives a different result on each run.

```text
WITHOUT WATERMARK          WITH WATERMARK
═════════════════          ══════════════
┌──────────────────┐       ┌──────────────────┐
│ wall clock 12:01 │       │ WM passes 12:01  │
└────────┬─────────┘       └────────┬─────────┘
         │                        │
         ▼                        ▼
┌──────────────────┐       ┌──────────────────┐
│ late event lands │       │ late event still │
│ in wrong window  │       │ in right window  │
└──────────────────┘       └──────────────────┘
```

Most systems build the watermark with one formula.
The formula is called bounded out-of-orderness.

```text
watermark = max event time seen - bound
```

The bound is a duration.
A bound of 15 seconds allows 15 seconds of disorder.
An event is on time if its event time is at or after the watermark.
An event is late if its event time is before the watermark.

```text
events arrive out of order (event time)
 10:00:10 | 10:00:55 | 10:00:30 | 10:01:20
      │
      ▼
max event time seen     = 10:01:20
minus bound (15 sec)    = 10:01:05   <- watermark
      │
      ▼
watermark passes 10:01:00
window [10:00, 10:01) fires now
event at 10:00:30 arrived before this watermark
that event was late data (see the example below)
```
Late does not always mean dropped.
Allowed lateness decides the next step.

Allowed lateness keeps the window state for a short time.
The window fires when the watermark passes the window end.
Late events inside the lateness window update the result.
Late events after the lateness window leave the window.
The system sends those events to a side output.
A side output is a separate stream for late data.
The team inspects the side output and fixes the source.

One global watermark needs all partitions.
The global watermark is the minimum watermark across partitions.
One slow partition holds back every window.
The state grows while the watermark waits.
An idle partition is the common cause.
A partition with no data sends no new maximum.
Its watermark stops moving.

```text
WITHOUT IDLE HANDLING             WITH IDLE HANDLING
═══════════════════               ═══════════════════
┌────────────────────┐            ┌────────────────────┐
│ phone WM  12:05    │            │ phone WM  12:05    │
│ web   WM  12:04    │            │ web   WM  12:04    │
│ pos   WM  11:00 !  │            │ pos   idle: skip   │
└─────────┬──────────┘            └─────────┬──────────┘
          │                               │
          ▼                               ▼
 global WM = min() = 11:00         global WM = min(active)
 no window fires after 11:00       = 12:04, windows fire
 state grows for hours             pos rejoins on new data
```

The fix marks a source as idle after a timeout.
A common timeout is 30 seconds with no data.
The global watermark skips idle sources.
The source rejoins when new data arrives.
The rejoined data may be late.
Allowed lateness absorbs the late part.

The bound size is a trade-off.
A small bound gives fast results.
A small bound drops more late events.
A large bound gives complete results.
A large bound delays every result.
A large bound also keeps more window state in memory.

```text
bound      result delay    late events    state size
5 sec      fast            many dropped   small
5 minutes  slow            few dropped    large
```

Measure late data before you pick the bound.
Count events per delay bucket.
Pick a bound that covers most normal delay.
Send the rest to the side output.
Do not pick the bound by guess.

One name clash deserves a warning.
Kafka uses "high watermark" for an offset.
A stream watermark is an event-time timestamp.
Same word.
Different object.
Kafka offset watermark orders records in a partition.
Stream watermark orders event time in a window.

Engines such as Apache Flink and Spark Structured Streaming
use this mechanism.
Kafka Streams uses stream-time.
Stream-time follows the latest record timestamp in a task.
The names differ.
The job is the same.
Decide completeness by event time, not by wall clock.

### Example:

A shop computes revenue per minute.
The window is [10:00, 10:01).
The bound is 15 seconds.
Allowed lateness is 60 seconds.
Orders arrive from phones, web, and store terminals.

```text
arrival   event time   max seen   watermark   action
  1       10:00:10     10:00:10   09:59:55    count A ($40)
  2       10:00:55     10:00:55   10:00:40    count B ($25)
  3       10:00:30     10:00:55   10:00:40    C ($10) 10s late
  4       10:01:20     10:01:20   10:01:05    WM >= 10:01:00, fire
  5       10:00:45     10:01:20   10:01:05    D ($15) late, update
  6       10:02:30     10:02:30   10:02:15    WM >= 10:02:00, drop state
  7       10:00:20     10:02:30   10:02:15    E ($99) too late, side output
```

Step 3 shows one late event.
The bound was 15 seconds.
The event arrived 25 seconds behind the newest event.
The watermark already passed its event time.
Allowed lateness keeps the window open.
The event counts in the 10:00 window.

Step 4 fires the window.
The first result is revenue $75.
That number is A + B + C.
40 + 25 + 10 = 75.
The dashboard shows $75 at about 10:01:20 wall time.

Step 5 updates the result.
Event D arrives after the first fire.
Its event time sits inside the lateness window.
The system emits a new result.
The updated revenue is $90.
40 + 25 + 10 + 15 = 90.

Step 6 drops the window state.
The watermark passes window end plus lateness.
10:01:00 + 60 seconds = 10:02:00.
The watermark at 10:02:15 passes that point.
Memory for this window frees at once.

Step 7 loses $99 on purpose.
Event E arrives after the state dropped.
The system cannot update the closed window.
The event goes to the side output.
The team sees a $99 order in the side output.
The team replays the order by hand.
No silent loss occurs.

The numbers in this scenario are illustrative.
Real bounds come from measurement.
Measure the delay distribution first.
Then pick the bound and the lateness.

```text
without watermark                  with watermark
═════════════════                  ══════════════
┌──────────────────┐               ┌──────────────────┐
│ close by wall    │               │ close by WM      │
│ clock 10:01:00   │               │ >= window end    │
└────────┬─────────┘               └────────┬─────────┘
         │                                  │
         ▼                                  ▼
 C and D land in the                C counts, D updates,
 10:01 window, revenue              revenue correct,
 splits across windows              one late order visible
 wrong total, no warning            in the side output
└──────────────────┘               └──────────────────┘
```

One more failure hits the same shop.
At 18:00, one store terminal goes offline.
Its partition watermark stops at 18:00.
The global watermark is the minimum.
The global watermark stops at 18:00.
No window after 18:00 fires.
The dashboard freezes at the 18:00 result.
Window state grows for two hours.

The team marks the terminal idle after 30 seconds.
The global watermark skips the idle partition.
Windows fire again within one minute.
At 20:00 the terminal reconnects.
It sends 40 queued orders at once.
Most orders carry event times before the current watermark.
Allowed lateness absorbs orders from the last minute.
Older orders go to the side output.
The team reconciles 31 orders by hand.
The other 9 orders update live results.

The rule is short.
Use event time for windows.
Advance the watermark with a measured bound.
Keep late state for a short lateness window.
Send very late data to a side output.
Skip idle partitions in the global minimum.
