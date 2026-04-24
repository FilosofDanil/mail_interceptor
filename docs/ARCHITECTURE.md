# 🏗️ Architecture

## High-Level Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        Railway Project                       │
│                                                             │
│   ┌──────────┐    ┌──────────────┐    ┌─────────────────┐  │
│   │   n8n    │───►│   Go API     │───►│     Redis       │  │
│   │          │◄───│  :8080       │◄───│                 │  │
│   └──────────┘    └──────┬───────┘    └─────────────────┘  │
│         │                │                                  │
└─────────┼────────────────┼──────────────────────────────────┘
          │                │
          ▼                ▼
    ┌──────────┐    ┌──────────────┐
    │ Telegram │    │  Claude API  │
    │   Bot    │    │  (scoring)   │
    └──────────┘    └──────────────┘
          │
          ▼
    ┌──────────┐
    │   You    │
    └──────────┘
```

---

## Data Flow

### 1. Job Ingestion Flow

```
Cron (every hour)
    │
    ▼
n8n fetches job boards
(Indeed RSS, Adzuna API, RemoteOK, etc.)
    │
    ▼
n8n POST /jobs  ──►  Go API
                         │
                         ├─ Check Redis Set jobs:seen (dedup)
                         │   └─ Already seen? → discard
                         │
                         ├─ Generate UUID
                         ├─ Store HMSET job:{id}
                         ├─ Add to Set jobs:seen
                         └─ Push to List jobs:queue
```

### 2. AI Scoring Flow

```
jobs:queue (Redis List)
    │
    ▼
Go API scoring worker (polls queue)
    │
    ▼
POST https://api.anthropic.com/v1/messages
    │
    ▼
Receive score (1–10) + reasons + red flags
    │
    ▼
Update HSET job:{id} score, match_reasons, red_flags
Add to ZSet jobs:all with score as rank
    │
    └─ score >= 7?
           │ YES
           ▼
       Go API → n8n webhook → Telegram message to you
```

### 3. Telegram Notification Flow

```
Go API triggers n8n webhook
    │
    ▼
n8n sends Telegram message:
┌─────────────────────────────────┐
│ 🏢 Company Name                 │
│ 💼 Senior Go Engineer           │
│ 📍 Berlin / Remote              │
│ ⭐ Score: 8/10                  │
│ ✅ Go, remote, good salary      │
│ ⚠️  Requires 8yr experience     │
│                                 │
│ [✅ Interested] [❌ Skip]       │
│ [📩 Apply]                      │
└─────────────────────────────────┘
```

### 4. Reply / Status Update Flow

```
You tap a button in Telegram
    │
    ▼
Telegram sends callback to n8n
    │
    ▼
n8n PATCH /jobs/{id}
    │
    ▼
Go API:
    ├─ Update HSET job:{id} status = "interested" | "skipped" | "applied"
    ├─ Move ID to Set jobs:status:{status}
    └─ Remove from ZSet jobs:all (if skipped)
```

---

## Component Responsibilities

### n8n (Orchestration)
- Cron scheduling for job board polling
- HTTP calls to external job APIs
- Sending Telegram messages
- Listening for Telegram button callbacks
- Routing webhook events to Go API

### Go API — `bot/` (Business Logic)
- Deduplication logic
- Redis read/write operations
- Claude API integration for scoring
- Job status management
- Webhook receiver for n8n events

### Redis (State)
- Single source of truth for all job data
- No SQL database needed
- See [schemas/](../schemas/) for full key design

---

## n8n Workflow Design

Workflow JSON exports live in [`workflows/`](../workflows/). Import them into n8n via **⋯ → Import from file**.

### Workflow 1 — Fetch Jobs (`workflows/fetch-jobs.json`)
```
[Cron: every hour]
    → [HTTP Request: job board API]
    → [Function: normalize job object]
    → [HTTP Request: POST /jobs to Go API]
```

### Workflow 2 — Notify High Score (`workflows/score-notify.json`)
```
[Webhook: /n8n/notify]        ← triggered by Go API
    → [Telegram: send message with inline buttons]
```

### Workflow 3 — Handle Reply (`workflows/telegram-reply.json`)
```
[Telegram Trigger: button callback]
    → [Function: extract job_id + action]
    → [HTTP Request: PATCH /jobs/:id to Go API]
    → [Telegram: confirm message]
```

---

## Security Considerations

- Go API is **not publicly exposed** — only accessible within Railway's private network
- n8n communicates with Go API via private Railway internal URL
- Only n8n's webhook endpoint is public-facing (via Railway domain)
- Redis has no public port — internal only
- All secrets (Claude API key, Telegram token) stored as Railway environment variables
