# FixMyText Wiki

Welcome to the **FixMyText** wiki — a full-stack text transformation and AI writing assistant platform.

---

## What is FixMyText?

FixMyText is a feature-rich web application for text manipulation, transformation, and AI-powered writing assistance. It offers 40+ text operations, gamification, billing with Razorpay, shareable result links, and user profiles — serving both free-tier visitors and premium subscribers.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React 18 · Vite · Redux Toolkit · React Router v6 · Framer Motion · Bootstrap 5 |
| **Backend** | Python 3.12 · FastAPI · Uvicorn · Pydantic v2 |
| **Database** | PostgreSQL 16 (pgvector) · SQLAlchemy 2.0 (async) · Alembic |
| **AI** | Groq API (LLM) · YAKE (keyword extraction) |
| **Payments** | Razorpay (UPI, cards, wallets, net banking) |
| **DevOps** | Docker · Docker Compose (dev/prod profiles) · Nginx |
| **Auth** | JWT (python-jose) · Bcrypt |

---

## Features

### Text Transformations
- **Case**: UPPER, lower, Title, Sentence, camelCase, PascalCase, snake_case, kebab-case, Inverse
- **Whitespace & Cleaning**: Remove extra spaces, strip HTML, remove accents, smart quotes
- **Encoding**: Base64, URL, Hex, Morse, JSON escape, HTML escape (encode/decode)
- **Lines**: Sort, reverse, deduplicate, number lines, ROT13
- **Developer**: Format JSON, JSON ↔ YAML, CSV ↔ JSON

### AI-Powered Tools
Grammar fix · Paraphrase · Summarize · Tone change · Sentiment analysis · SEO titles · Meta descriptions · Blog outlines · Hashtag generation · Tweet shortener · Email rewrite · Translate · Transliterate · ELI5 · Proofread · Emojify · Detect language · Prompt refactor · Format conversion

### Platform Features
- **Auth** — Email/password signup & login, JWT refresh tokens
- **Gamification** — XP, streaks, achievements, daily quests, discovered tools
- **Billing** — Free tier (3 uses/tool/day), passes (one-time), credits (consumable), Pro subscription (₹399/mo)
- **History** — Full operation audit trail
- **Share** — Shareable result links via unique URLs
- **Templates** — Save and reuse text snippets
- **Visitor Tracking** — Browser fingerprint + IP-based limits for unauthenticated users

---

## Project Structure

```
FixMyText/
├── backend/
│   ├── app/
│   │   ├── api/v1/endpoints/     # Route handlers (text, auth, billing, history, share)
│   │   ├── core/                 # Config, JWT deps, rate limiting
│   │   ├── db/models/            # 20+ SQLAlchemy ORM models
│   │   ├── schemas/              # Pydantic request/response models
│   │   └── services/             # Business logic (text, AI, auth, payments)
│   ├── alembic/versions/         # 14 database migrations
│   ├── tests/                    # Pytest + HTTPX async tests
│   ├── main.py                   # FastAPI entry point
│   └── Dockerfile / Dockerfile.dev
│
├── frontend/
│   ├── src/
│   │   ├── components/           # UI components (editor, layout, billing, gamification)
│   │   ├── pages/                # Dashboard, Login, Signup, Pricing, Share, About
│   │   ├── store/                # Redux Toolkit + RTK Query
│   │   ├── hooks/                # useAuth, useTheme, useGamification, useSubscription
│   │   ├── services/             # API fetch wrappers
│   │   └── constants/            # Routes, tool metadata
│   ├── nginx.conf                # Production reverse proxy
│   └── Dockerfile / Dockerfile.dev
│
├── docs/                         # Razorpay guide, desktop strategy
└── docker-compose.yml            # Unified compose (dev + prod profiles)
```

---

## Database Schema

PostgreSQL with **3 schemas** (normalized via Alembic migrations 0007–0014):

| Schema | Purpose |
|--------|---------|
| `auth` | Users, authentication, preferences, UI settings |
| `activity` | Gamification, operation history, templates, pipelines, favorites |
| `billing` | Passes, credits, subscriptions, payment events, catalog |

---

## Quick Start

### Docker (recommended)

```bash
# Development (hot reload)
docker compose --profile dev up --build

# Production
docker compose --profile prod up --build
```

### Local

```bash
# Backend
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # fill in secrets
uvicorn main:app --reload --port 8000

# Frontend
cd frontend
npm install
cp .env.example .env
npm run dev
```

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8000 |
| Swagger Docs | http://localhost:8000/docs |
| ReDoc | http://localhost:8000/redoc |

---

## Environment Variables

### Backend (`backend/.env`)

| Variable | Description |
|----------|-------------|
| `SECRET_KEY` | JWT signing key (`python -c "import secrets; print(secrets.token_urlsafe(48))"`) |
| `DATABASE_URL` | Async PostgreSQL connection string |
| `GROQ_API_KEY` | Groq API key for AI features |
| `RAZORPAY_KEY_ID` | Razorpay key ID |
| `RAZORPAY_KEY_SECRET` | Razorpay secret |
| `ALLOWED_ORIGINS` | CORS origins (JSON array) |
| `FREE_USES_PER_TOOL_PER_DAY` | Free tier limit (default: 3) |
| `FRONTEND_URL` | Frontend base URL |

### Frontend (`frontend/.env`)

| Variable | Description |
|----------|-------------|
| `VITE_API_URL` | Backend API base URL |

---

## API Overview

**Base path:** `/api/v1`

| Group | Endpoints | Description |
|-------|-----------|-------------|
| **Text** | `POST /text/{operation}` | 40+ transformations — accepts `{ "text": "..." }`, returns `{ "original", "result", "operation" }` |
| **Auth** | `POST /auth/register`, `/login`, `/refresh` | Email/password auth with JWT |
| **User Data** | `GET/PUT /user-data/preferences`, `/gamification`, `/templates` | Profile, settings, progression |
| **Passes** | `POST /passes/order`, `/verify` · `GET /passes/catalog` | One-time pass purchases |
| **Subscription** | `POST /subscription/checkout`, `/verify`, `/cancel`, `/webhook` | Pro plan management |
| **History** | `GET /history` · `DELETE /history/{id}` | Operation audit trail |
| **Share** | `POST /share` · `GET /share/{id}` | Shareable result links |

---

## Roadmap

| Phase | Goal |
|-------|------|
| **Phase 1** | Electron desktop app (file dialogs, native menus, drag & drop) |
| **Phase 2** | Cross-platform CI — GitHub Actions matrix builds + auto-updates |
| **Phase 3** | VS Code extension with editor integration |
| **Phase 4** | Browser extension (Manifest V3 — Chrome, Firefox, Edge) |

All targets connect to the same backend API.

---

## Testing

```bash
cd backend && pytest -v
```

Uses Pytest + pytest-asyncio + HTTPX async test client.

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [[Architecture]] | System design, data flow, database schema, ER diagram |
| [[API Reference]] | Full endpoint documentation for all routes |
| [[Deployment]] | Docker profiles, Dockerfiles, Nginx, environment variables |
| [[Billing & Payments]] | Razorpay integration, passes, credits, Pro subscription |
| [[Gamification]] | XP, streaks, achievements, quests, spin, referrals |
| [[Desktop Strategy]] | Electron, VS Code extension, browser extension roadmap |
| [[Desktop & Multi‐Platform Strategy]] | Electron, VS Code extension, browser extension Implementation Plan |
| [[Razorpay Implementation & Setup Guided]] | Razorpay Implementation & Setup Guided |
