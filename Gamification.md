# Gamification

XP, streaks, achievements, daily quests, referrals, and the weekly spin.

---

## XP & Levels

### XP Earnings

| Action | XP |
|--------|-----|
| Use any tool | +10 |
| First use of a new tool | +25 (bonus) |
| Complete daily quest | +quest XP (varies) |
| Unlock achievement | +100 |

### Level Thresholds

| Level | XP Required |
|-------|-------------|
| 1 | 0 |
| 2 | 100 |
| 3 | 250 |
| 4 | 500 |
| 5 | 1,000 |

Progressive thresholds continue upward.

---

## Streaks

A streak tracks consecutive days of tool usage.

- **Increment:** Use any tool today and your last usage was yesterday
- **Reset:** If you missed yesterday, streak resets to 0
- **Stored as:** `streak_current` (integer) + `streak_last_date_new` (DATE)

### Streak Rewards

| Streak Days | Reward |
|-------------|--------|
| 3 | 3 credits |
| 7 | Quick Fix pass |
| 14 | Day Single pass |
| 21 | Day Triple pass |
| 30 | Day Five pass |
| 60 | Day All pass |
| 100 | Sprint All pass |

---

## Achievements

20+ unlockable achievements tracked as an append-only JSONB set.

### Getting Started

| Achievement | Condition | Icon |
|-------------|-----------|------|
| First Step | Use 1 tool | :dart: |
| Getting Warmed Up | 10 operations | :seedling: |

### Milestones

| Achievement | Condition | Icon |
|-------------|-----------|------|
| Power User | 100 operations | :muscle: |
| Unstoppable | 500 operations | :rocket: |
| Tool Explorer | Use 10 different tools | |

### Category Mastery

| Achievement | Condition |
|-------------|-----------|
| AI Magic | Use 5 AI tools |
| Code Wizard | Use 5 code tools |
| Language Master | Use all language tools |

### Behavioral

| Achievement | Condition |
|-------------|-----------|
| Night Owl | Use a tool between 12 AM–5 AM |
| Early Bird | Use a tool between 5–7 AM |
| Streak Hunter | Reach 7+ day streak |

### Social

| Achievement | Condition |
|-------------|-----------|
| Sharing Guru | Share a result |
| Referral Machine | Refer 3+ users |

Each achievement grants **+100 XP** when unlocked.

---

## Daily Quests

Each day, a quest is deterministically selected (hash-based, not random) from a pool of 20+ templates.

### Example Quests

- Use any tool 5 times
- Discover 3 new tools
- Use an AI tool
- Share a result

### Quest Completion

- Checked during tool usage in real-time
- Only one quest active per day
- Tracked via `daily_quest_id`, `daily_quest_date_new`, `daily_quest_completed`

### Quest Rewards

Weighted random selection:
- 3 credits
- Quick Fix pass
- Tinkerer pass
- Day Single pass

---

## Weekly Spin

Once per ISO week, users can spin a wheel for a random reward.

| Reward | Probability |
|--------|-------------|
| 1 credit | 35% |
| 3 credits | 25% |
| Quick Fix pass | 20% |
| Tinkerer pass | 12% |
| Day Single pass | 6% |
| Day All pass | 2% |

**Enforcement:** Composite PK `(user_id, iso_year, iso_week)` in `auth.user_spin_log` prevents multiple spins per week at the database level.

---

## Referral System

### How It Works

1. User generates a referral code (10-char URL-safe base64)
2. Shares the referral URL with friends
3. New user signs up and claims the code

### Rewards

| Party | Reward |
|-------|--------|
| Referrer | Day Triple pass + 5 credits |
| New user | 10 credits |

- Atomic transaction — both rewards granted or neither
- One-time claim per code per user
- Tracked via `referral_code` and `referred_by` on the user model

---

## Data Storage

### Database (Source of Truth)

All gamification data is stored in `activity.user_gamification`:

| Field | Type | Description |
|-------|------|-------------|
| `xp` | INTEGER | Total experience points |
| `streak_current` | INTEGER | Current consecutive days |
| `streak_last_date_new` | DATE | Last activity date |
| `total_ops` | INTEGER | Lifetime operation count |
| `total_chars` | BIGINT | Lifetime characters processed |
| `achievements` | JSONB | Append-only set of achievement IDs |
| `completed_quests` | JSONB | Append-only set of quest IDs |
| `daily_quest_id` | VARCHAR(50) | Today's quest identifier |
| `daily_quest_date_new` | DATE | Date quest was assigned |
| `daily_quest_completed` | BOOLEAN | Quest completion status |

### Supporting Tables

| Table | Schema | Purpose |
|-------|--------|---------|
| `user_discovered_tools` | activity | First-use tracking (composite PK: user_id + tool_id) |
| `user_favorite_tools` | activity | Favorited tools with sort order |
| `user_tool_stats` | activity | Lifetime per-tool aggregates |
| `user_daily_logins` | auth | One record per user per day |

### Frontend Sync

- **Pre-auth:** localStorage is a read-only cache
- **Post-auth:** Database is source of truth
- **Sync:** Lazy-loaded on first auth, debounced writes (500ms) on state changes
- **Speed detection:** Timestamps within 60s window for speed-based achievements

---

## Related API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/user/gamification` | Fetch full gamification state |
| PUT | `/user/gamification` | Update gamification state |
| POST | `/passes/spin` | Spin the weekly wheel |
| GET | `/passes/referral-code` | Get/generate referral code |
| POST | `/passes/claim-referral` | Claim a referral reward |
| GET | `/user/favorites` | List favorite tools |
| POST | `/user/favorites/{tool_id}` | Add favorite |
| DELETE | `/user/favorites/{tool_id}` | Remove favorite |
| GET | `/user/tool-stats` | Lifetime tool usage stats |
