# Architecture

System design, data flow, and database schema for FixMyText.

---

## High-Level Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│   React SPA     │────▶│   FastAPI       │────▶│  PostgreSQL 16  │
│   (Vite)        │     │   (Uvicorn)     │     │  (pgvector)     │
│                 │     │                 │     │                 │
└─────────────────┘     └────────┬────────┘     └─────────────────┘
                                │
                        ┌───────┴───────┐
                        │               │
                   ┌────▼────┐    ┌─────▼─────┐
                   │  Groq   │    │  Razorpay  │
                   │  (LLM)  │    │ (Payments) │
                   └─────────┘    └───────────┘
```

| Component | Tech | Role |
|-----------|------|------|
| **Frontend** | React 18, Vite, Redux Toolkit, Framer Motion | SPA with RTK Query for API calls |
| **Backend** | Python 3.12, FastAPI, Pydantic v2, Uvicorn | Async REST API, JWT auth, business logic |
| **Database** | PostgreSQL 16, SQLAlchemy 2.0 (async), Alembic | 3-schema normalized design |
| **AI** | Groq API (Llama 3.3 70B) + YAKE fallback | LLM-powered text tools |
| **Payments** | Razorpay (UPI, cards, wallets, net banking) | Modal checkout, webhook verification |
| **Reverse Proxy** | Nginx (production only) | Static assets, gzip, SPA routing |

---

## Request Flow

### Text Transformation (Authenticated)
```
1. User types text → clicks tool button
2. Frontend POST /api/v1/text/{operation} with Authorization header
3. Backend middleware: extract JWT → resolve user (optional)
4. Pass service: check_tool_access(user, tool_id)
   → Pro? Allow
   → Active pass covers tool + has daily uses? Consume 1 use
   → Has credits? Consume 1 credit (FIFO)
   → Under free limit? Consume 1 free use
   → Else: 403
5. Text service / AI service processes text
6. Response: { original, result, operation }
7. Frontend records operation in history (POST /history)
8. Gamification hook: +10 XP, streak check, quest check, achievement check
```

### Payment Flow
```
1. Frontend POST /passes/order { pass_id, tool_ids, region }
2. Backend creates Razorpay Order → returns order_id, amount, currency, key_id
3. Frontend opens Razorpay checkout modal
4. User completes payment (UPI, card, wallet, net banking)
5. Modal returns { razorpay_payment_id, razorpay_order_id, razorpay_signature }
6. Frontend POST /passes/verify with all three
7. Backend verifies HMAC signature → grants pass/credits in DB
8. First purchase bonus: +10 welcome credits (idempotent)
```

---

## Database Schemas

The database is organized into **3 PostgreSQL schemas**:

### `auth` Schema — Identity & Session

| Table | Purpose |
|-------|---------|
| `users` | Core accounts (email, password hash, display_name, region, referral) |
| `visitor_usage` | Anonymous visitor tracking (fingerprint, IP via INET) |
| `visitor_tool_usage` | Daily per-tool counters for visitors (composite PK) |
| `user_tool_usage` | Daily per-tool counters for users (rate limiting) |
| `user_daily_logins` | Append-only login-per-day tracking |
| `user_ui_settings` | Tool view, keybindings, panel sizes (replaces localStorage) |
| `user_spin_log` | One spin per ISO week enforcement |

### `activity` Schema — User Actions

| Table | Purpose |
|-------|---------|
| `user_gamification` | XP, streaks, achievements, quests (1:1 with user) |
| `operation_history` | Full audit trail of transformations (soft delete) |
| `shared_results` | Shareable result links (30-day expiry) |
| `user_templates` | Saved text snippets (soft delete) |
| `user_pipelines` | Chained transformation sequences |
| `user_pipeline_steps` | Individual steps within pipelines |
| `user_discovered_tools` | First-use tracking per tool |
| `user_favorite_tools` | Favorited tools with sort order |
| `user_tool_stats` | Lifetime per-tool aggregates |

### `billing` Schema — Payments & Access

| Table | Purpose |
|-------|---------|
| `pass_catalog` | Pass definitions (name, duration, tools_count, uses_per_day) |
| `pass_catalog_prices` | Regional pricing (composite PK: pass_id + region) |
| `credit_pack_catalog` | Credit pack definitions |
| `credit_pack_prices` | Regional pricing for credit packs |
| `user_passes` | Granted passes (denormalized at grant time) |
| `user_pass_tools` | M2M: which tools each pass instance covers |
| `user_credits` | Credit balances with FIFO consumption |
| `subscriptions` | Pro subscription records |
| `payment_events` | Razorpay event log (raw payload stored) |

---

## Entity Relationship Diagram

```
auth.users (1)
 ├──→ (1) auth.user_ui_settings
 ├──→ (1) activity.user_gamification
 ├──→ (N) activity.operation_history
 ├──→ (N) activity.shared_results
 ├──→ (N) activity.user_templates
 ├──→ (N) activity.user_pipelines ──→ (N) activity.user_pipeline_steps
 ├──→ (N) activity.user_discovered_tools
 ├──→ (N) activity.user_favorite_tools
 ├──→ (N) activity.user_tool_stats
 ├──→ (N) auth.user_tool_usage
 ├──→ (N) auth.user_daily_logins
 ├──→ (N) auth.user_spin_log
 ├──→ (N) billing.user_passes ──→ (N) billing.user_pass_tools
 ├──→ (N) billing.user_credits
 ├──→ (N) billing.subscriptions
 └──→ (N) billing.payment_events

billing.pass_catalog (1)
 ├──→ (N) billing.pass_catalog_prices
 └──→ (N) billing.user_passes

billing.credit_pack_catalog (1)
 ├──→ (N) billing.credit_pack_prices
 └──→ (N) billing.user_credits

auth.visitor_usage (1)
 └──→ (N) auth.visitor_tool_usage
```

---

## Key Model Details

### User (`auth.users`)

| Column | Type | Notes |
|--------|------|-------|
| `id` | UUID | PK, gen_random_uuid() |
| `email` | VARCHAR(255) | UNIQUE, indexed |
| `hashed_password` | VARCHAR(255) | bcrypt |
| `display_name` | VARCHAR(100) | |
| `is_active` | BOOLEAN | Default: true |
| `referral_code` | VARCHAR(20) | UNIQUE, nullable |
| `referred_by` | UUID | FK → users.id, SET NULL |
| `region` | VARCHAR(5) | nullable (IN, US, GB, EU) |
| `created_at` | TIMESTAMP(tz) | server_default: now() |
| `updated_at` | TIMESTAMP(tz) | server_default: now() |
| `last_login_at` | TIMESTAMP(tz) | nullable |

### UserGamification (`activity.user_gamification`)

| Column | Type | Notes |
|--------|------|-------|
| `user_id` | UUID | PK, FK → users.id |
| `xp` | INTEGER | Default: 0 |
| `streak_current` | INTEGER | Default: 0 |
| `streak_last_date_new` | DATE | nullable |
| `total_ops` | INTEGER | Default: 0 |
| `total_chars` | BIGINT | Default: 0 |
| `achievements` | JSONB | Append-only set, GIN indexed |
| `completed_quests` | JSONB | Append-only set |
| `daily_quest_id` | VARCHAR(50) | nullable |
| `daily_quest_date_new` | DATE | nullable |
| `daily_quest_completed` | BOOLEAN | Default: false |

### BillingUserPass (`billing.user_passes`)

| Column | Type | Notes |
|--------|------|-------|
| `id` | UUID | PK |
| `user_id` | UUID | FK → users.id |
| `pass_id` | VARCHAR(50) | FK → pass_catalog.id |
| `tools_count` | SMALLINT | Denormalized at grant time |
| `uses_per_day` | SMALLINT | Denormalized at grant time |
| `source` | VARCHAR(20) | purchase, referral, welcome, spin |
| `razorpay_payment_id` | VARCHAR(255) | nullable |
| `purchased_at` | TIMESTAMP(tz) | |
| `expires_at` | TIMESTAMP(tz) | |
| `is_active` | BOOLEAN | Default: true |
| `uses_today` | SMALLINT | Default: 0 |
| `uses_reset_date` | DATE | nullable |

### OperationHistory (`activity.operation_history`)

| Column | Type | Notes |
|--------|------|-------|
| `id` | UUID | PK |
| `user_id` | UUID | FK → users.id, indexed |
| `tool_id` | VARCHAR(100) | indexed |
| `tool_label` | VARCHAR(200) | Human-readable |
| `tool_type` | VARCHAR(20) | api, ai, local, select, action, drawer |
| `input_preview` | TEXT | Truncated to 500 chars |
| `output_preview` | TEXT | Truncated to 500 chars |
| `input_length` | INTEGER | Full length |
| `output_length` | INTEGER | Full length |
| `status` | VARCHAR(20) | Default: success |
| `is_deleted` | BOOLEAN | Default: false (soft delete) |
| `created_at` | TIMESTAMP(tz) | indexed |

---

## Design Patterns

| Pattern | Where | Why |
|---------|-------|-----|
| **Schema separation** | 3 PG schemas | Clear data boundaries, GDPR compliance |
| **Denormalization at grant** | user_passes | Catalog changes don't affect existing purchases |
| **Composite PKs** | tool_usage, spin_log, daily_login | DB-level uniqueness constraints |
| **Soft deletes** | templates, operation_history | Undo support, audit trail |
| **Append-only JSONB** | achievements, completed_quests | GIN-indexed for fast membership checks |
| **Subunit pricing** | All amounts | Avoid floating-point errors (cents/paise) |
| **INET type** | visitor IP | Native PostgreSQL IP support |
| **FIFO credit consumption** | user_credits | Oldest credits consumed first |
| **Dual-write window** | Deprecated columns | Safe migration from JSONB to normalized tables |
| **Cascade deletes** | All user relations | User deletion removes all personal data |

---

## Migrations

14 Alembic migrations in `backend/alembic/versions/`:

| Migration | Purpose |
|-----------|---------|
| 0001–0006 | Initial schema (users, passes, subscriptions, gamification, history) |
| 0007 | Create normalized billing schema (catalogs, prices) |
| 0008 | Migrate billing entities from auth to billing schema |
| 0009 | Normalize auth/usage (user_tool_usage, user_daily_logins) |
| 0010 | Fix visitor_usage (INET type, visitor_tool_usage table) |
| 0011 | Normalize gamification (discovered_tools, favorites, tool_stats, pipelines) |
| 0012 | Fix operation_history (move to activity schema, add indexes) |
| 0013 | Fix shared_results (move to activity schema, add input_text, view_count) |
| 0014 | Fix user_templates (move to activity schema, soft delete) |

Migrations auto-run on backend startup via the FastAPI lifespan hook.

---

## Security

| Layer | Mechanism |
|-------|-----------|
| **Auth** | JWT access (15 min) + refresh (7 day) tokens |
| **Passwords** | bcrypt hashing |
| **CORS** | Configurable allowed origins |
| **Rate limiting** | Per-IP limiter on AI endpoints (25 req/min) |
| **Payment verification** | HMAC-SHA256 signature validation |
| **Webhook auth** | Razorpay signature header verification |
| **Nginx headers** | X-Frame-Options, X-Content-Type-Options, X-XSS-Protection, Referrer-Policy |
| **Cookies** | httponly, samesite refresh tokens |

---

## AI Service

| Setting | Value |
|---------|-------|
| **Model** | Llama 3.3 70B via Groq |
| **Timeout** | 30s per request |
| **Fallback** | YAKE keyword extraction + regex-based transformations |
| **Temperature** | 0.1–0.3 (deterministic) to 0.7–0.8 (creative) per tool |
| **Max tokens** | 100–2000 depending on tool |

20+ AI tools covering grammar, paraphrase, summarize, translate (14 languages), transliterate (14 scripts), sentiment, tone, formatting, SEO, and more.
