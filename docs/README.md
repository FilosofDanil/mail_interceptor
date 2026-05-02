# 📬 Gmail Telegram Bot

> A self-hosted email forwarding bot that watches your Gmail inbox, delivers new emails to Telegram, and lets you reply directly from the chat.

---

## Overview

This project bridges Gmail and Telegram:

- Watches your Gmail inbox for new emails via n8n
- Forwards each email to you as a Telegram message
- Lets you reply in Telegram — the reply is sent back as a Gmail response
- Stores email state in Redis for status tracking

---

## Documentation

| Document | Description |
|---|---|
| [Stack](./docs/STACK.md) | Technologies used and why |
| [Architecture](./docs/ARCHITECTURE.md) | System design and data flow |
| [API Reference](./docs/API.md) | Go API endpoints |
| [Implementation Steps](./docs/IMPLEMENTATION.md) | Step-by-step build guide |
| [Deployment](./deploy/DEPLOYMENT.md) | Railway deployment guide + CI/CD |
| [Redis Schemas](./schemas/) | Storage key design |
| [n8n Workflows](./workflows/) | Workflow descriptions + JSON exports |

---

## Quick Summary

```
Gmail (new email)
      │
      ▼
n8n (watches inbox)
      │
      ▼
Go API (stores email in Redis)
      │
      ▼
Telegram Bot (sends you the email)
      │
      ▼
You reply in Telegram
      │
      ▼
Go API → n8n → Gmail (sends reply)
```

---

## Repository Structure

```
gmail-telegram-bot/
├── README.md
│
├── bot/                          # Go API
│   ├── main.go
│   ├── go.mod
│   ├── go.sum
│   ├── Dockerfile
│   ├── handlers/
│   │   ├── emails.go
│   │   └── webhook.go
│   ├── store/
│   │   └── redis.go
│   └── models/
│       └── email.go
│
├── workflows/                    # n8n workflow JSON exports
│   ├── README.md
│   ├── watch-gmail.json
│   ├── notify-telegram.json
│   └── handle-reply.json
│
├── schemas/                      # Redis key design
│   ├── README.md
│   ├── emails.md
│   └── indexes.md
│
├── docs/                         # architecture & guides
│   ├── ARCHITECTURE.md
│   ├── STACK.md
│   ├── API.md
│   └── IMPLEMENTATION.md
│
├── deploy/                       # infra & deployment config
│   ├── DEPLOYMENT.md
│   ├── railway.toml
│   └── docker-compose.yml
│
├── env/                          # environment variable templates
│   ├── .env.example
│   └── .env.railway
│
└── .github/
    └── workflows/
        └── deploy.yml
```
