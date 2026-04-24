# 🔍 Automated Job Search Bot

> A self-hosted job aggregation and notification system that automatically fetches job postings, scores them with AI, and delivers matches directly to Telegram — where you can respond and manage applications without leaving the app.

---

## Overview

This project automates the entire top-of-funnel job search process:

- Periodically scrapes job boards and APIs for new listings
- Deduplicates and stores them in Redis
- Scores each job using the Claude AI API based on your personal criteria
- Sends high-scoring jobs directly to your Telegram
- Lets you reply in Telegram to update job status or trigger an email response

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
Job Boards ──► n8n (fetch & orchestrate) ──► Go API ──► Redis
                                                │
                                          Claude API (score)
                                                │
                                          Telegram Bot
                                                │
                                       You reply in Telegram
                                                │
                                     Go API updates Redis
```

---

## Repository Structure

```
job-search-bot/
├── README.md
│
├── bot/                          # Go API
│   ├── main.go
│   ├── go.mod
│   ├── go.sum
│   ├── Dockerfile
│   ├── handlers/
│   │   ├── jobs.go
│   │   ├── score.go
│   │   └── webhook.go
│   ├── store/
│   │   └── redis.go
│   └── models/
│       └── job.go
│
├── workflows/                    # n8n workflow JSON exports
│   ├── README.md
│   ├── fetch-jobs.json
│   ├── score-notify.json
│   └── telegram-reply.json
│
├── schemas/                      # Redis key design
│   ├── README.md
│   ├── jobs.md
│   ├── queues.md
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
