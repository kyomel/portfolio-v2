---
title: "Knowledge Distillation"
termSlug: "knowledge-distillation"
year: 2026
month: 11
monthName: "November"
day: 30
order: 21
source: "2026/nov-term.md"
sourceUrl: "https://github.com/swegrowthid/daily-term-SE-Growth/blob/main/2026/nov-term.md"
excerpt: "Knowledge distillation trains a small model to copy the behavior of a trained big model. The big model is the teacher. The small model is the student. The teacher stays frozen. Only the student upd..."
---
### Definition:

**Knowledge distillation** trains a small model to copy the behavior of a
trained big model. The big model is the **teacher**. The small model is the
**student**. The teacher stays frozen. Only the student updates its weights.

The method rests on one claim. Knowledge is not only the weight values.
Knowledge is the learned mapping from input to output. So the output
distribution of the teacher carries more than the correct class. It carries
the teacher's view of similarity between classes.

Hinton, Vinyals and Dean published the method in 2015: "Distilling the
Knowledge in a Neural Network" (arXiv:1503.02531). They built on earlier
work by Caruana and colleagues, who regressed a small model on the logits
of a big model. The first use case was simple: take an ensemble of many
networks and reduce it to one network that you can deploy.

HARD LABEL vs SOFT TARGET — what each training signal contains
═══════════════════════════════════════════════════════════════════════════════════════════
NAIVE — one right answer                      PATTERN — the teacher's full distribution

        input: "car next to a truck"                  input: "car next to a truck"
                     │                                              │
                     ▼                                              ▼
  ┌─────────────────────────────────────┐     ┌───────────────────────────────────────────┐
  │ hard label                          │     │ teacher logits, softened at T = 8         │
  │ y = car                             │     │                                           │
  │                                     │     │   car      0.36                           │
  │ loss = -log p(car)                  │     │   truck    0.26   the wrong answers       │
  │                                     │     │   bike     0.24   keep their order        │
  │ every other class is pushed         │     │   carrot   0.14   and their distance      │
  │ down by the same amount             │     │                                           │
  └─────────────────────────────────────┘     │ loss = KL(teacher || student)             │
                     │                        └───────────────────────────────────────────┘
                     ▼                                              │
  student learns "car, nothing else"                                ▼
                                                student learns "car > truck > bike > carrot"

The ratios between the wrong answers are the signal. Hinton's MNIST
example: for one image of a 2, the teacher gives p(3) = 1e-6 and p(7) =
1e-9. For another image of a 2, the order flips. That ratio tells which
2s look like 3s. A hard label discards that information.

THE ORIGINAL NUMBERS — MNIST, Hinton et al. 2015
════════════════════════════════════════════════════════════════════════════════
  network                                test errors
  ─────────────────────────────────────  ───────────
  big net, 2 x 1200 units, dropout                67
  small net, 2 x 800 units, no reg               146
  small net + distillation, T = 20                74

  the distilled small net has 7 errors more than the big one.
  it never saw the jittered translations that taught the big net to
  generalize. it inherited that behavior from the soft targets.

**Temperature makes the signal readable.** Softmax turns logits into
probabilities: q_i = exp(z_i / T) / sum_j exp(z_j / T). T = 1 gives the
ordinary distribution. A larger T shrinks the gaps between logits. The small
probabilities grow, and the order of the classes stays the same.

TEMPERATURE — same logits, two shapes
════════════════════════════════════════════════════════════════════════════════
  logits     car +4.2    truck +1.8    bike +0.9    carrot -3.1

  T = 1      car 0.886   truck 0.080   bike 0.033   carrot 0.001   hard target
  T = 8      car 0.357   truck 0.264   bike 0.236   carrot 0.143   soft target

  the ORDER never changes. the GAPS shrink.
  at T -> infinity every class approaches 1/N.

**The loss has two terms.**

THE LOSS — two terms, one student
════════════════════════════════════════════════════════════════════════════════
  L = a * T^2 * KL( softmax(z_teacher / T) || softmax(z_student / T) )
    + (1 - a) * CE( softmax(z_student) , y_true )

  first term    match the teacher, evaluated at high T
  second term   stay anchored to the true label, at T = 1
  T^2           cancels the 1/T^2 shrink of the soft gradient
  a             Hinton: "considerably lower" weight on term two

  teacher (frozen) --logits--> softmax at T --soft targets--.
                                                                             |
  student          --logits--> softmax at T --soft outputs--+--> soft loss --.
                                                                             |
  student          --logits--> softmax at T=1 --CE with y---- hard loss -----+--> L

Two details are easy to get wrong:

- The gradient of the soft term shrinks as 1/T^2 when T rises. The T^2
  factor cancels that, so the balance between the two terms stays fixed
  while you tune T.
- At high temperature, matching soft targets is the same as minimizing the
  squared difference of logits (with zero-meaned logits). Caruana's logit
  regression is a special case of distillation.

**Temperature has a working range.** Hinton used T between 1 and 20. On
MNIST, a student with 30 units per layer worked best between T = 2.5 and
T = 4. A student with 300 or more units worked well at any T above 8. When
the student is much smaller than the teacher, lower temperatures work better.

**For LLMs the teacher gives you two different things.** One is an output
distribution, which you get only when the teacher exposes logits. The other
is a written trace: the reasoning steps that led to the answer. The trace is
text, so any API teacher can produce it. The two lead to two training loops.

OFF-POLICY vs ON-POLICY — who writes the training data
═══════════════════════════════════════════════════════════════════════════════════════════
OFF-POLICY — teacher writes the answers       ON-POLICY — student writes, teacher grades

        prompts                                       prompts
                     │                                             │
                     ▼                                             ▼
  ┌─────────────────────────────────────┐     ┌─────────────────────────────────────────┐
  │ teacher generates the trace         │     │ student generates its own attempt       │
  │                                     │     │                                         │
  │ filter: keep the correct ones       │     │ teacher grades or repairs it            │
  │                                     │     │                                         │
  │ SFT on the kept traces              │     │ keep, repair, or discard                │
  │                                     │     │                                         │
  │ the student copies one path         │     │ repeat on fresh prompts                 │
  └─────────────────────────────────────┘     └─────────────────────────────────────────┘
                     │                                             │
                     ▼                                             ▼
  gap: the student meets states at              gap closed: the training states
  deploy time that never appeared               come from the student itself
  in its training data

Off-policy distillation is the cheap path. The teacher writes once. The
student trains on those records. DeepSeek-R1 used this path in 2025: the team
took R1's reasoning traces, ran supervised fine-tuning on them, and released
R1-Distill-Qwen and R1-Distill-Llama students from 1.5B to 70B. Their reported
math benchmarks put the distilled students far ahead of similarly sized base
models.

On-policy distillation costs more, because the student generates and the
teacher grades at every step. It closes the gap drawn above: the states the
student trains on are the states it produces itself.

NEIGHBORS — same goal, different tool
════════════════════════════════════════════════════════════════════════════════
  tool              trains?   signal                        typical result
  ────────────────  ────────  ────────────────────────────  ──────────────────────
  quantization      no        none: fewer bits per weight   quality dips a little
  pruning           no        none: remove weights          quality dips a little
  LoRA adapters     small     your labelled data            adapts to one new task
  fine-tune (SFT)   full      human labels                  new behavior, same size
  distillation      full      a teacher model               same behavior, smaller

**The bill and the limits.** The main cost is teacher inference over the
whole transfer set. 50,000 inputs at teacher prices usually cost more than
the student training itself. Filtering and evaluation add to that bill.

The limits appear in this order:

- The student cannot gain capability the teacher does not have. Distillation
  only transfers capability that already exists in the teacher.
- A wrong teacher produces a wrong student, and the student sounds sure of
  itself. Errors inside the teacher's traces are memorized by a model with
  less capacity to question them.
- A closed API teacher exposes no logits. Trace distillation is the only
  option, and you pay for every teacher token.
- Training loss is weak evidence. It measures the student against the
  teacher on the transfer set. Only a held-out eval measures the student
  against reality.
- The eval set must not come from the teacher alone. A teacher-filtered set
  repeats the teacher's blind spots.

**Distillation is the right move when** you must deploy on a small, cheap
or on-device model, you already pay for a big model, and you hold data.
Unlabeled data works, because the teacher supplies the labels.

**Distillation is the wrong move when** you need capability the teacher
lacks, you have no held-out eval, or the teacher's inference bill exceeds
the savings.

### Example:

Scenario: a support desk routes 40,000 tickets a day with a 70B teacher
model. Every ticket gets a category and a two-line reason. The teacher call
costs money and takes 2.9 s at p95. The team must keep quality and cut both.

THE PIPELINE — five steps, step 2 is the filter
════════════════════════════════════════════════════════════════════════════════
  60,000 resolved tickets
  (gold label = the category a human finally set)
                      │
                      ▼
  ┌───────────────────────────────────────┐
  │ 1. teacher reads each ticket          │   off-policy: one pass, teacher frozen
  │    writes category + a 2-line reason  │
  └───────────────────┬───────────────────┘
                      │  60,000 (ticket, teacher trace) pairs
                      ▼
  ┌───────────────────────────────────────┐
  │ 2. filter: keep teacher == gold       │   52,400 kept / 7,600 dropped
  └───────────────────┬───────────────────┘
                      │  52,400 kept pairs
                      ▼
  ┌───────────────────────────────────────┐
  │ 3. SFT the 8B student on kept pairs   │
  └───────────────────┬───────────────────┘
                      │
                      ▼
  ┌───────────────────────────────────────┐
  │ 4. eval on 4,000 held-out tickets     │   student vs gold, teacher vs gold
  └───────────────────┬───────────────────┘
                      │
                      ▼
  ┌───────────────────────────────────────┐
  │ 5. deploy a cascade                   │
  │    student first, teacher if p < 0.6  │
  └───────────────────────────────────────┘

EVAL — 4,000 held-out tickets, modelled numbers
════════════════════════════════════════════════════════════════════════════════
  run                                     accuracy   p95 latency  teacher calls
  ────────────────────────────────────  ──────────  ────────────  ─────────────
  teacher alone                              91.4%         2.9 s           100%
  student after SFT                          86.1%         0.6 s             0%
  student after the gold-label fix           88.9%         0.6 s             0%
  student after the on-policy round          89.7%         0.6 s             0%
  cascade (student first)                    90.9%         0.9 s            22%

  all four student rows are modelled for this scenario. they are not a
  benchmark of a named company.

The student loses 5.3 points against the teacher. Then the eval report
shows where. The team splits accuracy by category:

WHERE THE FILTER HURT — teacher vs gold agreement, modelled
════════════════════════════════════════════════════════════════════════════════
  category       teacher vs gold  pairs kept   effect on the student
  ──────────────────────────────  ──────────   ──────────────────────
  shipping                   96%       8,900   solid
  account                    94%       6,100   solid
  billing                    81%       3,400   thin, biased subset
  fraud                      78%       1,900   thin, biased subset

  the filter keeps only the pairs where the teacher and the gold label
  agree. a category where the teacher is weak keeps few pairs, and the
  student learns that category from the few pairs that remain. the fix:
  use the gold label directly for any category below 90% agreement.
  a human label beats a teacher label.

The second problem appears in week two. The student makes mistakes it
never made in training, because its own wrong states were never in the
transfer set. The team runs one on-policy round:

THE ON-POLICY ROUND — the student's own mistakes enter the data
════════════════════════════════════════════════════════════════════════════════
  10,000 fresh tickets
        │
        ▼
  student writes (category, reason)
        │
        ▼
  teacher grades every pair
        │
        ├── correct                 keep     6,910
        ├── wrong, reason close     repair   1,830    teacher rewrites the reason
        └── wrong, reason wrong     drop     1,260
                                             ──────────
                                             8,740 kept

  second SFT round: 52,400 old + 8,740 new = 61,140 pairs
        │
        ▼
  eval again: 89.7% (modelled), then deploy the cascade

The cascade keeps the teacher in the loop for 22% of tickets. This is the
real shape of the trade. The student handles most tickets. The teacher
handles the hard cases. The team sets one alarm: if the cascade routes more
than 35% of tickets to the teacher, the student has degraded and the eval
set is stale.

What this scenario does not claim. The numbers are modelled from the method
above. They are not a benchmark of a named company. Two costs stay outside
the table: the licence terms of the teacher API, and drift. As the ticket
mix changes, the student's eval set goes stale, so the team re-runs it every
month and keeps one baseline run with the teacher alone.

The punchline: distillation reduces model size, not capability. The teacher
runs once for every example. The student runs on every request. That trade
works when request volume is high and the task stays inside what the
teacher already knows. It fails when the task needs more than the teacher
has.
