# Billing & Payments

Free tier limits, passes, credits, Pro subscription, and Razorpay integration.

---

## Tier System

| Tier | Access | Limit |
|------|--------|-------|
| **Free** | All tools | 3 uses/tool/day (configurable) |
| **Pass** | Selected tools | Per pass definition (3–200 uses/day, 1–365 days) |
| **Credits** | Any tool | 1 credit = 1 use (FIFO consumption) |
| **Pro** | All tools | Unlimited |

### Access Check Order

When a user invokes a tool, the system checks in this order:

1. **Pro subscriber?** → allowed
2. **Active pass** covers this tool and has daily uses left? → consume 1 use
3. **Credits available?** → consume 1 credit (oldest first, FIFO)
4. **Under free daily limit?** → consume 1 free use
5. **None of the above** → blocked (403)

### Always-Free Tools

These tools are never rate-limited: `find_replace`, `compare`, `random_text`, `password`, `regex_test`, `fmt_settings`, `markdown`, `save_txt`, `save_json`. Drawer tools are also free.

---

## Pass Catalog

Passes grant time-limited access to a set of tools with a daily use limit.

### Pass Categories

| Category | Duration | Tools | Uses/Day | Price (INR) |
|----------|----------|-------|----------|-------------|
| **Micro** | 1 day | 1–3 | 3–10 | ₹200–₹800 |
| **Day** | 1 day | 1–all | 10–100 | ₹1,000–₹9,900 |
| **Sprint** | 5 days | 1–all | 20–100 | ₹3,900–₹19,900 |
| **Marathon** | 10 days | 5–all | 50–100 | ₹19,900–₹34,900 |
| **Stretch** | 20 days | all | 80 | ₹54,900 |
| **Monthly** | 30 days | 5–all | 80–150 | ₹29,900–₹79,900 |
| **Long-Term** | 90–365 days | all | 150–200 | ₹149,900–₹399,900 |

24 passes total. Prices are in smallest currency unit (paise).

### Pass Behavior

- **Denormalized at grant time** — if the catalog changes later, existing passes are unaffected
- **Tool selection** — user picks which tools the pass covers at purchase time
- **Daily reset** — `uses_today` resets when `uses_reset_date` changes
- **Expiry** — pass becomes inactive after `expires_at`

---

## Credit Packs

Credits are consumable tokens — 1 credit = 1 tool use when free tier and passes are exhausted.

| Pack | Credits | Price (INR) | Price (USD) |
|------|---------|-------------|-------------|
| Ink Drop | 5 | ₹500 | $0.99 |
| Ink Pot | 15 | ₹1,200 | $2.49 |
| Ink Well | 50 | ₹3,500 | $4.99 |
| Ink Barrel | 150 | ₹8,900 | $7.99 |

- **FIFO consumption** — oldest purchased credits are used first
- **No expiry** — credits persist until used

---

## Pro Subscription

Monthly subscription for unlimited access to all tools.

### Regional Pricing

| Region | Currency | Monthly Price |
|--------|----------|---------------|
| India (IN) | INR | ₹399 |
| USA (US) | USD | $5 |
| UK (GB) | GBP | £4 |
| Europe (EU) | EUR | €4.50 |

### Lifecycle

1. User clicks "Upgrade to Pro"
2. Backend creates Razorpay order (lazy plan creation on first request)
3. Razorpay checkout modal opens
4. User pays first month
5. Backend verifies payment → sets tier to "pro"
6. Cancel: immediate downgrade to free tier

---

## Razorpay Integration

### Payment Flow

```
┌──────────┐    POST /passes/order     ┌──────────┐   Create Order   ┌──────────┐
│ Frontend │ ─────────────────────────▶ │ Backend  │ ───────────────▶ │ Razorpay │
│          │                            │          │ ◀─────────────── │          │
│          │ ◀───── { order_id, ... }── │          │   order_id       │          │
│          │                            │          │                  │          │
│          │   Open Razorpay Modal      │          │                  │          │
│          │ ─────────────────────────────────────────────────────▶── │          │
│          │ ◀──── payment_id, signature ─────────────────────────── │          │
│          │                            │          │                  │          │
│          │    POST /passes/verify     │          │   Verify HMAC    │          │
│          │ ─────────────────────────▶ │          │ ───────────────▶ │          │
│          │ ◀───── { status: ok } ──── │          │   Grant pass     │          │
└──────────┘                            └──────────┘                  └──────────┘
```

### Verification

- **Client-side:** HMAC-SHA256 signature verification using `razorpay.utility.verify_payment_signature()`
- **Webhook:** `x-razorpay-signature` header validated against `RAZORPAY_WEBHOOK_SECRET`
- **Double-check:** Backend fetches order from Razorpay API to verify amount and status

### Webhook

**URL:** `POST /api/v1/subscription/webhook`

| Event | Action |
|-------|--------|
| `payment.captured` | Logged (no additional action — verification already handled) |

Development: leave `RAZORPAY_WEBHOOK_SECRET` empty to skip signature verification.

### Test Credentials

**Cards:**

| Type | Number | Result |
|------|--------|--------|
| Visa | 4111 1111 1111 1111 | Success |
| Mastercard | 5104 0600 0000 0008 | Success |

Expiry: any future date. CVV: any 3 digits.

**UPI:**
- `success@razorpay` — successful payment
- `failure@razorpay` — failed payment

**Net Banking:** Any bank auto-succeeds in test mode.

### Configuration

| Variable | Description |
|----------|-------------|
| `RAZORPAY_KEY_ID` | Public key (starts with `rzp_test_` or `rzp_live_`) |
| `RAZORPAY_KEY_SECRET` | Secret key from Razorpay dashboard |
| `RAZORPAY_WEBHOOK_SECRET` | Webhook HMAC secret (optional for development) |

---

## First Purchase Bonus

On the first successful payment (pass or credits), the user automatically receives **10 welcome credits**. This is idempotent — checking is based on the existence of a credit record with source `"welcome"`.

---

## Referral System

| Party | Reward |
|-------|--------|
| **Referrer** | Day Triple pass + 5 credits |
| **New user** | 10 credits |

- Referral code: 10-character URL-safe base64
- Atomic transaction: both rewards granted or neither
- One-time claim per referral code per user

---

## Weekly Spin

Once per ISO week, users can spin for a random reward:

| Reward | Weight |
|--------|--------|
| 1 credit | 35% |
| 3 credits | 25% |
| Quick Fix pass | 20% |
| Tinkerer pass | 12% |
| Day Single pass | 6% |
| Day All pass | 2% |

Enforced at DB level via composite PK `(user_id, iso_year, iso_week)`.

---

## Database Tables

All billing tables live in the `billing` schema:

| Table | Purpose |
|-------|---------|
| `pass_catalog` | Pass definitions |
| `pass_catalog_prices` | Regional pricing (PK: pass_id + region) |
| `credit_pack_catalog` | Credit pack definitions |
| `credit_pack_prices` | Regional pricing for credit packs |
| `user_passes` | Granted passes with daily tracking |
| `user_pass_tools` | M2M: tools covered per pass instance |
| `user_credits` | Credit balances (FIFO) |
| `subscriptions` | Pro subscription records |
| `payment_events` | Razorpay event log with raw payloads |
