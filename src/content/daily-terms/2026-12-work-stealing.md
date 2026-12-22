---
title: "Work Stealing"
termSlug: "work-stealing"
year: 2026
month: 12
monthName: "December"
day: 21
order: 14
source: "2026/dec-term.md"
sourceUrl: "https://github.com/swegrowthid/daily-term-SE-Growth/blob/main/2026/dec-term.md"
excerpt: "Work stealing is a scheduling method for parallel work. Each worker owns one deque. A deque accepts and removes items at both ends. The owner removes items from the head end."
---
### Definition:
**Work stealing** is a scheduling method for parallel work.
Each worker owns one deque.
A deque accepts and removes items at both ends.
The owner removes items from the head end.
An idle worker removes items from the tail end.
The idle worker acts as a thief.
The thief takes tasks from a busy worker.

```text
ONE WORKER DEQUE
+------------------------------------------------------------+
| tail (steal end)                head (owner pop end)       |
| C1 -- C2 -- C3 -- ... -- C15 -- C16                        |
+------------------------------------------------------------+
      ^                                      ^
      | thief takes oldest tasks             | owner takes newest task
      +-- steal about half of the tasks -----+
```

A fixed partition creates idle workers.
Each worker owns a fixed range of tasks.
One range can contain heavy tasks.
Other ranges can contain light tasks.
Light workers finish early.
Heavy workers run alone at the end.
The machine wastes capacity during the tail.

```text
NAIVE: FIXED PARTITION
worker   assigned tasks      busy time    result
W1       C1 - C4             4 s          done, then idle ..................
W2       C5 - C8             4 s          done, then idle ..................
W3       C9 - C12            16 s         done, then idle ..........
W4       C13 - C16           48 s         still runs ======================>
makespan = 48 s, and no task can move to an idle worker

WITH WORK STEALING
worker   work over time
W1       C16, then C15 is stolen away at 12 s, then idle
W2       C1 - C8, then steals C13, runs until 20 s
W3       C9 - C12, then idle from 16 s
W4       C14, then steals C15, runs until 24 s
makespan = 24 s, and idle workers take queued tasks
```

Three rules make the deque work:

1. **The owner pops from the head.**
   The head holds the newest task.
   The newest task sits in cache.
   The newest task often relates to the work the owner just ran.
   The owner continues with good cache locality.
2. **The thief steals from the tail.**
   The tail holds the oldest tasks.
   The oldest tasks are usually large and independent.
   The owner has not touched the tail tasks for a long time.
   The thief causes little cache damage to the owner.
3. **The thief takes about half of the tasks.**
   One stolen task makes many trips for little gain.
   Half a deque amortizes the lock and the cache cost.
   Half also leaves work for the owner.
   The owner and the thief start useful work at once.

The idle worker loop is short:

1. The worker runs tasks from its own deque.
2. The worker finds an empty deque.
3. The worker picks a victim deque at random.
4. The worker locks the victim deque.
5. The worker steals about half of the tasks from the tail.
6. The worker unlocks the deque and runs the stolen tasks.
7. The worker repeats the loop when the deque empties again.

Random victim choice matters.
All idle workers can wake at the same moment.
Choice without randomness sends every thief to worker one.
Random choice spreads the thieves across workers.
Contention falls and balance improves.

One race needs care.
The owner can pop the last task at the head.
A thief can steal the same task at the tail.
The deque lock allows only one winner.
The loser sees an empty deque and retries.
Each task runs exactly once.

The method has two costs:

- **Task migration.** A stolen task runs on a new core.
  Input data may sit in the other core cache.
  The thief pays a cold-cache cost.
  Steal about half, not one task, to limit the loss.
- **Grain size.** A chunk runs for a short time.
  Very large chunks block stealing.
  An idle worker steals nothing and waits.
  Very small chunks make overhead dominate.
  Lock time and cache loss exceed the useful work.
  Split work into chunks that run much longer than a steal.
  Keep chunks much shorter than the total job.

Work stealing differs from fork-join.
Fork-join creates and splits tasks.
Work stealing moves tasks between workers.
Many runtimes combine both ideas.
Java `ForkJoinPool` workers pop from the own deque.
Idle Java workers steal from the tail of other deques.
The Go scheduler gives each logical processor a local run queue.
An idle logical processor steals runnable goroutines from another queue.
Rust `rayon` also uses work stealing for parallel iterators.

### Example:
A video service builds one preview from 16 thumbnail chunks.
Chunk labels run from C1 to C16.
Chunks C1 to C8 are light.
Each light chunk takes 1 second.
Chunks C9 to C12 take 4 seconds each.
Chunks C13 to C16 are heavy.
Each heavy chunk takes 12 seconds.
Total work equals 72 worker-seconds.
Four workers run the job.

A fixed partition assigns four chunks to each worker.
Worker one takes C1 to C4 and finishes in 4 seconds.
Worker two takes C5 to C8 and finishes in 4 seconds.
Worker three takes C9 to C12 and finishes in 16 seconds.
Worker four takes C13 to C16 and finishes in 48 seconds.
Three workers idle while worker four runs alone.

The stealing scheduler starts from one deque.
Worker one creates all 16 chunks.
Worker one deque holds C1 at the tail and C16 at the head.
Workers two, three, and four start with empty deques.
Idle workers steal at the start of the job.
The order of the first steals can vary.
One possible order follows:

1. Worker two steals the oldest half, C1 to C8.
2. Worker three steals the oldest half of the rest, C9 to C12.
3. Worker four steals the oldest half of the rest, C13 and C14.
4. Worker one keeps C15 and C16.
5. Worker one pops C16 from the head and runs it.
6. Worker four pops C14 from the head and runs it.

```text
START (t = 0 s), QUEUE SNAPSHOT AFTER THE FIRST STEALS
W1 deque:  C15 (kept)          C16 running (popped from head)
W2 deque:  C1 - C8 light       (runs 0 - 8 s)
W3 deque:  C9 - C12 medium     (runs 0 - 16 s)
W4 deque:  C13 (queued tail)   C14 running (popped from head)
           ^ steal end                   ^ pop end
```

Worker two finishes the light chunks at 8 seconds.
Worker four still runs C14.
Worker four deque holds only C13.
Worker two steals C13 from the tail.
Worker two runs C13 from 8 seconds to 20 seconds.

Worker one finishes C16 at 12 seconds.
Worker four finishes C14 at 12 seconds.
Worker one deque holds only C15.
Worker four becomes idle at the same moment.
Worker four steals C15 in this trace.
Worker four runs C15 from 12 seconds to 24 seconds.
The deque lock lets only one side take C15.
Worker one finds an empty deque and waits.

Worker three finishes at 16 seconds.
No queued task remains.
Chunks C13 and C15 are already running.
Worker three waits until the job ends.
The last chunk ends at 24 seconds.

```text
SCHEDULE (one character = 0.5 seconds, # = busy, . = idle)
     0                8                16               24 s
W1 |########################........................|
W2 |########################################........|
W3 |################################................|
W4 |################################################|
```

Work stealing does not reduce total work.
Total work stays at 72 worker-seconds.
Stealing moves queued work to idle workers.
Makespan falls from 48 seconds to 24 seconds.
The gain comes from the end of the job.
Idle workers remove the long tail.
