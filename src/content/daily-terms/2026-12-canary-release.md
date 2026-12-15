---
title: "Canary Release"
termSlug: "canary-release"
year: 2026
month: 12
monthName: "December"
day: 14
order: 9
source: "2026/dec-term.md"
sourceUrl: "https://github.com/swegrowthid/daily-term-SE-Growth/blob/main/2026/dec-term.md"
excerpt: "A canary release puts a new version in front of a small part of the traffic first. The team watches health signals on that part. The team raises the share step by step. The team stops or rolls back..."
---
### Definition:

**A canary release** puts a new version in front of a small part of the
traffic first. The team watches health signals on that part. The team
raises the share step by step. The team stops or rolls back at any step.

The name comes from coal mines. Workers carried a small bird into the
mine. The bird reacted to bad air first. The bird warned the workers
early. A canary release does the same job for software. A small cohort
finds the fault first.

Four parts make the release work:

1. **Traffic split.** A router sends a fixed share of requests to the
   new version. The share can be a percent, a region, a device type, or
   a user group.
2. **Health signals.** The team watches error rate, latency percentiles
   (p50, p95, p99), saturation, and crash reports. The team compares
   the new cohort against the old cohort.
3. **Stop rule.** The team defines the stop threshold before the deploy.
   One common rule: error rate above twice the baseline for five
   minutes means rollback starts automatically.
4. **Rollback path.** One action returns all traffic to the old version.
   The team tests this path before the release. An untested rollback
   often fails when the team needs it most.

```text
WITHOUT CANARY                 WITH CANARY RELEASE
all traffic at once            small share first
══════════════════════════     ══════════════════════════
┌────────────────────────┐     ┌────────────────────────┐
│ all users -> v2        │     │ 95% of users -> v1     │
│ v2 has a bug           │     │ 5% of users  -> v2     │
│ error rate hits 20%    │     │ watch error rate       │
│ for every user         │     │ watch latency p99      │
└───────────┬────────────┘     └───────────┬────────────┘
            ▼                                ▼
  users find the bug first       metrics find the bug first
  rollback after damage          rollback before damage
```

The traffic share grows in stages:

```text
v1 100%
   │
   ▼
v1 99% / v2 1% ──▶ v1 90% / v2 10% ──▶ v1 50% / v2 50% ──▶ v2 100%
        │                  │                    │
        └──── any stage fails ───────────────────┘
                              ▼
                    rollback to v1, stop here
```

A canary release differs from two neighbouring practices:

- **Blue-green deployment** flips all traffic to the new environment in
  one switch. Rollback is instant. But the new version meets full
  production load with no warning stage. A canary release gives the
  warning. It runs two versions side by side during the rollout.
- **A/B test** measures user behaviour for a product hypothesis. A
  canary release measures technical health. Both practices split
  traffic. The goal and the decision rule differ: an A/B test keeps the
  variant users prefer, a canary release stops when the error rate
  rises.

Three limits matter:

- **A small cohort hides rare faults.** A bug that strikes one request
  in ten thousand may never appear in a 1% cohort. Each stage must run
  long enough to collect real samples.
- **Code rolls back. Data does not.** A database migration runs
  forward. A code rollback cannot undo a changed schema. The safe
  pattern is expand and contract: add the new column, backfill it,
  switch reads, then drop the old column in a later release.
- **The cohort must resemble real traffic.** One region or one device
  type can miss the fault. A representative split finds faults a
  corner-case split misses.

### Example:

A payments team ships v2 of a checkout service. The change rewrites the
currency conversion. In a previous release, a currency bug reached all
users. Support handled failed checkouts for six hours.

This time the team uses a canary release. The router sends traffic by
percent. The stop rule is automatic: error rate above twice the
baseline for five minutes triggers rollback with no human approval.

```text
┌──────────────────────────────┐
│ deploy v2 to the fleet       │
│ route 1% traffic to v2       │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ watch 30 minutes             │
│ error rate, p99 latency,     │
│ crash reports on 1% cohort   │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ healthy?                     │
│ yes -> 10%, then 50%, 100%   │
│ no  -> stop and roll back    │
└──────────────────────────────┘
```

The stages run as planned:

- **Stage 1, 1% for 30 minutes.** Error rate matches v1. Latency p99
  sits 40 ms above baseline. The team continues.
- **Stage 2, 10% for one hour.** At minute 12, the v2 error rate
  climbs to three times the baseline. The automatic rollback fires.
  All traffic returns to v1 in under a minute.
- **Result.** Users in the 10% cohort saw failures for roughly twelve
  minutes. The other 90% saw nothing. Support received two reports
  instead of a six-hour incident.

The postmortem found the cause. The new conversion code returned a
null currency field for one payment method. The 10% stage caught it.
The team fixed the null case, retested with the same canary plan the
next week, and completed all four stages.

The rule is short: release small, watch real traffic, decide with
numbers, roll back fast.
