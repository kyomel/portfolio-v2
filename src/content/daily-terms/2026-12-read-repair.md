---
title: "Read Repair"
termSlug: "read-repair"
year: 2026
month: 12
monthName: "December"
day: 24
order: 17
source: "2026/dec-term.md"
sourceUrl: "https://github.com/swegrowthid/daily-term-SE-Growth/blob/main/2026/dec-term.md"
excerpt: "Read repair fixes stale replicas during a read command. The coordinator reads one record from several replicas. The coordinator compares the version markers. The coordinator returns the newest vers..."
---
### Definition:

**Read repair** fixes stale replicas during a read command. The coordinator reads one record from several replicas. The coordinator compares the version markers. The coordinator returns the newest version. The coordinator writes that newest version back to each stale replica. The read command performs the repair. No separate job scans the database for that record.

Replicas diverge for a simple reason. A write command reaches only some replicas. One replica can stay down during the write. A network split can block one replica. The write still succeeds. The write succeeds after a quorum of replicas confirms it. The replicas outside the quorum keep the old version.

Read repair needs a quorum read. The coordinator contacts R replicas. R is the read quorum size. The coordinator waits for R replies. Each reply carries a version marker. The marker can be a timestamp. The marker can be a version number. The coordinator selects the highest marker. That version is the newest version.

The coordinator then takes two actions. The coordinator returns the newest version to the client. The coordinator sends a repair write to each stale replica. Each stale replica stores the newest version. Later reads find matching versions on those replicas.

```text
WITHOUT READ REPAIR               WITH READ REPAIR
══════════════════════════════    ══════════════════════════════
┌────────────────────────────┐    ┌────────────────────────────┐
│ 1 write reaches 2 of 3     │    │ 1 write reaches 2 of 3     │
│   n3 stays down, keeps v1  │    │   n3 stays down, keeps v1  │
│ 2 read asks n3 only (R=1)  │    │ 2 read asks n2+n3 (R=2)    │
│   n3 returns v1 (old)      │    │   replies: v2 vs v1        │
│ 3 client sees old data     │    │ 3 coordinator returns v2   │
│   n3 never gets fixed      │    │ 4 coordinator repairs n3   │
│ => stale stays forever     │    │ => all replicas hold v2    │
└────────────────────────────┘    └────────────────────────────┘
```

```text
READ REPAIR FLOW (one record)
┌────────────────────────────────────────────┐
│ client sends read for key K                │
└──────────────────┬─────────────────────────┘
                   ▼
┌────────────────────────────────────────────┐
│ coordinator asks R replicas for K          │
│ R = 2, replies: n2=v2, n3=v1               │
└──────────────────┬─────────────────────────┘
                   ▼
┌────────────────────────────────────────────┐
│ compare markers, newest = v2               │
└──────────────────┬─────────────────────────┘
                   ▼
┌────────────────────────────────────────────┐
│ return v2 to client                        │
└──────────────────┬─────────────────────────┘
                   ▼
┌────────────────────────────────────────────┐
│ repair write: send v2 to n3                │
└────────────────────────────────────────────┘
```

Read repair moves cost to the read path. A read contacts R replicas, not one replica. The client waits for R replies. Each stale replica receives one extra write. The system pays this cost during the read. The system avoids a repair scan for hot records. Hot records become consistent through normal reads.

Two modes exist for the repair write. **Blocking** repair waits before the response returns. The coordinator sends the repair write first. The coordinator returns the newest version after the repair writes finish. A later quorum read cannot return an older version. **Background** repair returns the newest version at once. The coordinator sends the repair write after the response. The client waits less time. A fast next read can still reach a stale replica. The next read then repairs that replica again.

Cassandra uses blocking read repair as the default mode. Cassandra checks replica digests first. Matching digests prove equal versions. Different digests trigger a full data fetch and repair. The digest check avoids data transfer when replicas agree.

Read repair has one clear limit. The repair touches only the replicas in the read quorum. The repair touches only the record in the read command. Cold records keep stale copies for a long time. A separate anti-entropy job must scan all records. That job compares replica data in bulk. Read repair alone cannot guarantee full convergence.

The version marker creates one more risk. Last-write-wins trusts timestamps. A wrong clock can mark an old version as newest. The coordinator then returns the old version. The coordinator repairs good replicas with the old version. Correct clocks matter for timestamp based repair.

Read repair fits one pattern well. Reads happen often. Writes happen rarely. Hot records then become consistent through normal traffic. Rare reads leave stale copies in place for longer. Teams pair read repair with a periodic full repair job.

### Example:

A shop profile service stores user phone numbers. The service keeps three replicas for each record. The service uses N=3, W=2, and R=2. A write needs two confirmations. A read needs two replies.

At 10:00, a user changes a phone number. The old number is the version with the lower timestamp. The new number is the version with the higher timestamp. The write reaches replicas n1 and n2. Replica n3 restarts at the same moment. Replica n3 misses the write. The write returns success after two confirmations.

At 10:05, replica n3 finishes the restart. Replica n3 holds the old phone number. No read has touched the record yet. Replica n3 still holds stale data.

At 10:06, the user opens the profile page. The coordinator asks replicas n1 and n3 for the record. Replica n1 returns the new number. Replica n3 returns the old number. The coordinator compares timestamps. The coordinator selects the new number. The coordinator returns the new number to the user. The coordinator sends a repair write to replica n3. Replica n3 stores the new number.

```text
┌────────────────────────────────────────────┐
│ 10:00 user changes phone number            │
│ write reaches n1+n2, n3 is down            │
│ write succeeds with W=2 confirmations      │
└──────────────────┬─────────────────────────┘
                   ▼
┌────────────────────────────────────────────┐
│ 10:05 n3 restarts, holds old number (v1)   │
└──────────────────┬─────────────────────────┘
                   ▼
┌────────────────────────────────────────────┐
│ 10:06 read R=2 asks n1 and n3              │
│ n1=v2 (new), n3=v1 (old)                   │
│ coordinator returns v2, repairs n3         │
└──────────────────┬─────────────────────────┘
                   ▼
┌────────────────────────────────────────────┐
│ 10:07 next read: n2=v2, n3=v2              │
│ versions match, no repair needed           │
└────────────────────────────────────────────┘
```

At 10:07, a support agent opens the same profile. The coordinator asks replicas n2 and n3. Both replicas return the new number. The versions match. No repair write runs. The record is consistent again.

```text
replica  before read   after read
n1       new number    new number
n2       new number    new number
n3       old number    new number (repaired)
```

The path without read repair fails in a visible way. A single replica read can select replica n3. Replica n3 returns the old number. The user sees the old number and reports a failed update. A later read can select replica n1. That read returns the new number. The value flips between reads. The stale copy stays in place until a full repair job runs.

The rule is short. A quorum read finds stale copies. The coordinator returns the newest version. The coordinator fixes the stale copies at once.
