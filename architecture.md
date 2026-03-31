# Architecture Reference

## Tech stack decisions

| Concern        | Choice                          | Reason                                              |
|----------------|---------------------------------|-----------------------------------------------------|
| Web framework  | Flask 3.x                       | Zero-config, single-file backend, pure Python       |
| Database       | SQLite via stdlib `sqlite3`     | No install required, file-based, portable           |
| ORM            | None — raw SQL                  | Keeps dependencies to `flask` only                  |
| Frontend       | Vanilla JS + Chart.js 4.4.0 CDN | No build step; single HTML file                     |
| Node.js        | **Not used**                    | Avoid if not already installed                      |
| Port           | **5001**                        | macOS AirPlay Receiver occupies 5000                |

## Database schema

### Always-present tables

```sql
CREATE TABLE IF NOT EXISTS transactions (
    id           INTEGER PRIMARY KEY AUTOINCREMENT,
    date         TEXT NOT NULL,
    year_month   TEXT NOT NULL,          -- "YYYY-MM" for grouping
    description  TEXT NOT NULL,
    amount       REAL NOT NULL,          -- always positive
    category     TEXT NOT NULL,
    account      TEXT NOT NULL,          -- user-supplied label
    account_type TEXT DEFAULT 'credit_card',  -- 'credit_card' | 'checking'
    flow         TEXT DEFAULT 'expense',      -- 'expense' | 'income'
    raw_hash     TEXT UNIQUE              -- dedup key (see below)
);

CREATE TABLE IF NOT EXISTS category_rules (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    match_type  TEXT NOT NULL,           -- 'exact' | 'substring'
    match_value TEXT NOT NULL,
    category    TEXT NOT NULL,
    created_at  TEXT DEFAULT (datetime('now')),
    UNIQUE(match_type, match_value)      -- enables INSERT OR REPLACE upsert
);
```

### Conditional table — budgets (only when `BUDGETS_ENABLED`)

```sql
CREATE TABLE IF NOT EXISTS budgets (
    category       TEXT PRIMARY KEY,
    monthly_budget REAL NOT NULL
);
```

Seed from `BUDGET_AMOUNTS` using `INSERT OR IGNORE` so user edits survive restarts. See [onboarding-features.md](onboarding-features.md) for full seeding code.

### ALTER TABLE migrations (add in `init_db()`)
```python
for col, definition in [
    ("account_type", "TEXT DEFAULT 'credit_card'"),
    ("flow",         "TEXT DEFAULT 'expense'"),
]:
    try:
        conn.execute(f"ALTER TABLE transactions ADD COLUMN {col} {definition}")
    except sqlite3.OperationalError:
        pass  # column already exists — safe to ignore
```

## Deduplication strategy

```python
raw_hash = f"{date}|{description}|{amount_str}"
```

**Do not include account name in the hash.** If the same CSV is re-imported under a different account label, the hash must still match so duplicates are rejected.

On insert, use `INSERT OR IGNORE INTO transactions ... VALUES ...` and compare `rowcount` to count skipped rows.

## Flow classification

| Row type                        | `flow`    | `account_type` |
|---------------------------------|-----------|----------------|
| Credit card purchases           | expense   | credit_card    |
| Checking debit (Zelle, etc.)    | expense   | checking       |
| Checking ACH_CREDIT (payroll)   | income    | checking       |
| Checking ACH_DEBIT              | **skip**  | —              |
| Credit card payments (AUTOMATIC PAYMENT) | **skip** | —     |

ACH_DEBIT rows are credit card autopayments — they are already captured in the credit card CSV, so skipping them prevents double-counting.

## Category priority order (highest → lowest)

1. **User rules** — exact match first, then substring match (from `category_rules` table)
2. **Subscription override** — `SUBSCRIPTION_PATTERNS` regex applied after user rules
3. **Bank-supplied category** — normalised via `CAPITAL_ONE_CATEGORY_MAP` / `DISCOVER_CATEGORY_MAP`
4. **Fallback** — `"Other"`

## Standard category names

Define `STANDARD_CATEGORIES` in `app.py` using the user's onboarding Q1 answer. Default list:

`Food & Drink`, `Groceries`, `Shopping`, `Travel`, `Entertainment`,
`Health & Wellness`, `Bills & Utilities`, `Personal Care`, `Subscriptions`,
`Transfers`, `Gas`, `Professional Services`, `Other`

`EXCLUDE` is a **reserved sentinel** — never add it to `STANDARD_CATEGORIES`. It is stored in the DB but filtered from all charts, totals, and `/api/categories`. The frontend shows excluded rows with strikethrough styling behind a "Show excluded" toggle.

## API route reference

### Always-present routes

| Method | Route                        | Purpose                                                  |
|--------|------------------------------|----------------------------------------------------------|
| POST   | `/api/upload`                | Parse & insert CSV; returns `{inserted, skipped, bank}`  |
| GET    | `/api/spending`              | Spending by category per month (excludes EXCLUDE)        |
| GET    | `/api/cashflow`              | Income / spending / savings per month                    |
| GET    | `/api/months`                | Distinct `year_month` values, newest first               |
| GET    | `/api/accounts`              | Distinct account labels                                  |
| GET    | `/api/accounts/detail`       | Account labels with transaction counts                   |
| GET    | `/api/transactions`          | Supports `flow`, `month`, `account`, `category` params   |
| PATCH  | `/api/transaction/<id>`      | Update category; auto-saves exact rule                   |
| POST   | `/api/reclassify/preview`    | Counts of exact + partial matches for other transactions |
| POST   | `/api/reclassify`            | Bulk re-categorise + save rule                           |
| GET    | `/api/categories`            | Distinct categories (excludes EXCLUDE)                   |
| GET    | `/api/rules`                 | All category rules                                       |
| DELETE | `/api/rules/<id>`            | Delete a single rule                                     |
| DELETE | `/api/account/<name>`        | Delete all transactions for one account                  |
| POST   | `/api/reset`                 | Delete all transactions                                  |

### Conditional routes — budgets (only when `BUDGETS_ENABLED`)

| Method | Route                        | Purpose                                                  |
|--------|------------------------------|----------------------------------------------------------|
| GET    | `/api/budgets`               | Returns `{category: amount}` dict for all set budgets    |
| POST   | `/api/budgets`               | Body `{category, amount}` → upsert; returns `{ok: true}` |
| DELETE | `/api/budgets/<category>`    | Remove budget for one category; returns `{ok: true}`     |
