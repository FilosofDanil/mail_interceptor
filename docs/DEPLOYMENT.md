# 🚂 Deployment

All services are hosted on Railway in a single project.

---

## Railway Project Setup

### 1. Create the Project

1. Go to [railway.app](https://railway.app) → New Project
2. Name it `job-search-bot`

### 2. Add Redis

1. In the project → **New Service** → **Database** → **Redis**
2. Railway provisions Redis with persistence enabled
3. Copy `REDIS_URL` from the Redis service variables tab

### 3. Deploy n8n

1. Go to [railway.com/deploy/n8n](https://railway.com/deploy/n8n)
2. Deploy into your existing project
3. Add a persistent volume at `/home/node/.n8n` (for SQLite workflow storage)
4. Set environment variables:

```env
N8N_ENCRYPTION_KEY=<generate a random 32-char string>
N8N_HOST=<your-n8n>.up.railway.app
WEBHOOK_URL=https://<your-n8n>.up.railway.app
GO_API_URL=http://go-api.railway.internal:8080
```

> ⚠️ Keep `N8N_ENCRYPTION_KEY` safe. Losing it makes all stored credentials unreadable.

### 4. Deploy the Go API

1. In the project → **New Service** → **GitHub Repo**
2. Select your `job-search-bot` repository
3. Set **Root Directory** to `bot/` — Railway will detect the `Dockerfile` inside it
4. Set environment variables:

```env
PORT=8080
REDIS_URL=${{Redis.REDIS_URL}}
ANTHROPIC_API_KEY=<your Claude API key>
TELEGRAM_BOT_TOKEN=<your Telegram bot token>
TELEGRAM_CHAT_ID=<your Telegram chat ID>
N8N_NOTIFY_WEBHOOK=https://<your-n8n>.up.railway.app/webhook/notify
SCORE_THRESHOLD=7
```

---

## Dockerfile (`bot/Dockerfile`)

```dockerfile
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o api ./main.go

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /app
COPY --from=builder /app/api .
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget -qO- http://localhost:8080/health || exit 1
CMD ["./api"]
```

---

## CI/CD with GitHub Actions

### Required GitHub Secrets

| Secret | Where to find it |
|---|---|
| `RAILWAY_TOKEN` | Railway → Account Settings → Tokens |
| `RAILWAY_SERVICE_ID` | Railway → Service → Settings → Service ID |

### Workflow File

```yaml
# .github/workflows/deploy.yml

name: Test & Deploy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    name: Run Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
          cache: true

      - name: Download dependencies
        run: go mod download

      - name: Run tests
        run: go test ./... -v -race

      - name: Build check
        run: go build ./...

  deploy:
    name: Deploy to Railway
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
      - uses: actions/checkout@v4

      - name: Install Railway CLI
        run: npm install -g @railway/cli

      - name: Deploy
        run: railway up --service ${{ secrets.RAILWAY_SERVICE_ID }}
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}
```

### Pipeline Behaviour

| Event | Action |
|---|---|
| Push to any branch | Run tests only |
| PR to `main` | Run tests only |
| Push to `main` | Run tests → deploy if green |

---

## Environment Variables Summary

### Go API

| Variable | Required | Description |
|---|---|---|
| `PORT` | Yes | HTTP port (Railway sets this automatically) |
| `REDIS_URL` | Yes | Redis connection string |
| `ANTHROPIC_API_KEY` | Yes | Claude API key for scoring |
| `TELEGRAM_BOT_TOKEN` | Yes | Telegram bot token |
| `TELEGRAM_CHAT_ID` | Yes | Your Telegram user ID |
| `N8N_NOTIFY_WEBHOOK` | Yes | n8n webhook URL for notifications |
| `SCORE_THRESHOLD` | No | Minimum score to trigger notification (default: `7`) |

### n8n

| Variable | Required | Description |
|---|---|---|
| `N8N_ENCRYPTION_KEY` | Yes | Encrypts stored credentials |
| `N8N_HOST` | Yes | Public hostname of n8n instance |
| `WEBHOOK_URL` | Yes | Public URL for webhook triggers |
| `GO_API_URL` | Yes | Internal URL of Go API service |

---

## Cost Estimate

| Service | ~Monthly Cost |
|---|---|
| Go API | $1–3 |
| Redis | $1–3 |
| n8n | $3–5 |
| **Total** | **$5–10/month** |

Railway charges based on actual resource usage (CPU + RAM), not fixed plan pricing. The Go binary is small (~10MB, ~20MB RAM idle), keeping costs low.
