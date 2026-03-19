# AI Automation Platform

A low-code AI automation platform that lets you build, deploy, and monitor intelligent workflows powered by LLMs. Connect your data sources, define automation rules in natural language, and let AI handle the execution.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                   AI Automation Platform                    │
│                                                             │
│  ┌──────────────┐        ┌───────────────────────────────┐ │
│  │   Workflow   │        │        Trigger Engine         │ │
│  │   Builder    │───────▶│  (Webhooks / Cron / Events)   │ │
│  │   (UI/API)   │        └──────────────┬────────────────┘ │
│  └──────────────┘                       │                  │
│                                  ┌──────▼──────┐           │
│  ┌──────────────┐                │    Task     │           │
│  │  Integrations│◀───────────────│  Executor   │           │
│  │  (Slack,     │                └──────┬──────┘           │
│  │   Gmail,     │                       │                  │
│  │   Notion...) │          ┌────────────▼──────────────┐   │
│  └──────────────┘          │       LLM Engine          │   │
│                            │  (GPT-4 / Claude / Local) │   │
│  ┌──────────────┐          └────────────┬──────────────┘   │
│  │   RAG Store  │◀───────────────────────┘                 │
│  │  (Documents, │                                          │
│  │   Policies)  │                                          │
│  └──────────────┘                                          │
└─────────────────────────────────────────────────────────────┘
```

## Tech Stack

| Component | Technology |
|-----------|-----------|
| LLM Orchestration | LangChain, LangGraph |
| Language Models | GPT-4, Claude 3, Llama 3 |
| RAG Pipeline | LangChain + ChromaDB |
| Workflow Engine | Celery, Redis |
| Integrations | Zapier-style connectors, REST APIs |
| Backend | FastAPI, Python |
| Frontend | Next.js, React Flow (visual editor) |
| Database | PostgreSQL, Redis |
| Auth | OAuth2, JWT |
| Deployment | Docker, Kubernetes, AWS ECS |

## Setup Instructions

### Prerequisites
- Python 3.10+, Node.js 18+
- Docker & Docker Compose
- OpenAI or Anthropic API key
- PostgreSQL and Redis (or use provided Docker Compose)

### Installation

```bash
git clone https://github.com/nitinumaretiya123/ai-automation-platform.git
cd ai-automation-platform

# Copy environment config
cp .env.example .env
# Edit .env with your API keys and DB credentials

# Start all services with Docker Compose
docker-compose up -d

# Apply database migrations
docker-compose exec api alembic upgrade head

# Install frontend dependencies
cd frontend && npm install && npm run dev
```

### Running Locally (without Docker)

```bash
# Backend
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

# Worker (in a separate terminal)
celery -A app.worker worker --loglevel=info

# Frontend (in a separate terminal)
cd frontend && npm run dev
```

### Creating Your First Automation

```bash
# Via API
curl -X POST http://localhost:8000/workflows \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Summarize Emails",
    "trigger": {"type": "cron", "schedule": "0 9 * * *"},
    "steps": [
      {"action": "fetch_emails", "params": {"last_n": 10}},
      {"action": "llm_summarize", "params": {"model": "gpt-4"}},
      {"action": "send_slack", "params": {"channel": "#daily-digest"}}
    ]
  }'
```

## Demo Link

> [Live Demo Placeholder](https://your-demo-url.com) — A hosted sandbox environment where you can build and test AI automations without any setup. Coming soon!
