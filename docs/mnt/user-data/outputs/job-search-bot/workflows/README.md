# ⚙️ n8n Workflows

This folder contains exported n8n workflow JSON files. Each file can be imported directly into your n8n instance.

## How to Import

1. Open your n8n instance
2. Click **⋯** (top right menu) → **Import from file**
3. Select the `.json` file from this folder
4. Review and activate the workflow

## How to Export (keeping this folder up to date)

After editing a workflow in n8n:

1. Open the workflow
2. Click **⋯** → **Download**
3. Save the file here, overwriting the previous version
4. Commit to git — your automation logic is now version-controlled

---

## Workflows

### `fetch-jobs.json` — Fetch Jobs
**Trigger:** Cron (every hour)

Polls job board APIs and RSS feeds, normalizes each posting into a consistent shape, and sends it to the Go API for storage and deduplication.

```
[Cron: every hour]
    → [HTTP Request: job board API / RSS]
    → [Function: normalize job object]
    → [HTTP Request: POST /jobs → Go API]
```

**Environment variables used:**
- `GO_API_URL` — internal Railway URL of the Go API

---

### `score-notify.json` — Score & Notify
**Trigger:** Webhook (called by Go API after scoring)

Receives a scored job from the Go API and sends a formatted Telegram message with inline action buttons.

```
[Webhook: /webhook/notify]
    → [Telegram: send message with inline keyboard]
        Buttons: ✅ Interested | ❌ Skip | 📩 Apply
```

**Environment variables used:**
- `TELEGRAM_CHAT_ID` — your personal Telegram chat ID

---

### `telegram-reply.json` — Handle Telegram Reply
**Trigger:** Telegram button callback

Listens for button taps on job notification messages and updates the job status via the Go API.

```
[Telegram Trigger: callback_query]
    → [Function: extract job_id and action from callback data]
    → [HTTP Request: PATCH /jobs/:id → Go API]
    → [Telegram: send confirmation message]
```

**Environment variables used:**
- `GO_API_URL` — internal Railway URL of the Go API

---

## n8n Environment Variables

Set these in your n8n Railway service under **Variables**:

| Variable | Description |
|---|---|
| `GO_API_URL` | `http://go-api.railway.internal:8080` |
| `TELEGRAM_CHAT_ID` | Your Telegram user ID |
