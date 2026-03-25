# API Reference

All endpoints are prefixed with `/api/v1`. Interactive docs available at `/docs` (Swagger) and `/redoc`.

---

## Authentication

### POST /auth/register

Create a new account and return tokens.

**Auth:** None

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `email` | string | yes | Valid email |
| `password` | string | yes | 8–128 characters |
| `display_name` | string | yes | 1–100 characters |

**Response:** `{ access_token, token_type: "bearer" }`
Sets `refresh_token` httponly cookie.

---

### POST /auth/login

Authenticate with email and password.

**Auth:** None

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `email` | string | yes | |
| `password` | string | yes | |
| `remember_me` | boolean | no | Default: false. Persistent vs session cookie |

**Response:** `{ access_token, token_type: "bearer" }`

---

### POST /auth/refresh

Exchange refresh token cookie for a new access token.

**Auth:** None (uses `refresh_token` cookie)

**Response:** `{ access_token, token_type: "bearer" }`

---

### POST /auth/logout

Clear the refresh token cookie.

**Auth:** Yes

**Response:** `{ detail: "Logged out" }`

---

### GET /auth/me

Return current user profile.

**Auth:** Yes

**Response:**
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "display_name": "User",
  "subscription_tier": "free"
}
```

---

## Text Transformations

All text endpoints follow the same pattern:

**Method:** POST
**Auth:** Optional (enables usage tracking)
**Request:** `{ "text": "..." }` (1–50,000 characters)
**Response:** `{ "original": "...", "result": "...", "operation": "..." }`

### Case Conversions

| Endpoint | Operation |
|----------|-----------|
| `/text/uppercase` | UPPERCASE |
| `/text/lowercase` | lowercase |
| `/text/inversecase` | iNVERSE cASE |
| `/text/sentencecase` | Sentence case |
| `/text/titlecase` | Title Case |
| `/text/upper-camel-case` | UpperCamelCase |
| `/text/lower-camel-case` | lowerCamelCase |
| `/text/snake-case` | snake_case |
| `/text/kebab-case` | kebab-case |

### Whitespace & Cleaning

| Endpoint | Operation |
|----------|-----------|
| `/text/remove-extra-spaces` | Collapse multiple spaces to one |
| `/text/remove-all-spaces` | Strip all whitespace |
| `/text/remove-line-breaks` | Replace line breaks with spaces |
| `/text/strip-html` | Remove HTML tags and decode entities |
| `/text/remove-accents` | Remove diacritics |
| `/text/toggle-smart-quotes` | Toggle curly ↔ straight quotes |

### Line Operations

| Endpoint | Operation |
|----------|-----------|
| `/text/reverse` | Reverse entire text |
| `/text/sort-lines-asc` | Sort lines A→Z |
| `/text/sort-lines-desc` | Sort lines Z→A |
| `/text/remove-duplicate-lines` | Deduplicate lines |
| `/text/reverse-lines` | Reverse line order |
| `/text/number-lines` | Prefix lines with numbers |
| `/text/rot13` | ROT13 cipher |

### Encoding / Decoding

| Endpoint | Operation |
|----------|-----------|
| `/text/base64-encode` | Text → Base64 |
| `/text/base64-decode` | Base64 → text |
| `/text/url-encode` | Text → percent-encoded |
| `/text/url-decode` | Percent-encoded → text |
| `/text/hex-encode` | Text → hexadecimal |
| `/text/hex-decode` | Hexadecimal → text |
| `/text/morse-encode` | Text → Morse code |
| `/text/morse-decode` | Morse code → text |
| `/text/json-escape` | Escape for JSON strings |
| `/text/json-unescape` | Unescape JSON sequences |
| `/text/html-escape` | Escape HTML characters |
| `/text/html-unescape` | Decode HTML entities |

### Developer Tools

| Endpoint | Operation |
|----------|-----------|
| `/text/format-json` | Pretty-print JSON |
| `/text/json-to-yaml` | JSON → YAML |
| `/text/csv-to-json` | CSV → JSON array |
| `/text/json-to-csv` | JSON array → CSV |

---

## AI-Powered Tools

All AI endpoints require authentication and are rate-limited.

### Standard AI Endpoints

Same request/response as text endpoints: `{ "text": "..." }` → `{ "original", "result", "operation" }`

| Endpoint | Operation |
|----------|-----------|
| `/text/fix-grammar` | Fix grammar errors |
| `/text/paraphrase` | Rewrite in different words |
| `/text/summarize` | Summarize text |
| `/text/lengthen-text` | Expand with more detail |
| `/text/eli5` | Simplify (Explain Like I'm 5) |
| `/text/proofread` | Proofread with suggestions |
| `/text/generate-title` | Generate titles/headlines |
| `/text/generate-hashtags` | Generate relevant hashtags |
| `/text/generate-seo-titles` | SEO-optimized titles |
| `/text/generate-meta-descriptions` | SEO meta descriptions |
| `/text/generate-blog-outline` | Structured blog outline |
| `/text/shorten-for-tweet` | Shorten to ≤280 chars |
| `/text/rewrite-email` | Rewrite as professional email |
| `/text/extract-keywords` | Extract keywords |
| `/text/analyze-sentiment` | Sentiment analysis |
| `/text/refactor-prompt` | Optimize prompt tokens |
| `/text/emojify` | Add contextual emojis |
| `/text/detect-language` | Detect input language |

### AI Endpoints with Extra Parameters

#### POST /text/translate

| Field | Type | Required | Default |
|-------|------|----------|---------|
| `text` | string | yes | |
| `target_language` | string | no | "English" |

Supported languages: Spanish, French, German, Hindi, Chinese, Japanese, Korean, Portuguese, Italian, Arabic, Russian, Dutch, Turkish, Bengali

#### POST /text/transliterate

| Field | Type | Required | Default |
|-------|------|----------|---------|
| `text` | string | yes | |
| `target_language` | string | no | "English" |

Supported scripts: Hindi, Arabic, Chinese, Japanese, Korean, Russian, Greek, Thai, Bengali, Tamil, Telugu, Gujarati, Kannada, Urdu

#### POST /text/change-tone

| Field | Type | Required | Default |
|-------|------|----------|---------|
| `text` | string | yes | |
| `tone` | enum | no | "formal" |

Values: `formal`, `casual`, `friendly`

#### POST /text/change-format

| Field | Type | Required | Default |
|-------|------|----------|---------|
| `text` | string | yes | |
| `format` | enum | no | "paragraph" |

Values: `paragraph`, `bullets`, `paragraph-bullets`, `numbered`, `qna`, `table`, `tldr`, `headings`

---

## User Data

All user data endpoints require authentication.

### Preferences

#### GET /user/preferences

**Response:**
```json
{
  "theme": "dark",
  "persona": null,
  "theme_skin": null
}
```

#### PUT /user/preferences

All fields optional: `theme` (max 10), `persona` (max 50), `theme_skin` (max 50).

---

### Gamification

#### GET /user/gamification

**Response:**
```json
{
  "xp": 150,
  "streak_current": 3,
  "streak_last_date": "2026-03-25",
  "total_ops": 42,
  "total_chars": 12500,
  "tools_used": { "uppercase": 5, "summarize": 2 },
  "discovered_tools": ["uppercase", "summarize"],
  "achievements": ["first_step", "getting_warmed_up"],
  "favorites": ["uppercase"],
  "saved_pipelines": [],
  "completed_quests": ["quest_1"],
  "daily_quest_id": "use_5_tools",
  "daily_quest_date": "2026-03-26",
  "daily_quest_completed": false
}
```

#### PUT /user/gamification

All fields optional. Same structure as GET response.

---

### Templates

#### GET /user/templates

**Response:** Array of `{ id, name, text, created_at, updated_at }`

#### POST /user/templates (201)

| Field | Type | Required |
|-------|------|----------|
| `name` | string (1–200) | yes |
| `text` | string (min 1) | yes |

#### PUT /user/templates/{template_id}

Fields optional: `name`, `text`.

#### DELETE /user/templates/{template_id} (204)

---

### UI Settings

#### GET /user/ui-settings

**Response:**
```json
{
  "tool_view": "grid",
  "keybindings": {},
  "panel_sizes": {}
}
```

#### PUT /user/ui-settings

All fields optional.

---

### Favorites

| Method | Endpoint | Status |
|--------|----------|--------|
| GET | `/user/favorites` | 200 |
| POST | `/user/favorites/{tool_id}` | 201 |
| DELETE | `/user/favorites/{tool_id}` | 204 |

---

### Tool Stats

#### GET /user/tool-stats

**Response:**
```json
{
  "stats": [
    { "tool_id": "uppercase", "total_uses": 42, "last_used_at": "2026-03-26T10:00:00Z" }
  ]
}
```

---

### Pipelines

#### GET /user/pipelines

**Response:** Array of pipeline objects with nested steps.

#### POST /user/pipelines (201)

| Field | Type | Required |
|-------|------|----------|
| `name` | string (1–200) | yes |
| `description` | string (max 500) | no |
| `steps` | array | yes |
| `steps[].step_order` | integer | yes |
| `steps[].tool_id` | string (max 100) | yes |
| `steps[].tool_label` | string (max 200) | yes |
| `steps[].config` | object | no |

#### PUT /user/pipelines/{pipeline_id}

All fields optional.

#### DELETE /user/pipelines/{pipeline_id} (204)

---

## Subscription

### GET /subscription/status

**Auth:** Yes

**Response:**
```json
{
  "tier": "free",
  "tool_uses_today": { "uppercase": 2 },
  "free_uses_per_tool": 3,
  "daily_login_bonus": false,
  "credit_balance": 5,
  "active_passes_count": 1,
  "region": "IN",
  "razorpay_subscription_id": null
}
```

### POST /subscription/checkout

Create Razorpay order for Pro subscription.

**Auth:** Yes

**Response:** `{ order_id, amount, currency, key_id, user_email, user_name }`

**Errors:** 400 (already Pro), 503 (payments not configured)

### POST /subscription/verify

| Field | Type | Required |
|-------|------|----------|
| `razorpay_order_id` | string | yes |
| `razorpay_payment_id` | string | yes |
| `razorpay_signature` | string | yes |

**Response:** `{ status: "success", tier: "pro" }`

### POST /subscription/cancel

**Auth:** Yes

**Response:** `{ status: "cancelled" }`

### POST /subscription/webhook

**Auth:** None (Razorpay signature verification)
**Header:** `x-razorpay-signature`

**Response:** `{ status: "ok" }`

---

## Passes & Credits

### GET /passes/catalog

**Auth:** None

| Param | Type | Default |
|-------|------|---------|
| `region` | string | Auto-detected from IP |

**Response:** `{ passes: [...], credit_packs: [...], region: "IN" }`

### GET /passes/active

**Auth:** Yes

**Response:** `{ passes: [...], credits: [...], total_credits: 15 }`

### POST /passes/order

**Auth:** Yes

| Field | Type | Required |
|-------|------|----------|
| `pass_id` | string | yes |
| `tool_ids` | string[] | no |
| `region` | string | no |

**Response:** `{ order_id, amount, currency, key_id, user_email, user_name }`

### POST /passes/credit-order

**Auth:** Yes

| Field | Type | Required |
|-------|------|----------|
| `pack_id` | string | yes |
| `region` | string | no |

### POST /passes/verify

| Field | Type | Required |
|-------|------|----------|
| `razorpay_order_id` | string | yes |
| `razorpay_payment_id` | string | yes |
| `razorpay_signature` | string | yes |
| `item_id` | string | yes |
| `item_type` | string | yes |
| `tool_ids` | string[] | no |

**Response:** `{ status: "success" }`

### POST /passes/spin

Weekly wheel spin. **Auth:** Yes.

**Response:** `{ reward_type, amount, pass_id, pass_name, message }`

### GET /passes/referral-code

**Auth:** Yes

**Response:** `{ referral_code, referral_url }`

### POST /passes/claim-referral

| Field | Type | Required |
|-------|------|----------|
| `code` | string (1–20) | yes |

---

## Operation History

All endpoints require authentication.

### GET /history

| Param | Type | Default | Range |
|-------|------|---------|-------|
| `page` | integer | 1 | min 1 |
| `page_size` | integer | 25 | 1–100 |
| `tool_id` | string | — | Filter by tool |

**Response:**
```json
{
  "items": [
    {
      "id": "uuid",
      "tool_id": "uppercase",
      "tool_label": "UPPERCASE",
      "tool_type": "api",
      "input_preview": "hello world",
      "output_preview": "HELLO WORLD",
      "input_length": 11,
      "output_length": 11,
      "status": "success",
      "created_at": "2026-03-26T10:00:00Z"
    }
  ],
  "total": 42,
  "page": 1,
  "page_size": 25,
  "has_more": true
}
```

### POST /history (201)

Record a new operation.

| Field | Type | Required |
|-------|------|----------|
| `tool_id` | string (1–100) | yes |
| `tool_label` | string (1–200) | yes |
| `tool_type` | string (1–20) | yes |
| `input_preview` | string (max 500) | yes |
| `output_preview` | string (max 500) | yes |
| `input_length` | integer (≥0) | yes |
| `output_length` | integer (≥0) | yes |
| `status` | string (max 20) | no |

### GET /history/stats/summary

**Response:** `{ total_operations, tools_breakdown: {}, recent_tools: [] }`

### GET /history/{entry_id}

Single entry by UUID.

### DELETE /history (204)

Clear all history.

### DELETE /history/{entry_id} (204)

Delete single entry.

---

## Share

### POST /share

**Auth:** Optional

| Field | Type | Required |
|-------|------|----------|
| `tool_id` | string (1–100) | yes |
| `tool_label` | string (1–200) | yes |
| `output_text` | string (1–50,000) | yes |

**Response:** `{ id: "uuid", share_url: "https://..." }`

Expires after 30 days.

### GET /share/{share_id}

**Auth:** None

**Response:**
```json
{
  "id": "uuid",
  "tool_id": "uppercase",
  "tool_label": "UPPERCASE",
  "output_text": "HELLO WORLD",
  "created_at": "2026-03-26T10:00:00Z"
}
```

**Errors:** 404 (not found), 410 (expired)

---

## Health Check

### GET /health

**Auth:** None

**Response:** `{ status: "ok" }`

---

## Error Format

```json
{
  "detail": "Error message"
}
```

| Code | Meaning |
|------|---------|
| 200 | Success |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request / validation error |
| 401 | Unauthorized |
| 404 | Not Found |
| 410 | Gone (expired resource) |
| 429 | Too Many Requests (rate limited) |
| 500 | Internal Server Error |
| 502 | Bad Gateway (payment provider error) |
| 503 | Service Unavailable (payments not configured) |

---

## Rate Limiting

| Scope | Limit |
|-------|-------|
| AI endpoints | 25 requests/min per IP |
| Free tier tools | 3 uses/tool/day (configurable) |
| Pro tier | Unlimited |
| Pass holders | Per pass definition |
