---
title: "Log Compaction"
termSlug: "log-compaction"
year: 2026
month: 12
monthName: "December"
day: 15
order: 10
source: "2026/dec-term.md"
sourceUrl: "https://github.com/swegrowthid/daily-term-SE-Growth/blob/main/2026/dec-term.md"
excerpt: "Log compaction is a Kafka retention rule. The rule groups records by key. The rule keeps only the newest value for each key. The rule drops older values with the same key. Time does not decide the..."
---
### Definition:

**Log compaction** is a Kafka retention rule. The rule groups records by
key. The rule keeps only the newest value for each key. The rule drops
older values with the same key. Time does not decide the drop. The key
decides the drop.

Standard retention works by age. Kafka deletes every record older than
the retention time. The log shrinks. The newest state also leaves. A new
consumer starts from an empty log.

Compaction works by key. Kafka keeps the last record for every key.
Kafka drops earlier records with the same key. A new consumer replays
the last record per key only. The consumer rebuilds the current state.
The log keeps current state. The log does not keep history.

```text
RETENTION BY AGE (DELETE POLICY)
════════════════════════════════
topic holds offsets 1000 to 1999
7 days pass
   │
   ▼
Kafka deletes all 1000 records
newest state leaves with them
new consumer starts from empty

RETENTION BY KEY (LOG COMPACTION)
═════════════════════════════════
topic holds offsets 1000 to 1999
key "user-42" appears at offset 1000 and 1800
   │
   ▼
Kafka drops offset 1000, keeps offset 1800
newest state stays in the log
new consumer replays 1 record per key
```

Three parts make compaction work:

1. **Key.** The producer sets a key on each record. Compaction groups
   records by that key. Records with a null key get no grouping. Kafka
   keeps records with null keys. The key must name the entity. Examples:
   user ID, order ID, device ID.
2. **Cleaner.** A background thread does the work. Kafka calls the thread
   the log cleaner. One cleaner thread runs per broker by default. The
   cleaner scans closed segments only. The cleaner never touches the
   active segment. The active segment still receives appends.
3. **Tombstone.** The producer sends a key with a null value. The record
   means "delete this key". Kafka keeps the tombstone for a short time.
   The cleaner then drops the tombstone. Consumers must read the
   tombstone before the drop. A slow consumer can miss the delete. The
   slow consumer then keeps stale state.

```text
producer appends record
       │
       ▼
┌────────────────────┐
│ active segment     │  cleaner never touches this
└─────────┬──────────┘
          │ segment rolls by size or by time
          ▼
┌────────────────────┐
│ closed segments    │  cleaner scans these segments
└─────────┬──────────┘
          ▼
cleaner builds a map: key -> newest offset
          │
          ▼
cleaner rewrites segments, drops old values
          │
          ▼
┌────────────────────┐
│ cleaned segments   │  last value per key stays
└────────────────────┘
```

The cleaner starts only after three gates open:

- **Segment closed.** Records enter a closed segment only after a roll.
  A roll happens at `segment.bytes` or at `segment.ms`. Defaults: 1 GiB
  (1073741824 bytes) or 7 days (604800000 ms). A quiet topic may keep the
  active segment open for days. Old values then stay for days.
- **Enough dirty data.** Kafka calls new records dirty records. The dirty
  ratio compares dirty bytes to all compactable bytes. Cleaning starts
  when the ratio passes `min.cleanable.dirty.ratio`. The default is 0.5.
  The cleaner picks the partition with the highest dirty ratio first.
- **Old enough.** `min.compaction.lag.ms` sets a minimum age. The cleaner
  ignores records younger than this age. The default is 0. Teams set this
  value when consumers need time to read every record first.

One setting adds a deadline. `max.compaction.lag.ms` bounds the wait for
cleaning. The partition becomes a cleaning candidate after this time. The
dirty ratio no longer matters. The default sets no deadline. Compacted
topics also roll the active segment earlier. The roll time is the smaller
value of `segment.ms` and `max.compaction.lag.ms`.

Four guarantees and limits define the rule:

- A consumer at the head of the log sees every record in order.
  Compaction drops only old records. Fast consumers lose nothing.
- Offsets keep gaps after cleaning. Consumers must accept missing offsets.
  Never assume consecutive offsets.
- A tombstone lives only for `delete.retention.ms`. The default is 1 day
  (86400000 ms). A consumer must finish a full replay inside this window.
  The replay starts at offset 0 after a long offline period. The delete
  can vanish before the replay reaches the end.
- Compaction removes history. Audit logs and event replay need history.
  Use age retention for history topics. Use compaction for state topics.
  Split one stream across two topics when you need both state and
  history.

The topic needs one setting to start:

```properties
cleanup.policy=compact
min.cleanable.dirty.ratio=0.5
delete.retention.ms=86400000
min.compaction.lag.ms=3600000
```

### Example:

A profile service stores user profiles in one Kafka topic. The key is
the user ID. The value is the profile record. User 42 changes the name
three times on Monday. User 99 deletes the account on Monday.

```text
offset 1042  key=user-42  value=name "Sari"
offset 1187  key=user-42  value=name "Sari Putri"
offset 1301  key=user-42  value=name "S. Maharani"
offset 1302  key=user-99  value=null  (tombstone)
```

The service restarts on Tuesday. A new consumer instance must rebuild
profile state. The two retention rules give two very different replays.

```text
WITH AGE RETENTION (7 DAYS)
═══════════════════════════
replay reads offset 1042, 1187, 1301, 1302
consumer applies version 1, then 2, then 3
final state correct, replay reads everything
topic keeps every update for 7 days

WITH LOG COMPACTION
═══════════════════
cleaner drops offsets 1042 and 1187
replay reads offset 1301 and 1302 only
consumer applies the last value per key
final state correct, replay reads 2 records
```

The size gap grows with updates. The service holds 2 million users.
Each user updates the profile four times per month. Age retention keeps
about 8 million records per month. Compaction keeps about 2 million
records, one per user. The numbers come from the scenario. Real values
come from measurement.

```text
records kept for 2 million users, 4 updates each

age retention       8,000,000 records
compaction          2,000,000 records
                          │
                          ▼
        compaction size follows key count, not update count
```

The tombstone sets the deadline for slow consumers. The cleaner marks
the tombstone for deletion at cleaning time plus 1 day. A consumer with
an old snapshot must read the tombstone before that moment. A fresh
consumer needs no action. The absent key already means deleted.

```text
Mon 10:00  user 99 deletes account, tombstone at offset 1302
Mon 12:00  cleaner keeps tombstone, marks delete time +24h
Tue 09:00  fresh consumer replays, state has no user 99
Tue 12:00  cleaner drops the tombstone
Wed 09:00  stale consumer replays from Monday snapshot
           tombstone is gone, user 99 stays in state
                      │
                      ▼
           wrong state, delete lost without a warning
```

The team keeps two topics for the profile stream. The `profiles-state`
topic uses compaction. Consumers rebuild current profiles from it. The
`profiles-events` topic uses age retention for 90 days. Audits replay
the full history from it. State stays small. History stays complete.

The rule is short. Compact by key when consumers need current state.
Retain by time when consumers need full history. Split the topics when
you need both.
