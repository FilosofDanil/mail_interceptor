# 🚀 Implementation Steps

A phased approach — each phase is independently useful and testable before moving on.

---

## Phase 1 — Go API Foundation

**Goal:** Running Go API that can store and retrieve jobs in Redis.

### Steps

**1.1 Initialize the project**
```bash
mkdir job-search-bot && cd job-search-bot
mkdir -p bot workflows schemas docs deploy env .github/workflows
cd bot
go mod init github.com/yourname/job-search-bot
go get github.com/redis/go-redis/v9
go get github.com/google/uuid
```

**1.2 Define the Job model** (`bot/models/job.go`)
```go
type Job struct {
    ID           string `json:"id"`
    Title        string `json:"title"`
    Company      string `json:"company"`
    URL          string `json:"url"`
    Source       string `json:"source"`
    Location     string `json:"location"`
    Salary       string `json:"salary"`
    Description  string `json:"description"`
    Score        int    `json:"score"`
    MatchReasons string `json:"match_reasons"`
    RedFlags     string `json:"red_flags"`
    Status       string `json:"status"`
    CreatedAt    int64  `json:"created_at"`
}
```

**1.3 Implement Redis store** (`bot/store/redis.go`)
- `SaveJob(job Job) error`
- `GetJob(id string) (Job, error)`
- `ListJobs(status string) ([]Job, error)`
- `UpdateStatus(id string, status string) error`
- `IsDuplicate(urlHash string) bool`
- `EnqueueForScoring(id string) error`

**1.4 Implement HTTP handlers** (`bot/handlers/jobs.go`)
- `POST /jobs` — receive job from n8n, dedup, store, enqueue
- `GET /jobs` — list jobs with optional `?status=` and `?min_score=` filters
- `PATCH /jobs/:id` — update status
- `GET /health` — Railway health check

**1.5 Wire up `bot/main.go`**
- Connect to Redis via `REDIS_URL` env var
- Register routes
- Start HTTP server on `PORT` env var (default `8080`)

**✅ Test:** `curl -X POST localhost:8080/jobs -d '{"title":"Go Dev","company":"Acme","url":"https://example.com"}'`

---

## Phase 2 — AI Scoring

**Goal:** Each stored job gets automatically scored by Claude.

### Steps

**2.1 Implement scoring handler** (`bot/handlers/score.go`)
- Background goroutine that runs `BLPOP jobs:queue`
- On each pop, calls Claude API with job description
- Parses response into `score`, `match_reasons`, `red_flags`
- Updates job hash in Redis
- Adds to `jobs:all` sorted set

**2.2 Define your scoring prompt**
```
Score this job posting 1-10 based on these personal criteria:
- Primary skills: Go, Redis, REST APIs, Docker
- Preferred: remote or Berlin-based
- Minimum salary: €60,000
- Preferred: startup or scale-up (< 500 employees)
- Negative: requires > 7 years experience

Job:
Title: {title}
Company: {company}
Location: {location}
Salary: {salary}
Description: {description}

Respond ONLY with valid JSON:
{
  "score": 8,
  "match_reasons": ["Go", "remote", "startup"],
  "red_flags": ["requires 10yr experience"]
}
```

**2.3 Add `ANTHROPIC_API_KEY` to environment**

**✅ Test:** Post a job and verify `HGET job:{id} score` is populated in Redis.

---

## Phase 3 — n8n Setup on Railway

**Goal:** n8n is running and can reach the Go API internally.

### Steps

**3.1 Deploy n8n on Railway**
- Go to `railway.com/deploy/n8n`
- Deploy the simple single-instance template
- Set a persistent volume for SQLite at `/home/node/.n8n`
- Set env vars:
  - `N8N_ENCRYPTION_KEY` = random 32-char string
  - `N8N_HOST` = your n8n Railway URL
  - `WEBHOOK_URL` = `https://your-n8n.up.railway.app`

**3.2 Connect n8n to your Go API**
- In n8n, the Go API is reachable at Railway's internal URL
- Set `GO_API_URL` env var in n8n: `http://go-api.railway.internal:8080`

**3.3 Build Workflow 1 — Fetch Jobs**
- Add a `Cron` node (every hour)
- Add `HTTP Request` node → Indeed RSS or Adzuna API
- Add `Function` node to normalize the job object
- Add `HTTP Request` node → `POST {{$env.GO_API_URL}}/jobs`
- Export workflow JSON → save to `workflows/fetch-jobs.json`

**✅ Test:** Trigger workflow manually, check Redis for new job keys.

---

## Phase 4 — Telegram Integration

**Goal:** High-scoring jobs arrive in your Telegram.

### Steps

**4.1 Create a Telegram Bot**
- Message [@BotFather](https://t.me/BotFather) on Telegram
- Run `/newbot`, follow prompts
- Save the bot token

**4.2 Get your Chat ID**
- Message your bot once
- Visit `https://api.telegram.org/bot{TOKEN}/getUpdates`
- Copy your `chat.id`

**4.3 Add Telegram credentials to n8n**
- In n8n → Credentials → New → Telegram API
- Paste bot token

**4.4 Build Workflow 2 — Notify High Score**
- Trigger: `Webhook` node (Go API will POST here when score ≥ 7)
- Action: `Telegram` node → send message with inline keyboard
- Export workflow JSON → save to `workflows/score-notify.json`

**4.5 Update Go API to trigger notification**
- After scoring, if `score >= 7`, POST to n8n webhook with job data

**4.6 Build Workflow 3 — Handle Reply**
- Trigger: `Telegram Trigger` node (listens for button callbacks)
- `Function` node: extract `job_id` and `action` from callback data
- `HTTP Request` node: `PATCH {{$env.GO_API_URL}}/jobs/{{job_id}}`
- `Telegram` node: send confirmation message
- Export workflow JSON → save to `workflows/telegram-reply.json`

**✅ Test:** Trigger a score ≥ 7 job, verify Telegram message arrives, tap a button, verify Redis status updates.

---

## Phase 5 — CI/CD

**Goal:** Pushing to `main` automatically deploys the Go API to Railway.

### Steps

**5.1 Add Railway token to GitHub Secrets**
- Railway dashboard → Account → Tokens → Create
- GitHub repo → Settings → Secrets → `RAILWAY_TOKEN`

**5.2 Add `RAILWAY_SERVICE_ID` to GitHub Secrets**
- Found in Railway service settings URL

**5.3 Create `.github/workflows/deploy.yml`**
- See [Deployment](../deploy/DEPLOYMENT.md) for the full file

**5.4 Push to main and verify**
- Check GitHub Actions tab for green builds
- Verify Railway shows new deployment

**✅ Test:** Make a small change, push, watch it deploy automatically.

---

## Phase 6 — Add More Job Sources

Once the pipeline is stable, expand sources:

| Source | Method | Notes |
|---|---|---|
| Indeed | RSS feed | `indeed.com/rss?q=golang&l=Berlin` |
| Adzuna | REST API | Free tier, good EU coverage |
| RemoteOK | JSON API | `remoteok.com/remote-jobs.json` |
| Arbeitsagentur | REST API | Official German job market |
| HN Who's Hiring | RSS / scrape | Monthly thread, high quality |

Each source = one additional n8n workflow branch, feeding the same `POST /jobs` endpoint.

---

## Development Tips

- Use `redis-cli monitor` locally to watch all Redis commands in real time
- Test the Go API with `curl` before connecting n8n
- Use n8n's manual trigger to test workflows without waiting for cron
- Keep the Claude scoring prompt in an environment variable so you can tune it without redeploying
- Add a `GET /jobs/stats` endpoint early — useful for debugging
