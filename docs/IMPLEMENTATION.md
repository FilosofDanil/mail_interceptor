# 🚀 Implementation Steps

A phased approach — each phase is independently testable before moving on.

---

## Phase 1 — Go API Foundation

**Goal:** Running Go API that can store and retrieve emails in Redis.

### Steps

**1.1 Initialize the project**
```bash
mkdir gmail-telegram-bot && cd gmail-telegram-bot
mkdir -p bot workflows schemas docs deploy env .github/workflows
cd bot
go mod init github.com/yourname/gmail-telegram-bot
go get github.com/redis/go-redis/v9
go get github.com/google/uuid
```

**1.2 Define the Email model** (`bot/models/email.go`)
```go
type Email struct {
    ID        string `json:"id"`
    From      string `json:"from"`
    Subject   string `json:"subject"`
    Body      string `json:"body"`
    ThreadID  string `json:"thread_id"`
    Status    string `json:"status"`
    CreatedAt int64  `json:"created_at"`
}
```

**1.3 Implement Redis store** (`bot/store/redis.go`)
- `SaveEmail(email Email) error`
- `GetEmail(id string) (Email, error)`
- `ListEmails(status string, limit int) ([]Email, error)`
- `UpdateStatus(id string, status string) error`

**1.4 Implement HTTP handlers** (`bot/handlers/emails.go`)
- `POST /emails` — receive email from n8n, store, trigger notification
- `GET /emails` — list emails with optional `?status=` filter
- `GET /emails/:id` — get single email
- `PATCH /emails/:id` — update status
- `GET /health` — Railway health check

**1.5 Wire up `bot/main.go`**
- Connect to Redis via `REDIS_URL` env var
- Register routes
- Start HTTP server on `PORT` env var (default `8080`)

**✅ Test:**
```bash
curl -X POST localhost:8080/emails \
  -H "Content-Type: application/json" \
  -d '{"from":"test@example.com","subject":"Hello","body":"Test email","thread_id":"abc123"}'
```

---

## Phase 2 — n8n Setup on Railway

**Goal:** n8n is running, connected to Gmail, and can reach the Go API internally.

### Steps

**2.1 Deploy n8n on Railway**
- Go to `railway.com/deploy/n8n`
- Deploy single-instance template into your project
- Set a persistent volume at `/home/node/.n8n`
- Set env vars:
  - `N8N_ENCRYPTION_KEY` = random 32-char string (keep this safe)
  - `N8N_HOST` = your n8n Railway URL
  - `WEBHOOK_URL` = `https://your-n8n.up.railway.app`
  - `GO_API_URL` = `http://go-api.railway.internal:8080`

**2.2 Connect Gmail to n8n**
- In n8n → Credentials → New → Google OAuth2
- Follow OAuth2 flow to authorize Gmail access
- Credentials are encrypted and stored in n8n's SQLite volume

**2.3 Build Workflow 1 — Watch Gmail**
- Add `Gmail Trigger` node → trigger on new email
- Add `Function` node → extract `from`, `subject`, `body`, `thread_id`
- Add `HTTP Request` node → `POST {{$env.GO_API_URL}}/emails`
- Export → save as `workflows/watch-gmail.json`

**✅ Test:** Send yourself a test email, trigger workflow manually, check Redis:
```bash
docker compose exec redis redis-cli KEYS "email:*"
```

---

## Phase 3 — Telegram Notifications

**Goal:** New emails arrive in your Telegram.

### Steps

**3.1 Create a Telegram Bot**
- Message [@BotFather](https://t.me/BotFather) → `/newbot`
- Save the bot token

**3.2 Get your Chat ID**
- Message your bot once
- Visit `https://api.telegram.org/bot{TOKEN}/getUpdates`
- Copy your `chat.id`

**3.3 Add Telegram credentials to n8n**
- n8n → Credentials → New → Telegram API → paste bot token

**3.4 Update Go API to trigger notification**
- In `POST /emails` handler, after saving to Redis, POST to n8n notify webhook
- Webhook URL stored in `N8N_NOTIFY_WEBHOOK` env var

**3.5 Build Workflow 2 — Notify via Telegram**
- Trigger: `Webhook` node at `/webhook/notify`
- Action: `Telegram` node → send formatted message with inline buttons
  - Button data format: `reply:{email_id}` and `archive:{email_id}`
- Export → save as `workflows/notify-telegram.json`

**✅ Test:** Send a test email, verify Telegram message arrives with buttons.

---

## Phase 4 — Telegram Reply → Gmail

**Goal:** Replying in Telegram sends the reply back via Gmail.

### Steps

**4.1 Build Workflow 3 — Handle Reply**
- Trigger: `Telegram Trigger` node (listens for messages and callbacks)
- `Function` node: parse callback data
  - If `reply:{id}` → wait for next text message as reply content
  - If `archive:{id}` → call PATCH /emails/:id directly
- `HTTP Request` node: `GET {{$env.GO_API_URL}}/emails/{{email_id}}` → fetch thread_id
- `HTTP Request` node: `PATCH {{$env.GO_API_URL}}/emails/{{email_id}}` → update status
- `Gmail` node: send reply on original thread using `thread_id`
- `Telegram` node: send confirmation
- Export → save as `workflows/handle-reply.json`

**✅ Test:** Tap Reply on a Telegram message, type a response, verify it arrives in Gmail thread.

---

## Phase 5 — CI/CD

**Goal:** Pushing to `main` automatically deploys the Go API to Railway.

### Steps

**5.1 Add secrets to GitHub**
- Railway dashboard → Account → Tokens → Create → save as `RAILWAY_TOKEN`
- Railway service settings → copy Service ID → save as `RAILWAY_SERVICE_ID`

**5.2 Create `.github/workflows/deploy.yml`**
- See [Deployment](../deploy/DEPLOYMENT.md) for the full file
- Pipeline scoped to `bot/**` path filter

**5.3 Push to main and verify**
- Check GitHub Actions tab for green build
- Verify Railway shows new deployment

**✅ Test:** Make a small change in `bot/`, push, watch it deploy automatically.

---

## Development Tips

- Use `docker compose` locally to run the full stack — see [Deployment](../deploy/DEPLOYMENT.md)
- Use ngrok to expose local n8n for Telegram callbacks during development
- Test the Go API with `curl` before connecting n8n
- Use n8n's manual trigger to test workflows without waiting for real emails
- `redis-cli monitor` shows all Redis commands in real time — useful for debugging
