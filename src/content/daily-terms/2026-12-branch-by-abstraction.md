---
title: "Branch by Abstraction"
termSlug: "branch-by-abstraction"
year: 2026
month: 12
monthName: "December"
day: 17
order: 12
source: "2026/dec-term.md"
sourceUrl: "https://github.com/swegrowthid/daily-term-SE-Growth/blob/main/2026/dec-term.md"
excerpt: "Branch by Abstraction replaces a large code branch with a small abstraction layer. You add the abstraction. You move callers to use it. You swap implementations behind it. You remove the old code...."
---
### Definition:
**Branch by Abstraction** replaces a large code branch with a small abstraction layer. You add the abstraction. You move callers to use it. You swap implementations behind it. You remove the old code. The trunk stays mergeable the whole time.

It solves the long-lived branch problem. A feature branch that lives for weeks diverges from main. Merge conflicts grow. Tests rot. Release blocks. Branch by abstraction keeps all work on main. The switch happens at runtime, not at merge time.

The steps are strict and small:

1. **Create the abstraction.** Wrap the old code with an interface. The interface name covers both old and new behavior. All current callers go through it.
2. **Add the new implementation.** Write the new code as a second implementation of the same interface. Keep the old one as default. Both implementations live in main.
3. **Migrate callers.** Move one caller at a time to the new path. Each move is a small merge. A feature flag can control the choice. Tests cover both paths.
4. **Remove the old path.** Delete the old implementation and the flag. The abstraction may stay or go. Main never held a long branch.

```text
WITH LONG-LIVED BRANCH             WITH BRANCH BY ABSTRACTION
a weeks-long merge risk            small safe steps on main
═══════════════════════            ════════════════════════════════
┌───────────────────┐              ┌──────────────────────────────┐
│ main    ──────────│─ ─ ─ ─ ─     │ main                         │
│        ╱          │              │  ┌─────────────┐             │
│ branch ╲ payment  │ old+new mix  │  │ abstraction │──▶ old impl  │
│         ╲  v2     │ = conflict   │  └─────────────┘──▶ new impl  │
│          ────────▶│ merge late   │         │      (flag selects) │
└───────────────────┘              │         ▼                     │
       │                           │   migrate caller 1            │
       ▼                           │   migrate caller 2            │
 big merge, many conflicts         │   delete old impl             │
 tests break together              └──────────────────────────────┘
```

Why it works: the abstraction decouples the caller from the change. The flag decouples deploy from release. Complexity moves from git history into code, where tests can catch it. The cost is one extra interface and temporary duplication. The gain is continuous integration. Teams can ship other work while the migration runs.

Three rules keep it safe:

- Keep the abstraction thin. One method, not a framework.
- Keep both implementations passing the same contract tests. If the contract lacks tests, write them first.
- Remove the old path quickly. A flag left for months becomes Feature Flag Debt (see day entry for Feature Flag Debt).

Relation to other patterns: Strangler Fig Pattern replaces a whole system at the edge. Branch by Abstraction replaces a component inside one codebase. Both use routing behind an interface.

### Example:
A monolith processes payments through class `OldPaymentProcessor`. You need to replace it with `NewPaymentProcessor` that supports 3D Secure 2. The team has 12 services that call the processor. A branch for 3 weeks would block all payment fixes.

You apply the pattern in one week:

Day 1: create `PaymentProcessor` interface with method `charge()`. Make `OldPaymentProcessor` implement it. Change all 12 call sites to depend on the interface. Merge. No behavior changes.

```text
Day 1 — Introduce abstraction
┌──────────────┐      ┌────────────────────┐
│ checkout API │─────▶│ PaymentProcessor   │  interface
└──────────────┘      └─────────┬──────────┘
                                │
                                ▼
                      ┌────────────────────┐
                      │ OldPaymentProcessor│  only impl
                      └────────────────────┘
```

Day 2-3: add `NewPaymentProcessor` that implements the same interface. Add flag `use_new_payment`. Wire the factory: if flag is on, return new. Else return old. Deploy. Flag off in prod. Contract tests run both impls.

Day 4: migrate callers with flag on in staging. Test one flow at a time. Checkout → new. Refund → old, then new. Each step is a 20-line PR.

Day 5: flag on for 5% of prod traffic. Metrics compare success rate. No diff in error rate. Increase to 100%. Delete `OldPaymentProcessor` and the flag. Remove the interface if only one impl remains, or keep it for future payment methods.

```text
Day 2-5 — Parallel impls with flag
┌──────────────┐      ┌────────────────────┐      ┌──────────────────┐
│ checkout API │─────▶│ factory            │──┬──▶│ Old impl         │
└──────────────┘      │ if flag on → new   │  │   └──────────────────┘
                      │ else → old         │  └──▶│ New impl         │
                      └────────────────────┘      └──────────────────┘
                               │
                      contract tests assert same output
                      for same input on both impls

Day 5 — Cleanup
┌──────────────┐      ┌────────────────────┐
│ checkout API │─────▶│ NewPaymentProcessor│  single path
└──────────────┘      └────────────────────┘
         flag removed, old code deleted, trunk always green
```

Result: main stayed deployable every day. No merge conflict with other teams. Rollback was a flag flip, not a code revert.
