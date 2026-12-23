---
title: "Sliding Window"
termSlug: "sliding-window"
year: 2026
month: 12
monthName: "December"
day: 22
order: 15
source: "2026/dec-term.md"
sourceUrl: "https://github.com/swegrowthid/daily-term-SE-Growth/blob/main/2026/dec-term.md"
excerpt: "Sliding Window keeps one contiguous segment of an array or a string alive at a time. Two pointers mark the segment. left marks the start. right marks the end. The code adds an element at the right..."
---
### Definition:

**Sliding Window** keeps one contiguous segment of an array or a string
alive at a time. Two pointers mark the segment. `left` marks the start.
`right` marks the end. The code adds an element at the right edge. The
code removes an element at the left edge. The code keeps one running
state for the whole segment. The state is usually a sum or a frequency
table.

The naive method checks every segment. A segment is a subarray or a
substring. It recomputes the state for each segment from zero. One
segment of length `k` costs `O(k)`. All segments cost `O(n * k)`.
Many variants cost `O(n^2)`.

Sliding Window does each step once. The first window covers `k`
elements. Each next window drops one element and adds one element.
The update costs `O(1)`. All windows cost `O(n)`. Each element enters
once. Each element leaves once. The two pointers never move backward.

```text
NAIVE — recompute every window        SLIDING WINDOW — update one edge
n = 6, k = 3                          n = 6, k = 3 (fixed size)
═══════════════════                   ════════════════════════════════
┌─────────────────────────┐           ┌─────────────────────────────┐
│ [2][4][5] sum = 11      │           │ [2][4][5] sum = 11          │
│  [4][5][1] sum = 10     │           │  drop 2, add 1: 11-2+1 = 10 │
│   [5][1][6] sum = 12    │           │  drop 4, add 6: 10-4+6 = 12 │
│    [1][6][3] sum = 10   │           │  drop 5, add 3: 12-5+3 = 10 │
│ recompute: 4 x 3 read   │           │ 4 windows, 6 reads total    │
└─────────────────────────┘           └─────────────────────────────┘
      O(n * k)                              O(n)
```

The pattern has two shapes.

**Fixed-size window.** The length `k` stays constant. Build the first
window. Slide it one step at a time. Use this shape for questions like
"maximum sum of any subarray of length k".

**Variable-size window.** The length changes. Grow the window with
`right`. Shrink the window with `left` while the window breaks a rule.
Use this shape for questions like "longest substring with at most k
distinct characters" or "smallest subarray with sum at least S".

```text
FIXED WINDOW (k = 3)                  VARIABLE WINDOW (at most 2 distinct)
════════════════════                  ════════════════════════════════
array: 2 4 5 1 6 3                    text:  a b a c a b
       [2 4 5] sum 11                       [a b a]   ok, 2 distinct
        [4 5 1] sum 10                     [a b a c] invalid, 3 distinct
         [5 1 6] sum 12                    shrink left: [b a c] ok
          [1 6 3] sum 10                   grow right again...
answer: max = 12                        answer: longest valid length
length never changes                    length grows and shrinks
```

```text
NAIVE (nested loop)                   SLIDING WINDOW (one pass)
═══════════════════                   ═══════════════════════════
for left in range(n):                 right = 0
  for right in range(left, n):        for right in range(n):
    check segment                 -->   add a[right] to the state
    O(n^2) total                          while state breaks rule:
                                            remove a[left]; left += 1
                                          O(n) total: each index moves
                                          forward at most n times
```

The method works only under one condition. Enlarging the window must
not make a valid segment invalid in the wrong direction. The formal
name is monotonicity. If the condition grows with `right`, the code
can shrink from `left` until the condition holds again. `left` never
needs to move backward, so the total cost stays linear.

Two cases break the method:

- **Negative numbers.** A sum can fall when the window grows. The
  shrink loop then misses the answer. Use prefix sums with a data
  structure such as a deque or a sorted set instead.
- **Non-contiguous answers.** The method only sees contiguous segments.
  A scattered set of elements needs a different tool.

The neighbor patterns look similar but differ in one point:

- **Two pointers (opposite ends).** `left` and `right` move toward
  each other or away from each other. The window is not a segment
  that slides.
- **Prefix sum.** The code answers any segment sum in `O(1)` from a
  precomputed table. Sliding Window needs only `O(1)` extra space
  and works on a stream.

### Example:

A shop tracks revenue per day for 30 days. The team asks one question.
Which 7-day span earned the most money? Each value is one day revenue
in thousands of rupiah.

```text
value: 120  85 150  90 240 110 130  95 160 140  75 180 105 125
```

**Naive path.** The team checks all 24 spans of length 7. Each check
sums 7 values. Total reads: 168. The best span is days 15 to 21, sum
1180, only after all checks finish.

**Sliding Window path.** The code builds the first window, days 1 to 7.
Sum = 120+85+150+90+240+110+130 = 925. Then the code slides:

```text
window        drop day out   add day in   new sum   best so far
days 1-7      -              -            925       925
days 2-8      120 (day 1)    95 (day 8)   900
...
days 9-15     110 (day 8)   150 (day 15)  1090
days 10-16    95  (day 9)   175 (day 16)  1170
days 11-17    160 (day 10)  200 (day 17)  1210  <-- new best
days 15-21    ...            ...          1180
```

Each slide reads only two values to update. Total reads: 30, not 168.
The answer is days 11 to 17 with sum 1210.

```text
NAIVE (all 24 windows)               SLIDING WINDOW (one pass)
═══════════════════════              ════════════════════════════
┌─────────────────────────┐          ┌──────────────────────────────┐
│ for each start (24):    │          │ build days 1-7: sum = 925    │
│   sum 7 values each     │          │ drop day 1, add day 8        │
│ total reads = 168       │          │ ... one update per slide     │
│ best = days 15-21: 1180  │          │ best = days 11-17: 1210      │
└─────────────────────────┘          └──────────────────────────────┘
 O(n * k) = O(210) worst               O(n) = O(30), 1 sum kept
```

The same shape solves the variable case. A log service keeps the
shortest time span that contains at least 100 error events. The code
grows `right` over the event list. It counts errors in the window.
While the count reaches 100, it records the span length, then moves
`left` forward and drops one event. `left` only moves forward, so the
scan stays linear even with 1 million events.

The rule is short. Keep one segment. Update two edges. Never recompute
the middle.
