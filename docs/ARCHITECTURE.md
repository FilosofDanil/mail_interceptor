# 🏗️ Architecture

## High-Level Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        Railway Project                       │
│                                                             │
│   ┌──────────┐    ┌──────────────┐    ┌─────────────────┐  │
│   │   n8n    │───►│   Go API     │───►│     Redis       │  │
│   │          │◄───│  :8080       │◄───│                 │  │
│   └──────────┘    └──────────────┘    └─────────────────┘  │
│         │                                                   │
└─────────┼───────────────────────────────────────────────────┘
          │
    ┌─────┴──────┐
    ▼            ▼
┌────────┐  ┌────────┐
│ Gmail  │  │  Tele- │
│        │  │  gram  │
└────────┘  └────────┘
                │
                ▼
              You
```

---

## Data Flow

### 1. Email Ingestion Flow

```
New email arrives in Gmail
        │
        ▼
n8n Gmail Trigger node fires
        │
        ▼
n8n POST /emails → Go API
        │
        ├─ Generate UUID
        ├─ HSET email:{id} (from, subject, body, thread_id, status)
        ├─ SADD emails:unread {id}
        └─ Trigger n8n notify webhook
```

### 2. Telegram Notification Flow

```
Go API triggers n8n notify webhook
        │
        ▼
n8n sends Telegram message:
┌─────────────────────────────────┐
│ 📧 From: sender@example.com     │
│ 📌 Subject: Meeting Tomorrow    │
│                                 │
│ Hey, are you available for...   │
│                                 │
│ [📩 Reply]  [✅ Archive]        │
└─────────────────────────────────┘
```

### 3. Reply Flow

```
You type a reply in Telegram and tap Send
        │
        ▼
Telegram sends message + callback to n8n
        │
        ▼
n8n extracts email_id + reply text
        │
        ├─ PATCH /emails/{id}  → Go API updates status to "replied"
        │
        └─ Gmail node sends reply
           (to: original sender, thread: original thread_id)
        │
        ▼
n8n sends Telegram confirmation
"✅ Reply sent to sender@example.com"
```

### 4. Archive Flow

```
You tap ✅ Archive
        │
        ▼
Telegram callback → n8n
        │
        ▼
n8n PATCH /emails/{id} { "status": "archived" }
        │
        ▼
Go API:
    ├─ HSET email:{id} status "archived"
    ├─ SREM emails:unread {id}
    └─ SADD emails:status:archived {id}
```

---

## Component Responsibilities

### n8n (Orchestration)
- Watching Gmail inbox for new emails
- Sending Telegram messages with inline buttons
- Listening for Telegram replies and button callbacks
- Sending Gmail replies on your behalf
- Routing all webhook events to the Go API

### Go API — `bot/` (Business Logic)
- Receiving and storing incoming emails from n8n
- Managing email status transitions
- Redis read/write operations
- Webhook receiver for n8n events

### Redis (State)
- Single source of truth for all email data
- No SQL database needed
- See [schemas/](../schemas/) for full key design

---

## n8n Workflow Design

Workflow JSON exports live in [`workflows/`](../workflows/). Import them into n8n via **⋯ → Import from file**.

### Workflow 1 — Watch Gmail (`workflows/watch-gmail.json`)
```
[Gmail Trigger: new email]
    → [Function: extract from, subject, body, thread_id]
    → [HTTP Request: POST /emails → Go API]
```

### Workflow 2 — Notify via Telegram (`workflows/notify-telegram.json`)
```
[Webhook: /webhook/notify]    ← triggered by Go API
    → [Telegram: send email summary + inline buttons]
```

### Workflow 3 — Handle Reply (`workflows/handle-reply.json`)
```
[Telegram Trigger: message or callback_query]
    → [Function: extract email_id, action, reply text]
    → [HTTP Request: PATCH /emails/:id → Go API]
    → [Gmail: send reply on original thread]      ← only if action = "reply"
    → [Telegram: send confirmation message]
```

---

## Security Considerations

- Go API is **not publicly exposed** — only accessible within Railway's private network
- n8n communicates with Go API via Railway's internal URL
- Only n8n's webhook endpoint is public-facing (via Railway domain)
- Redis has no public port — internal only
- Gmail OAuth2 token is stored in n8n's encrypted credentials store
- All secrets (Telegram token, Gmail credentials) stored as Railway environment variables
