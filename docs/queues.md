# `jobs:queue` — List

A FIFO queue of job IDs waiting to be scored by the Claude API. The Go scoring worker uses a blocking pop so it reacts instantly when new jobs arrive.

## Behaviour

- Jobs are pushed to the **right** (`RPUSH`) on ingestion
- The scoring worker pops from the **left** (`BLPOP`) — blocking until an item is available
- If the worker crashes mid-processing, the job ID is lost from the queue (acceptable for this use case — it will simply remain unscored with `score = 0`)

## Commands

```bash
# Enqueue a job after storing it
RPUSH jobs:queue "a3f1c2d4"

# Scoring worker — blocks until a job is available (timeout: 0 = forever)
BLPOP jobs:queue 0

# Check how many jobs are waiting
LLEN jobs:queue

# Peek at the next job without removing it
LINDEX jobs:queue 0

# View entire queue (for debugging)
LRANGE jobs:queue 0 -1
```

## Go Worker Pattern

```go
for {
    result, err := rdb.BLPop(ctx, 0, "jobs:queue").Result()
    if err != nil {
        // handle error, retry after backoff
        continue
    }
    jobID := result[1]
    go scoreJob(ctx, jobID)
}
```

## Notes

- Only one queue exists — all sources feed into the same `jobs:queue`
- The worker runs as a goroutine started in `bot/main.go` at startup
- Scoring is best-effort; unscored jobs (`score = 0`) are simply not notified via Telegram
