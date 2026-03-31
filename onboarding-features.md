# Onboarding Features — Implementation Specs

Detailed specs for every conditional feature driven by the Phase 0 onboarding answers.

---

## Q1 — Custom categories (`CATEGORIES`)

### In `app.py`

Define `STANDARD_CATEGORIES` at the top of the file using the user's answer (or defaults):

```python
# Populated from onboarding Q1
STANDARD_CATEGORIES = [
    "Food & Drink", "Groceries", "Shopping", "Travel", "Entertainment",
    "Health & Wellness", "Bills & Utilities", "Personal Care", "Subscriptions",
    "Transfers", "Gas", "Professional Services", "Other",
]
# EXCLUDE is always reserved — do NOT add it to STANDARD_CATEGORIES
```

When the user provides their own list, use it verbatim but normalise casing (title case). Always ensure `"Other"` is present as a fallback.

### In bank category maps

Normalise bank-supplied categories to whichever entry in `STANDARD_CATEGORIES` is the closest match. If no match, fall back to `"Other"`.

---

## Q2 — Monthly budgets (`BUDGETS_ENABLED`)

### Database schema (add to `init_db()`)

```sql
CREATE TABLE IF NOT EXISTS budgets (
    category       TEXT PRIMARY KEY,
    monthly_budget REAL NOT NULL
);
```

Seed initial amounts from `BUDGET_AMOUNTS` using `INSERT OR IGNORE` (so user edits survive app restarts):

```python
BUDGET_AMOUNTS = {
    "Groceries": 500,
    "Dining":    300,
    # ... from onboarding answer
}

for cat, amount in BUDGET_AMOUNTS.items():
    conn.execute(
        "INSERT OR IGNORE INTO budgets (category, monthly_budget) VALUES (?, ?)",
        (cat, amount)
    )
```

### API routes

```
GET  /api/budgets                  → { "Groceries": 500, "Dining": 300, ... }
POST /api/budgets                  → body { category, amount } → upsert; return { ok: true }
DELETE /api/budgets/<category>     → remove budget for one category; return { ok: true }
```

### Frontend — budget bar in category list

When budgets are loaded, overlay a budget utilisation bar on each category row:

```html
<div class="cat-row">
  <span class="cat-dot"  style="background:#0071e3"></span>
  <span class="cat-name">Groceries</span>
  <div class="cat-bar-track">
    <!-- Spending bar fills by % of total (as before) -->
    <div class="cat-bar-fill" style="width:32%;background:#0071e3"></div>
    <!-- Budget marker line (only when budget set for this category) -->
    <div class="cat-budget-marker" style="left:79%"
         title="Budget: $630"></div>
  </div>
  <span class="cat-amount">$412 / $630</span>   <!-- actual / budget -->
  <span class="cat-pct over-budget">65%</span>  <!-- % of budget used; red when > 100% -->
</div>
```

**CSS for budget elements:**
```css
.cat-budget-marker {
  position: absolute; top: 0; width: 2px; height: 100%;
  background: rgba(0,0,0,0.25); border-radius: 1px;
}
.cat-pct.over-budget  { color: #ff3b30; font-weight: 600; }
.cat-pct.near-budget  { color: #ff9500; }   /* 80–100% */
.cat-bar-fill.over-budget { background: #ff3b30 !important; }
```

**JS logic in `renderCharts()`:**

```js
// After loading /api/budgets into allBudgets = { category: amount }
const budget  = allBudgets[cat];           // undefined if no budget set
const budPct  = budget ? (amt / budget * 100) : null;
const barColor = budPct > 100 ? '#ff3b30' : budPct > 80 ? '#ff9500' : color;
const markerLeft = budget ? Math.min((budget / maxCatAmount * 100), 100) : null;
```

**Global state additions:**
```js
let allBudgets = {};   // { category: monthlyAmount }

async function loadBudgets() {
  allBudgets = await fetch('/api/budgets').then(r => r.json());
}
```

Call `loadBudgets()` inside `refreshAll()`.

### Frontend — "Edit budgets" in Manage data popover

Add a button below "View category rules":

```js
const budgetBtn = document.createElement('button');
budgetBtn.textContent = '💰 Edit budgets';
budgetBtn.onclick = () => { closeAccountsPopover(); showBudgetsModal(); };
```

`showBudgetsModal()` renders a table of all categories with their budget amounts, inline editable inputs, and a save button per row. Calls `POST /api/budgets` on save.

---

## Q3 — Insights (`INSIGHTS_ENABLED`)

Computed **client-side** from `allSpending` — no new API route needed.

### Two insight cards added to the dashboard summary row

**Card 1 — Top Spender (enhanced)**

Replace the basic "Top Category" card with a richer version:

```
┌─────────────────────────┐
│  TOP CATEGORY           │
│  Groceries              │
│  $412  ↑ +12% vs last mo│
└─────────────────────────┘
```

JS:
```js
function getInsights() {
  const months    = Object.keys(allSpending).sort().reverse();
  const curTotals = aggregateByCategory({ [months[0]]: allSpending[months[0]] || {} });
  const prvTotals = months[1]
    ? aggregateByCategory({ [months[1]]: allSpending[months[1]] || {} })
    : {};

  const topCat    = Object.entries(curTotals).sort((a,b) => b[1]-a[1])[0];
  const prevAmt   = topCat ? (prvTotals[topCat[0]] || 0) : 0;
  const momPct    = prevAmt > 0
    ? ((topCat[1] - prevAmt) / prevAmt * 100).toFixed(1)
    : null;

  return { topCat, momPct };
}
```

**Card 2 — Month-over-Month change**

```
┌─────────────────────────┐
│  VS LAST MONTH          │
│  ↑ +8.3%                │
│  $2,840 → $3,075        │
└─────────────────────────┘
```

Show green (↓ spending = good) or red (↑ spending). Use `class="positive"` when spending went down, `class="negative"` when it went up.

JS:
```js
function getMoMChange() {
  const months  = Object.keys(allSpending).sort().reverse();
  if (months.length < 2) return null;
  const cur  = Object.values(allSpending[months[0]] || {}).reduce((a,b)=>a+b,0);
  const prev = Object.values(allSpending[months[1]] || {}).reduce((a,b)=>a+b,0);
  const pct  = prev > 0 ? ((cur - prev) / prev * 100) : null;
  return { cur, prev, pct };
}
```

Both functions are called inside `updateSummary()` and their output is used to update the extra card elements.

---

## Q4 — Dashboard style (`DASHBOARD_STYLE`)

### `'simple'` mode

Set `const DASHBOARD_STYLE = 'simple'` at the top of the `<script>` block.

**Hide:**
- Doughnut chart (`#doughnutChart` and its card wrapper)
- "Avg / Month" summary card
- Account column in the transactions table
- Category % column in the category list (`.cat-pct`)

**Show:**
- Category list with dot + name + amount only (simplified `.cat-row`)
- Two summary cards: Total Spent + Transactions

CSS rule added to `<style>`:
```css
body.simple-mode .chart-card:has(#doughnutChart) { display: none; }
body.simple-mode .cat-pct                         { display: none; }
body.simple-mode .col-account                     { display: none; }
body.simple-mode #avgMonthCard                    { display: none; }
```

Apply `document.body.classList.add('simple-mode')` on page load when `DASHBOARD_STYLE === 'simple'`.

### `'detailed'` mode

Default — full layout as described in [frontend-guide.md](frontend-guide.md). No changes from baseline.

---

## Combined example — all features enabled

When a user answers yes to Q2 and Q3 and chooses detailed mode, the dashboard summary row looks like:

```
┌──────────┐ ┌──────────┐ ┌──────────────────┐ ┌──────────────────┐ ┌──────────┐ ┌────────────────┐
│ TOTAL    │ │ TRANS-   │ │ TOP CATEGORY     │ │ VS LAST MONTH    │ │ AVG /    │ │ BUDGET STATUS  │
│ SPENT    │ │ ACTIONS  │ │ Groceries $412   │ │ ↑ +8.3%          │ │ MONTH    │ │ 3 over budget  │
│ $3,075   │ │ 42       │ │ ↑ +12% vs last   │ │ $2,840 → $3,075  │ │ $2,950   │ │ ⚠              │
└──────────┘ └──────────┘ └──────────────────┘ └──────────────────┘ └──────────┘ └────────────────┘
```

The "Budget Status" card (only when `BUDGETS_ENABLED`) shows how many categories are over their monthly limit.
