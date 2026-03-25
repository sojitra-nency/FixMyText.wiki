# Deployment

Docker setup, production configuration, and environment variables.

---

## Docker Compose

The project uses a single `docker-compose.yml` with **profiles** for dev and prod.

### Services

```
┌─────────────────────────────────────────────────┐
│                 fixmytext-net                    │
│                                                 │
│  ┌────────────┐  ┌────────────┐  ┌───────────┐ │
│  │ frontend   │  │ backend    │  │ db-service │ │
│  │ :3000      │  │ :8000      │  │ :5433      │ │
│  │            │  │            │  │            │ │
│  │ Dev: Vite  │  │ Dev: reload│  │ PG 16      │ │
│  │ Prod: Nginx│  │ Prod: uvi  │  │ + pgvector │ │
│  └────────────┘  └────────────┘  └───────────┘ │
│                                                 │
│  ┌────────────────────────────────────────────┐ │
│  │ migrate-dev / migrate-prod (one-shot)      │ │
│  │ Runs: alembic upgrade head                 │ │
│  └────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘
```

### Shared: Database

| Setting | Value |
|---------|-------|
| Image | `pgvector/pgvector:pg16` |
| Port | 5433 (host) → 5432 (container) |
| Volume | `fixmytext-pgdata` (persistent) |
| Healthcheck | `pg_isready` every 5s |
| Default creds | `fixmytext` / `fixmytext_dev` |

### Development Profile

```bash
docker compose --profile dev up --build
```

| Service | Dockerfile | Features |
|---------|-----------|----------|
| `backend-dev` | `Dockerfile.dev` | Source mounted at `/app`, uvicorn `--reload`, `DEBUG=true` |
| `frontend-dev` | `Dockerfile.dev` | `src/`, `public/`, `index.html` mounted, Vite dev server |
| `migrate-dev` | Same as backend | Runs `alembic upgrade head` once, then exits |

**Hot reload:** Both frontend and backend watch for file changes.

### Production Profile

```bash
docker compose --profile prod up --build
```

| Service | Dockerfile | Features |
|---------|-----------|----------|
| `backend-prod` | `Dockerfile` (multi-stage) | Non-root `appuser`, healthcheck on `/health`, `restart: unless-stopped` |
| `frontend-prod` | `Dockerfile` (multi-stage) | Vite build → Nginx 1.27, gzip, security headers, `restart: unless-stopped` |
| `migrate-prod` | Same as backend | Runs `alembic upgrade head` once |

---

## Dockerfiles

### Backend Production (Multi-Stage)

```
Stage 1 (builder):  Python 3.12-slim → create venv → pip install
Stage 2 (runtime):  Python 3.12-slim → copy venv + app → run as appuser
```

- Healthcheck: Python `urllib` probes `/health`
- Entry: `uvicorn main:app --host 0.0.0.0 --port 8000`

### Backend Development

- Single stage: Python 3.12-slim
- Source code mounted via volume (not copied)
- Entry: `uvicorn main:app --host 0.0.0.0 --port 8000 --reload`

### Frontend Production (Multi-Stage)

```
Stage 1 (builder):  Node 20-alpine → npm ci → vite build (VITE_API_URL baked in)
Stage 2 (runtime):  Nginx 1.27-alpine → serve dist/
```

- Build arg: `VITE_API_URL` embedded at build time
- Healthcheck: `wget` to port 80

### Frontend Development

- Single stage: Node 20-alpine
- Source directories mounted via volumes
- Entry: `npm run dev -- --host`

---

## Nginx Configuration (Production)

| Feature | Setting |
|---------|---------|
| **SPA routing** | `try_files $uri $uri/ /index.html` |
| **Static caching** | 1-year expiry, `Cache-Control: immutable` for hashed assets |
| **Gzip** | Level 6; text, JS, JSON, SVG, images |
| **X-Frame-Options** | SAMEORIGIN |
| **X-Content-Type-Options** | nosniff |
| **X-XSS-Protection** | 1; mode=block |
| **Referrer-Policy** | strict-origin-when-cross-origin |

---

## Environment Variables

### Backend (`backend/.env`)

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `HOST` | no | `0.0.0.0` | Bind address |
| `PORT` | no | `8000` | Bind port |
| `DEBUG` | no | `false` | Enable debug mode |
| `SECRET_KEY` | **yes** | — | JWT signing key |
| `DATABASE_URL` | **yes** | — | `postgresql+asyncpg://user:pass@host:port/db` |
| `POSTGRES_PASSWORD` | no | `fixmytext_dev` | Database password |
| `GROQ_API_KEY` | no | — | Groq API key (AI features disabled if empty) |
| `RAZORPAY_KEY_ID` | no | — | Razorpay public key |
| `RAZORPAY_KEY_SECRET` | no | — | Razorpay secret key |
| `RAZORPAY_WEBHOOK_SECRET` | no | — | Webhook HMAC secret (skip verification if empty) |
| `ALLOWED_ORIGINS` | no | `["http://localhost:3000"]` | CORS origins (JSON array or CSV) |
| `FREE_USES_PER_TOOL_PER_DAY` | no | `3` | Free tier daily limit per tool |
| `DAILY_LOGIN_BONUS` | no | `1` | Daily login bonus credits |
| `FRONTEND_URL` | no | `http://localhost:3000` | Used for share links |

**Generate a secret key:**
```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

### Frontend (`frontend/.env`)

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `VITE_API_URL` | **yes** | — | Backend API base URL |

---

## Quick Start Commands

### Docker

```bash
# Development with hot reload
docker compose --profile dev up --build

# Production
docker compose --profile prod up --build

# Stop
docker compose --profile dev down
docker compose --profile prod down

# View logs
docker compose logs -f backend-dev
docker compose logs -f frontend-dev

# Rebuild single service
docker compose --profile dev up --build backend-dev
```

### Local (No Docker)

```bash
# Backend
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env        # Edit with your values
uvicorn main:app --reload --port 8000

# Frontend (separate terminal)
cd frontend
npm install
cp .env.example .env
npm run dev
```

### npm Scripts (from root)

| Script | Action |
|--------|--------|
| `npm run docker:dev` | Start dev profile |
| `npm run docker:dev:down` | Stop dev profile |
| `npm run docker:up` | Start prod profile |
| `npm run docker:down` | Stop prod profile |
| `npm run docker:logs` | Tail all service logs |
| `npm run test:be` | Run backend pytest suite |

---

## URLs

| Service | Dev | Prod |
|---------|-----|------|
| Frontend | http://localhost:3000 | http://localhost:3000 |
| Backend | http://localhost:8000 | http://localhost:8000 |
| Swagger | http://localhost:8000/docs | http://localhost:8000/docs |
| ReDoc | http://localhost:8000/redoc | http://localhost:8000/redoc |
| Database | localhost:5433 | localhost:5433 |

---

## Database

- **Engine:** PostgreSQL 16 with pgvector extension
- **Migrations:** Alembic — auto-run on backend startup via FastAPI lifespan hook
- **Manual migration:**
  ```bash
  cd backend
  alembic upgrade head
  ```
- **Create new migration:**
  ```bash
  alembic revision --autogenerate -m "description"
  ```

---

## Testing

```bash
cd backend
pytest -v
```

Stack: Pytest + pytest-asyncio + HTTPX (async test client)

---

## Production Checklist

- [ ] Set a strong `SECRET_KEY`
- [ ] Set `DEBUG=false`
- [ ] Configure `ALLOWED_ORIGINS` to your domain
- [ ] Set `FRONTEND_URL` to production URL
- [ ] Configure Razorpay live keys (not test keys)
- [ ] Set `RAZORPAY_WEBHOOK_SECRET` and configure webhook URL in Razorpay dashboard
- [ ] Set `GROQ_API_KEY` for AI features
- [ ] Use a strong `POSTGRES_PASSWORD`
- [ ] Set `VITE_API_URL` to production backend URL at build time
- [ ] Configure SSL/TLS termination (reverse proxy or load balancer)
