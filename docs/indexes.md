# Indexes — Sets & Sorted Sets

Secondary data structures used for deduplication, ranking, and status grouping. These never hold job data directly — only job IDs (or URL hashes).

---

## `jobs:seen` — Set

Stores MD5 hashes of every job URL ever ingested. The primary deduplication mechanism — checked before any job is stored.

```bash
# Check before storing (0 = new, 1 = duplicate)
SISMEMBER jobs:seen {md5(job_url)}

# Mark as seen after storing
SADD jobs:seen {md5(job_url)}

# Total unique jobs ever seen
SCARD jobs:seen
```

**Note:** This set has no TTL — it grows indefinitely. For a personal job search running over months this is fine (~tens of thousands of entries). If needed, it can be pruned manually.

---

## `jobs:all` — Sorted Set

All scored jobs, ranked by AI score. Used to retrieve top matches and drive the Telegram notification threshold.

```bash
# Add job after scoring
ZADD jobs:all 8 "a3f1c2d4"
ZADD jobs:all 5 "b5e2f1a3"

# Top 10 jobs by score (highest first)
ZREVRANGE jobs:all 0 9 WITHSCORES

# All jobs scoring 7 or above
ZREVRANGEBYSCORE jobs:all 10 7

# Remove a job (e.g. when marked as skipped)
ZREM jobs:all "a3f1c2d4"

# Total scored jobs
ZCARD jobs:all
```

---

## `jobs:status:{status}` — Set

Groups job IDs by their current status. One set per status value. Updated by the Go API when a Telegram button is tapped.

**Valid values:** `new` · `interested` · `applied` · `skipped`

```bash
# Move to interested
SADD jobs:status:interested "a3f1c2d4"

# Move to skipped (also remove from ranking)
SADD jobs:status:skipped "a3f1c2d4"
ZREM jobs:all "a3f1c2d4"

# All jobs you marked as interested
SMEMBERS jobs:status:interested

# Count per status
SCARD jobs:status:interested
SCARD jobs:status:applied
SCARD jobs:status:skipped
```

**Note:** A job ID can technically appear in multiple status sets if status is updated more than once. The source of truth for current status is always `HGET job:{id} status`.

---

## Index Relationship Diagram

```
URL arrives
    │
    ├─ SISMEMBER jobs:seen → duplicate → stop
    │
    └─ new:
        ├─ SADD jobs:seen {url_hash}
        └─ RPUSH jobs:queue {id}
                    │
                    ▼ (after Claude scores)
            ZADD jobs:all {score} {id}
                    │
                    └─ score >= 7 → Telegram sent
                                        │
                                   button tapped
                                        │
                    ┌───────────────────┼───────────────────┐
                    ▼                   ▼                   ▼
         SADD jobs:status:   SADD jobs:status:   SADD jobs:status:
              interested           applied              skipped
                                                         + ZREM jobs:all
```
