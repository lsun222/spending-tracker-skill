---
name: spending-tracker
description: Scaffold a local web spending tracker app from bank CSV exports. Use when the user wants to build a personal finance dashboard, import Chase/Capital One/Discover CSVs, or track monthly spending by category. Invoke directly with /spending-tracker.
disable-model-invocation: true
argument-hint: [project-directory]
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, mcp__Claude_Preview__preview_start, mcp__Claude_Preview__preview_eval, mcp__Claude_Preview__preview_stop
---

# Build a Local Spending Tracker

Scaffold a fully-functional personal finance web app that imports bank CSV exports and visualises spending by category, cashflow, and month. Work through the phases below in order. If a project directory already exists at `$ARGUMENTS`, skip to Phase 4 (verification). Otherwise run onboarding first, then build fresh.

## Supporting reference files (load when needed)
- Architecture decisions, DB schema, category system: [architecture.md](architecture.md)
- Bank CSV formats and parsing rules for all four banks: [csv-formats.md](csv-formats.md)
- Frontend UI patterns, JS conventions, CSS design system: [frontend-guide.md](frontend-guide.md)
- Conditional feature specs (budgets, insights, dashboard styles): [onboarding-features.md](onboarding-features.md)

---

## Phase 0 — Onboarding (new installs only)

Collect setup choices through an interactive browser UI rendered in the preview panel. Do **not** ask questions in chat.

### Steps

1. **Create project directory** — `mkdir -p <PROJECT_DIR>`.

2. **Write `onboarding.html`** to `<PROJECT_DIR>/onboarding.html` using the exact template at the end of this section.

3. **Configure preview server** — Check if `.claude/launch.json` exists in the current working directory.
   - If it does **not** exist, create it:
     ```json
     {
       "version": "0.0.1",
       "configurations": [
         {
           "name": "spending-tracker-onboarding",
           "runtimeExecutable": "python3",
           "runtimeArgs": ["-m", "http.server", "8744", "--directory", "<ABSOLUTE_PROJECT_DIR>"],
           "port": 8744
         }
       ]
     }
     ```
   - If it **already exists**, append the `"spending-tracker-onboarding"` entry into the `configurations` array. Do not overwrite existing entries.
   - Replace `<ABSOLUTE_PROJECT_DIR>` with the actual absolute path to the project directory.

4. **Start preview** — Call `preview_start` with `name: "spending-tracker-onboarding"`. Save the returned `serverId`.

5. **Prompt the user** — Say exactly:
   > "Your setup wizard is open in the preview panel. Click your choices for all 4 questions, then click **Confirm selections**. Let me know when you're done."

6. **Wait** for the user to say they're done (e.g. "done", "ready", "confirmed").

7. **Read answers** — Call `preview_eval` with `expression: "window.getAnswers()"`. Parse the JSON result:
   - `categories`: array of strings or `"all"` → **`CATEGORIES`** (if `"all"`, expand to all 11 standard categories; always append `Other`; `EXCLUDE` is reserved — never include it)
   - `budgets`: `"yes"` / `"no"` → **`BUDGETS_ENABLED`** true/false
   - `insights`: `"yes"` / `"no"` → **`INSIGHTS_ENABLED`** true/false
   - `style`: `"simple"` / `"detailed"` → **`DASHBOARD_STYLE`**
   - Set **`BUDGET_AMOUNTS`** = `{}` (empty — users set budgets from inside the app after launch).

8. **Stop preview** — Call `preview_stop` with the saved `serverId`.

9. Echo the confirmed choices as a brief summary, then proceed to **Phase 1**.

---

### Answer summary — what each response controls

| Answer | Controls |
|--------|----------|
| `CATEGORIES` | `STANDARD_CATEGORIES` list in `app.py`; bank category maps normalise to these names |
| `BUDGETS_ENABLED` | `budgets` DB table; `/api/budgets` routes; budget bar + marker in category list |
| `BUDGET_AMOUNTS` | Pre-populated rows in `budgets` table inserted on first run |
| `INSIGHTS_ENABLED` | Two extra dashboard cards: "Highest Category" detail + "vs Last Month" |
| `DASHBOARD_STYLE` | Whether doughnut chart, avg/month card, and detailed table columns are rendered |

---

### `onboarding.html` template

Write this file verbatim to `<PROJECT_DIR>/onboarding.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Spending Tracker — Setup</title>
<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  background: #f8f7f4; color: #1a1614;
  padding: 2rem 1.5rem 4rem; max-width: 680px; margin: 0 auto;
}
h1 { font-size: 1.4rem; font-weight: 700; margin-bottom: 0.2rem; }
.subtitle { font-size: 0.82rem; color: #7a7068; margin-bottom: 2rem; }
.progress { display: flex; gap: 6px; margin-bottom: 1.75rem; }
.pdot { width: 6px; height: 6px; border-radius: 50%; background: #ddd8d2; transition: background .25s; }
.pdot.done { background: #b8001f; }
.question {
  margin-bottom: 1.25rem; padding: 1.2rem 1.4rem;
  background: #fff; border: 1px solid #e8e4df; border-radius: 8px;
  transition: border-color .2s;
}
.question.answered { border-color: rgba(184,0,31,.35); }
.q-label { font-size: 0.6rem; font-weight: 600; letter-spacing: .18em; text-transform: uppercase; color: #b8001f; margin-bottom: .4rem; }
.q-text  { font-size: .9rem; font-weight: 600; color: #1a1614; margin-bottom: .85rem; line-height: 1.4; }
.q-hint  { font-size: .7rem; color: #7a7068; margin-bottom: .6rem; }
.options { display: flex; flex-wrap: wrap; gap: .45rem; }
.opt {
  font-size: .75rem; color: #5a4e48;
  background: #f8f7f4; border: 1px solid #ddd8d2; border-radius: 4px;
  padding: .38em .9em; cursor: pointer; transition: all .15s;
}
.opt:hover:not(.selected) { border-color: #b8001f; color: #b8001f; background: rgba(184,0,31,.04); }
.opt.selected { background: #b8001f; color: #fff; border-color: #b8001f; }
.opt.all-opt { font-weight: 600; border-style: dashed; }
#confirm {
  display: block; width: 100%; padding: .8em; margin-top: .5rem;
  font-size: .88rem; font-weight: 600; letter-spacing: .05em;
  color: #fff; background: #b8001f; border: none; border-radius: 6px;
  cursor: pointer; opacity: .3; pointer-events: none; transition: opacity .2s;
}
#confirm.ready { opacity: 1; pointer-events: auto; }
#confirm.done  { background: #2a6a2a; }
</style>
</head>
<body>
<h1>Spending Tracker Setup</h1>
<p class="subtitle">Answer 4 questions to configure your app — click to select, then confirm.</p>
<div class="progress">
  <div class="pdot" id="d0"></div><div class="pdot" id="d1"></div>
  <div class="pdot" id="d2"></div><div class="pdot" id="d3"></div>
</div>

<!-- Q1 -->
<div class="question" id="q0">
  <div class="q-label">Question 1 of 4</div>
  <div class="q-text">Which spending categories do you want to track?</div>
  <div class="q-hint">Select one or more, or choose "All categories"</div>
  <div class="options">
    <button class="opt all-opt" data-q="0" data-v="__all__">All categories</button>
    <button class="opt" data-q="0" data-v="Food &amp; Drink">Food &amp; Drink</button>
    <button class="opt" data-q="0" data-v="Groceries">Groceries</button>
    <button class="opt" data-q="0" data-v="Shopping">Shopping</button>
    <button class="opt" data-q="0" data-v="Travel">Travel</button>
    <button class="opt" data-q="0" data-v="Entertainment">Entertainment</button>
    <button class="opt" data-q="0" data-v="Health &amp; Wellness">Health &amp; Wellness</button>
    <button class="opt" data-q="0" data-v="Bills &amp; Utilities">Bills &amp; Utilities</button>
    <button class="opt" data-q="0" data-v="Personal Care">Personal Care</button>
    <button class="opt" data-q="0" data-v="Subscriptions">Subscriptions</button>
    <button class="opt" data-q="0" data-v="Gas">Gas</button>
    <button class="opt" data-q="0" data-v="Professional Services">Professional Services</button>
  </div>
</div>

<!-- Q2 -->
<div class="question" id="q1">
  <div class="q-label">Question 2 of 4</div>
  <div class="q-text">Do you want to set monthly spending limits per category?</div>
  <div class="options">
    <button class="opt" data-q="1" data-v="yes">Yes — I want budget limits</button>
    <button class="opt" data-q="1" data-v="no">No — just track spending</button>
  </div>
</div>

<!-- Q3 -->
<div class="question" id="q2">
  <div class="q-label">Question 3 of 4</div>
  <div class="q-text">Add spending insights to your dashboard?</div>
  <div class="options">
    <button class="opt" data-q="2" data-v="yes">Yes — highest category + month-over-month change</button>
    <button class="opt" data-q="2" data-v="no">No — keep it simple</button>
  </div>
</div>

<!-- Q4 -->
<div class="question" id="q3">
  <div class="q-label">Question 4 of 4</div>
  <div class="q-text">Which dashboard style do you prefer?</div>
  <div class="options">
    <button class="opt" data-q="3" data-v="simple">Simple — category list &amp; amounts only</button>
    <button class="opt" data-q="3" data-v="detailed">Detailed — doughnut chart, full summary &amp; table</button>
  </div>
</div>

<button id="confirm">Confirm selections →</button>

<script>
const ans = { categories: null, budgets: null, insights: null, style: null };
const done = [false, false, false, false];

function refresh() {
  done.forEach((v, i) => {
    document.getElementById('d' + i).classList.toggle('done', v);
    document.getElementById('q' + i).classList.toggle('answered', v);
  });
  document.getElementById('confirm').classList.toggle('ready', done.every(Boolean));
}

// Q1 multi-select
document.querySelectorAll('[data-q="0"]').forEach(btn => {
  btn.addEventListener('click', () => {
    if (btn.dataset.v === '__all__') {
      document.querySelectorAll('[data-q="0"]').forEach(b => b.classList.remove('selected'));
      btn.classList.add('selected');
      ans.categories = 'all';
    } else {
      document.querySelector('[data-q="0"][data-v="__all__"]').classList.remove('selected');
      btn.classList.toggle('selected');
      const sel = [...document.querySelectorAll('[data-q="0"].selected')].map(b => b.dataset.v);
      ans.categories = sel.length ? sel : null;
    }
    done[0] = ans.categories !== null;
    refresh();
  });
});

// Q2–Q4 single-select
[1, 2, 3].forEach(qi => {
  const keys = ['budgets', 'insights', 'style'];
  document.querySelectorAll(`[data-q="${qi}"]`).forEach(btn => {
    btn.addEventListener('click', () => {
      document.querySelectorAll(`[data-q="${qi}"]`).forEach(b => b.classList.remove('selected'));
      btn.classList.add('selected');
      ans[keys[qi - 1]] = btn.dataset.v;
      done[qi] = true;
      refresh();
    });
  });
});

document.getElementById('confirm').addEventListener('click', () => {
  if (!done.every(Boolean)) return;
  const btn = document.getElementById('confirm');
  btn.textContent = 'Selections confirmed ✓';
  btn.classList.add('done');
});

window.getAnswers = () => JSON.parse(JSON.stringify(ans));
refresh();
</script>
</body>
</html>
```

---

## Phase 1 — Project scaffold

1. Create the project directory (default `./spending-tracker` if no argument given).
2. **Delete any existing database** — run `rm -f <PROJECT_DIR>/spending.db` so the app always starts with an empty database. Never skip this step.
3. Create `requirements.txt` containing only `flask>=3.0.0`.
4. Create subdirectory `templates/`.
5. Confirm Python 3 is available with `python3 --version`. Do **not** suggest Node.js solutions — the stack is Python-only.
6. Tell the user to install dependencies: `pip install -r requirements.txt`.

---

## Phase 2 — Backend (`app.py`)

Build `app.py` in this order. Read [architecture.md](architecture.md) before writing any code.

### 2a. Imports and constants
- Standard library: `sqlite3`, `hashlib`, `csv`, `io`, `re`, `os`
- Flask imports: `Flask`, `request`, `jsonify`, `render_template`
- Define `STANDARD_CATEGORIES` — use the list from **`CATEGORIES`** (Q1 answer), or the defaults from [architecture.md](architecture.md).
- Define `SUBSCRIPTION_PATTERNS` — compiled regex list mapping merchant patterns to `"Subscriptions"`. Include Netflix, Hulu, Spotify, Apple, Google, YouTube, Amazon Prime, and similar.
- Define `CAPITAL_ONE_CATEGORY_MAP` and `DISCOVER_CATEGORY_MAP` — normalise bank category names to entries in `STANDARD_CATEGORIES`.

### 2b. Database
- `get_db()`: opens `spending.db` with `row_factory = sqlite3.Row`.
- `init_db()`: creates `transactions` and `category_rules` tables, runs `ALTER TABLE` migrations with `try/except`. If **`BUDGETS_ENABLED`**, also create the `budgets` table — but **do not insert any rows**; `BUDGET_AMOUNTS` is always `{}`. The database must be empty on first launch; all data comes from user CSV uploads. See [architecture.md](architecture.md) for all schemas.
- Call `init_db()` at app startup.

### 2c. CSV parsing

**Before writing any parsing code**, read the first 3–5 rows of every CSV the user has provided. Identify each file's columns, date format, and amount sign convention. Build parsers that match what you actually see — do not assume a fixed set of banks.

Core helpers (always build):
- `_parse_date(date_str)` — try `%m/%d/%Y` then `%Y-%m-%d`; raise `ValueError` if neither matches.
- `_make_row(...)` — `raw_hash = f"{date}|{description}|{amount_str}"` (no account name).

Generic column-detection parser (always build — this is the primary parser):
- `_match_col(h_lower, candidates)` — return the first matching original header name from a list of lowercase candidates.
- `_parse_generic(reader, account_name, account_type)` — auto-detects date, description, amount (single or split debit/credit), and category columns using candidate lists. Sign convention: negative amount = expense (most banks); positive = expense if no negatives present (Discover style); split debit/credit columns = debit is expense. Income rows: detect via `type`/`details` column value `ACH_CREDIT`. Skip payment rows (`ACH_DEBIT`, `Payment` type, or positive amounts on credit-card CSVs with a Type column).

Optional bank-specific parsers (only add when the user's CSVs require special handling not handled by the generic parser):
- See [csv-formats.md](csv-formats.md) for known formats.

`parse_csv(content, account_name, account_type)`:
- Always try the generic parser first.
- If it returns 0 rows, fall back to a bank-specific parser if headers are recognisable.
- Returns `(rows, format_name)`.

`insert_transactions(rows)`:
- Use plain `INSERT` with `sqlite3.IntegrityError` catch for dedup.
- On collision: if the existing row has `category='Other'` and the new row has a real category, **update** it: `UPDATE transactions SET category=? WHERE raw_hash=? AND category='Other'`. This fixes stale "Other" rows when the user re-uploads a CSV.

### 2d. Category rules engine
- `load_rules()`, `apply_user_rules(description, rules)`, `upsert_rule(match_type, match_value, category)`, `_merchant_key(description)`. See [architecture.md](architecture.md).

### 2e. API routes
Core routes (always build):
- `POST /api/upload`, `GET /api/spending`, `GET /api/cashflow`, `GET /api/months`, `GET /api/accounts`, `GET /api/accounts/detail`, `GET /api/transactions`, `PATCH /api/transaction/<id>`, `POST /api/reclassify/preview`, `POST /api/reclassify`, `GET /api/categories`, `GET /api/rules`, `DELETE /api/rules/<id>`, `DELETE /api/account/<name>`, `POST /api/reset`

Conditional routes:
- If **`BUDGETS_ENABLED`**: add `GET /api/budgets`, `POST /api/budgets`, `DELETE /api/budgets/<category>`. See [onboarding-features.md](onboarding-features.md).

### 2f. Run configuration
- Port **5001** (macOS port 5000 = AirPlay Receiver). `debug=True`.

---

## Phase 3 — Frontend (`templates/index.html`)

Read [frontend-guide.md](frontend-guide.md) and [onboarding-features.md](onboarding-features.md) before writing. Apply `DASHBOARD_STYLE`, `BUDGETS_ENABLED`, and `INSIGHTS_ENABLED` answers throughout.

1. **Head** — Chart.js 4.4.0 CDN; all CSS inline. Add `.simple-mode` / `.detailed-mode` body class based on `DASHBOARD_STYLE`.
2. **Header** — sticky; tab switcher, account filter, month filter, "Manage data ▾".
3. **Upload zone** — drag-and-drop; account label input; **no bank or account-type selector** (format is always auto-detected); toast. Always send `bank=auto` and `account_type=credit_card` in the upload form data.
4. **Dashboard panel** — summary cards (always: Total Spent, Transactions; detailed-only: Avg/Month); if `INSIGHTS_ENABLED`: add Top Spender insight card + vs Last Month card; category list; doughnut chart (detailed-only); transactions table.
5. **Cashflow panel** — income/spending/savings bar chart; summary cards; income table.
6. **Category editor popover** — search input; 🚫 Exclude pin; filtered list; flips above viewport bottom.
7. **Reclassify modal** — always shown (even when counts = 0); sliding window for substring rules.
8. **Manage data popover** — per-account delete; rules modal; if `BUDGETS_ENABLED`: "Edit budgets" button; "Delete all data".
9. **EXCLUDE visual treatment** — strikethrough rows; "Show excluded (N)" toggle; hidden by default.
10. If `BUDGETS_ENABLED`: budget bar markers on category list; over-budget red fill; `$actual / $budget` amounts. See [onboarding-features.md](onboarding-features.md).

---

## Phase 4 — Verification checklist

- [ ] `python3 app.py` starts without errors on port 5001.
- [ ] Upload a Chase credit card CSV → transactions appear in dashboard.
- [ ] Upload a Chase checking CSV → income in Cashflow; Zelle rows as expenses.
- [ ] Re-upload same CSV → 0 inserted (dedup works).
- [ ] Upload Capital One or Discover CSV → auto-detected.
- [ ] Change a category → reclassify modal always appears; partial match opens sliding window.
- [ ] Mark a transaction EXCLUDE → disappears from charts; reappears with "Show excluded" toggle.
- [ ] Delete a single account → only that account's rows removed.
- [ ] Category rules persist across reload.
- [ ] If `BUDGETS_ENABLED`: `/api/budgets` returns seeded amounts; budget bars visible in category list; over-budget categories show red fill.
- [ ] If `INSIGHTS_ENABLED`: insight cards appear on dashboard with correct values.
- [ ] If `DASHBOARD_STYLE = simple`: doughnut chart absent; Avg/Month card absent.

---

## Common pitfalls to avoid

- **Dedup hash must exclude account name** — re-importing under a different label must still deduplicate.
- **ACH_DEBIT rows in Chase checking must be skipped** — they are CC autopayments already in the credit card CSV.
- **Always show the reclassify modal**, even when `preview.partial === 0` — user needs the chance to save a future rule.
- **Popover positioning: never add `window.scrollY`** — popover is `position: fixed`. Measure `offsetHeight` after populating, flip above if not enough room below.
- **`ALTER TABLE` migrations must use `try/except`** — so existing databases upgrade safely.
- **Run Flask on port 5001**, not 5000 (macOS AirPlay Receiver).
- **Budget amounts are seeded once in `init_db()`** using `INSERT OR IGNORE` so re-runs don't overwrite user edits.
