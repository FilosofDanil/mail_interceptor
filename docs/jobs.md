# `job:{id}` — Hash

The core data object. One hash per job, keyed by UUID.

## Fields

| Field | Type | Example |
|---|---|---|
| `id` | string | `a3f1c2d4-e5b6-7890-abcd-ef1234567890` |
| `title` | string | `Senior Go Engineer` |
| `company` | string | `Acme GmbH` |
| `url` | string | `https://example.com/job/123` |
| `source` | string | `adzuna`, `remoteok`, `indeed` |
| `location` | string | `Berlin / Remote` |
| `salary` | string | `€70,000–€90,000` |
| `description` | string | Full job description text |
| `score` | int | `8` |
| `match_reasons` | string | `Go, remote, startup` |
| `red_flags` | string | `Requires 10yr experience` |
| `status` | string | `new`, `interested`, `applied`, `skipped` |
| `created_at` | int64 | Unix timestamp |

## TTL

30 days. Set on creation, not renewed on update.

```
EXPIRE job:{id} 2592000
```

## Commands

```bash
# Write
HSET job:a3f1c2d4 title "Senior Go Engineer" company "Acme" \
     url "https://..." source "adzuna" location "Berlin" \
     score 0 status "new" created_at 1714000000
EXPIRE job:a3f1c2d4 2592000

# Read
HGETALL job:a3f1c2d4
HGET job:a3f1c2d4 score

# Update score after AI scoring
HSET job:a3f1c2d4 score 8 match_reasons "Go, remote" red_flags ""

# Update status
HSET job:a3f1c2d4 status "interested"
```

## Status Lifecycle

```
new → (scored by Claude) → new (with score populated)
                                │
                    ┌───────────┼───────────┐
                    ▼           ▼           ▼
               interested    skipped     applied
```
