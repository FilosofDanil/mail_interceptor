# 🗄️ Redis Schemas

Redis is the sole storage layer — no SQL database. All state is managed through Redis data structures.

## Key Design Principles

- Keys use `namespace:identifier` format
- All job data lives in Hashes at `job:{uuid}`
- Sets and Sorted Sets provide indexing and deduplication
- Lists act as simple FIFO queues
- TTL is applied to job hashes to auto-expire old listings (30 days)

## Files

| File | Contents |
|---|---|
| [jobs.md](./jobs.md) | `job:{id}` Hash — the core job data model |
| [queues.md](./queues.md) | `jobs:queue` List — scoring queue |
| [indexes.md](./indexes.md) | Sets and Sorted Sets — dedup, ranking, status grouping |

## Quick Reference

```
job:{id}               → Hash      Full job object
jobs:seen              → Set       URL hashes for deduplication
jobs:all               → ZSet      All jobs ranked by AI score
jobs:queue             → List      Jobs waiting to be scored
jobs:status:{status}   → Set       Job IDs grouped by status
```
