# Frontend Guide

## Key design decisions

- Everything lives in one file: `templates/index.html`.
- No build step, no npm. Chart.js loaded from CDN.
- All CSS is inline inside a `<style>` block in `<head>`.
- All JS is inline inside a `<script>` block at the end of `<body>`.
- Use `escHtml(s)` on every string from the DB before injecting into innerHTML.

---

## Colour palette

20 distinct category colours used consistently across the category list, doughnut chart, and transaction badges:

```js
const COLORS = [
  '#0071e3','#ff6b35','#34c759','#ff9500','#af52de',
  '#5ac8fa','#ff2d55','#30b0c7','#a2845e','#636366',
  '#ff6961','#77dd77','#fdfd96','#84b6f4','#fdcae1',
  '#b39eb5','#ffb347','#87ceeb','#dea5a4','#99c5c4',
];
```

Assign colours by index (`COLORS[i % COLORS.length]`) so the same category always gets the same colour within a single render pass.

---

## Onboarding-driven constants (set at top of `<script>`)

These are baked in at build time based on onboarding answers:

```js
// Q4 — set by onboarding; controls which UI sections are rendered
const DASHBOARD_STYLE = 'detailed';   // 'simple' | 'detailed'

// Q2 — set by onboarding; enables budget bar and /api/budgets calls
const BUDGETS_ENABLED = false;        // true | false

// Q3 — set by onboarding; enables insight cards in updateSummary()
const INSIGHTS_ENABLED = false;       // true | false
```

## Global state

```js
let doughnutChart, cashflowChart;   // Chart.js instances
let allSpending      = {};           // { "YYYY-MM": { category: amount } }
let allTransactions  = [];           // flat array from /api/transactions
let allKnownCategories = [];         // from /api/categories (excludes EXCLUDE)
let allBudgets       = {};           // { category: monthlyAmount } — only used when BUDGETS_ENABLED
let currentTab       = 'dashboard';
let showExcluded     = false;        // toggle for EXCLUDE rows in table
```

---

## Data flow

```
refreshAll()
  ├── loadMonths()       → populates #monthSelect
  ├── loadAccounts()     → populates #accountFilter
  ├── loadCategories()   → fills allKnownCategories
  ├── loadBudgets()      → fills allBudgets  [only when BUDGETS_ENABLED]
  ├── loadSpending()     → sets allSpending → renderCharts() + updateSummary()
  └── loadTransactions() → sets allTransactions → renderTransactions()
```

Call `refreshAll()` after every upload, category change, account delete, and reset.

---

## Category list (replaces bar chart)

Build a `.cat-list` div with one `.cat-row` per category, sorted descending by amount:

```html
<div class="cat-row" onclick="filterByCategory('Food & Drink')">
  <span class="cat-dot"   style="background:#0071e3"></span>
  <span class="cat-name">Food & Drink</span>
  <div  class="cat-bar-track">
    <div class="cat-bar-fill" style="width:32.1%;background:#0071e3"></div>
  </div>
  <span class="cat-amount">$412.50</span>
  <span class="cat-pct">32.1%</span>
</div>
```

Clicking a row calls `filterByCategory(cat)`, which sets `#categoryFilter` and reloads transactions. Clicking the same category again deselects it.

---

## Category editor popover

Triggered by clicking a category badge in the transactions table.

**Structure (top to bottom):**
1. `<input>` — search/type new category (autofocused)
2. Pinned EXCLUDE div — `🚫 Exclude from tracking`; `.active` class when current category is EXCLUDE
3. `<ul>` — filtered list of known categories; `.active` class on current category

**Positioning (IMPORTANT):**
```js
// Populate list FIRST so offsetHeight is accurate
renderList('');
input.focus();

const rect  = event.target.getBoundingClientRect();
const ph    = popover.offsetHeight;
const below = window.innerHeight - rect.bottom - 8;
const above = rect.top - 8;
const top   = (below >= ph || below >= above)
  ? rect.bottom + 4
  : Math.max(8, rect.top - ph - 4);

popover.style.top  = top + 'px';
popover.style.left = Math.min(rect.left, window.innerWidth - 230) + 'px';
```

Never add `window.scrollY` — the popover is `position: fixed`.

---

## Reclassify modal — always show it

After `PATCH /api/transaction/<id>` succeeds, **always** fetch the preview and show the modal — even when `preview.partial === 0`. A unique transaction today (e.g. a one-off Zelle payment) may recur next month, so the user needs the chance to save a partial-match rule for future imports.

**Modal states:**

When `preview.exact === 0 && preview.partial === 0`:
- Title: *"Save a rule for future imports?"*
- Body: *"No other transactions match right now, but you can save a rule so future imports are automatically categorised."*
- Buttons: "Choose substring to match ›" (opens sliding window) | "Skip — don't save a rule"

When matches exist:
- Title: *"Reclassify other transactions?"*
- Buttons: "Exact name match (N)" (conditional on exact > 0) | "Choose substring to match › (N or 'saves rule for future')" | "Keep other transactions as-is"

**Skip EXCLUDE:** Do not show the modal when `newCategory === 'EXCLUDE'`.

---

## Sliding window

A dual-range slider where both thumbs sit on the same track. The user selects a substring of the transaction description.

**HTML structure:**
```html
<div class="sw-sliders-wrap">
  <div class="sw-track-fill" id="swFill"></div>   <!-- coloured fill between thumbs -->
  <input type="range" id="swStart" min="0" max="N" />
  <input type="range" id="swEnd"   min="0" max="N" />
</div>
```

Both `<input>` elements are `position: absolute; width: 100%` so they overlap. The fill div is positioned with `left` and `width` percentages.

**Debounce the preview call** (220 ms) — fires a `POST /api/reclassify/preview` with `{ match_string }` and shows the count live.

---

## EXCLUDE visual treatment

```css
.tx-excluded td         { opacity: 0.45; }
.tx-excluded .tx-desc   { text-decoration: line-through; }
.badge-exclude          { background: #f2f2f7 !important; color: #8e8e93 !important; }
```

In `renderTransactions()`:
- Separate `allTransactions` into `active` (category !== 'EXCLUDE') and `excluded` arrays.
- `visible = showExcluded ? [...active, ...excluded] : active`
- Update the checkbox label: `Show excluded (N)` where N = excluded.length.
- Excluded rows get `class="tx-excluded"` on the `<tr>` and `.badge-exclude` on the badge.
- Badge text shows `🚫 Excluded` instead of the category name.
- The Transactions count card uses `active.length`, not `allTransactions.length`.

---

## Cashflow tab

Grouped bar chart with three datasets: Income (green `#34c759`), Spending (orange `#ff6b35`), Savings (blue `#0071e3`, red `#ff3b30` when negative).

Summary cards: Total Income, Total Spending, Net Savings (green/red), Savings Rate (% of income saved).

Income transactions table below the chart — fetched with `flow=income`.

---

## Account management popover

Opened by the "Manage data ▾" button in the header. Contains:
- List of accounts with row counts and individual delete buttons (each triggers `DELETE /api/account/<name>` after a `confirm()` dialog).
- "View category rules" button → opens a separate modal showing the `category_rules` table with delete buttons per rule.
- "Delete all data" button → `POST /api/reset` after `confirm()`.

Position: `fixed`, below the button, right-aligned to the button's right edge.

---

## Simple vs detailed mode (Q4)

Apply `document.body.classList.add('simple-mode')` on page load when `DASHBOARD_STYLE === 'simple'`. CSS handles the rest:

```css
/* Simple mode — hide detailed elements */
body.simple-mode .doughnut-card  { display: none; }  /* doughnut chart card */
body.simple-mode #avgMonthCard   { display: none; }  /* Avg/Month summary card */
body.simple-mode .cat-pct        { display: none; }  /* % column in category list */
body.simple-mode .col-account    { display: none; }  /* Account column in tx table */
```

In `detailed` mode (default), all elements are visible — no class added to `<body>`.

Give the doughnut chart card `class="chart-card doughnut-card"` and the avg/month card `id="avgMonthCard"` so the CSS rules above can target them.

---

## Insights cards (Q3)

When `INSIGHTS_ENABLED`, `updateSummary()` populates two extra cards. Compute from `allSpending` client-side — no new API route needed:

```js
// Inside updateSummary()
if (INSIGHTS_ENABLED) {
  const months = Object.keys(allSpending).sort().reverse();

  // Card: Top category with MoM comparison
  const curMonth  = allSpending[months[0]] || {};
  const prevMonth = allSpending[months[1]] || {};
  const topEntry  = Object.entries(curMonth).sort((a,b) => b[1]-a[1])[0];
  if (topEntry) {
    const [topCat, topAmt] = topEntry;
    const prevAmt = prevMonth[topCat] || 0;
    const momPct  = prevAmt > 0 ? ((topAmt - prevAmt) / prevAmt * 100) : null;
    $('insightTopCat').textContent    = topCat;
    $('insightTopAmt').textContent    = fmt(topAmt);
    $('insightTopMom').textContent    = momPct !== null
      ? `${momPct > 0 ? '↑' : '↓'} ${Math.abs(momPct).toFixed(1)}% vs last mo`
      : '';
    $('insightTopMom').className      = momPct > 0 ? 'sub negative' : 'sub positive';
  }

  // Card: Month-over-month total change
  if (months.length >= 2) {
    const cur  = Object.values(curMonth).reduce((a,b)=>a+b,0);
    const prev = Object.values(prevMonth).reduce((a,b)=>a+b,0);
    const pct  = prev > 0 ? ((cur - prev) / prev * 100) : null;
    $('insightMom').textContent    = pct !== null ? `${pct > 0 ? '↑' : '↓'} ${Math.abs(pct).toFixed(1)}%` : '—';
    $('insightMom').className      = 'value ' + (pct > 0 ? 'negative' : 'positive');
    $('insightMomSub').textContent = pct !== null ? `${fmt(prev)} → ${fmt(cur)}` : '';
  }
}
```

HTML for insight cards (added to the `.summary-row` only when `INSIGHTS_ENABLED`):

```html
<!-- Top category insight -->
<div class="card">
  <div class="label">Top Category</div>
  <div class="value" id="insightTopCat" style="font-size:16px">—</div>
  <div id="insightTopAmt" style="font-size:13px;font-weight:600;margin-top:2px">—</div>
  <div class="sub" id="insightTopMom">—</div>
</div>

<!-- Month-over-month total -->
<div class="card">
  <div class="label">vs Last Month</div>
  <div class="value" id="insightMom">—</div>
  <div class="sub" id="insightMomSub">—</div>
</div>
```

---

## Budget management modal (Q2)

When `BUDGETS_ENABLED`, add a "💰 Edit budgets" button to the Manage data popover (below "View category rules"). Clicking it opens `showBudgetsModal()`:

```js
async function showBudgetsModal() {
  document.getElementById('budgetsModal')?.remove();
  const budgets = await fetch('/api/budgets').then(r => r.json());
  const cats    = allKnownCategories;

  const backdrop = document.createElement('div');
  backdrop.className = 'modal-backdrop';
  backdrop.id = 'budgetsModal';

  backdrop.innerHTML = `
    <div class="modal" style="width:420px">
      <h3>Monthly Budgets</h3>
      <p>Set a monthly spending limit per category. Leave blank to remove the limit.</p>
      <div style="display:flex;flex-direction:column;gap:8px;max-height:50vh;overflow-y:auto;margin-bottom:16px">
        ${cats.map(cat => `
          <div style="display:flex;align-items:center;gap:10px">
            <span style="flex:1;font-size:13px">${escHtml(cat)}</span>
            <input type="number" min="0" step="10"
                   style="width:90px;font-size:13px;border:1px solid #d1d1d6;border-radius:7px;padding:5px 8px"
                   data-cat="${escHtml(cat)}"
                   value="${budgets[cat] || ''}"
                   placeholder="no limit" />
          </div>`).join('')}
      </div>
      <div style="display:flex;gap:8px;justify-content:flex-end">
        <button class="modal-skip" id="budgetCancel" style="width:auto;padding:8px 16px">Cancel</button>
        <button class="primary" id="budgetSave" style="padding:8px 16px">Save budgets</button>
      </div>
    </div>`;

  backdrop.querySelector('#budgetCancel').onclick = () => backdrop.remove();
  backdrop.querySelector('#budgetSave').onclick = async () => {
    const inputs = backdrop.querySelectorAll('input[data-cat]');
    for (const inp of inputs) {
      const cat = inp.dataset.cat;
      const val = parseFloat(inp.value);
      if (!isNaN(val) && val > 0) {
        await fetch('/api/budgets', { method:'POST', headers:{'Content-Type':'application/json'},
          body: JSON.stringify({ category: cat, amount: val }) });
      } else if (inp.value === '' && budgets[cat]) {
        await fetch(`/api/budgets/${encodeURIComponent(cat)}`, { method:'DELETE' });
      }
    }
    backdrop.remove();
    await refreshAll();
    showToast('Budgets saved.', 'success');
  };

  backdrop.addEventListener('click', e => { if (e.target === backdrop) backdrop.remove(); });
  document.body.appendChild(backdrop);
}
```

---

## Utility helpers

```js
const $   = id => document.getElementById(id);
const fmt = n  => '$' + (+n).toLocaleString('en-US', {minimumFractionDigits:2, maximumFractionDigits:2});

function escHtml(s) {
  return String(s)
    .replace(/&/g,'&amp;').replace(/</g,'&lt;')
    .replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}

function formatMonth(ym) {
  const [y,m] = ym.split('-');
  return new Date(+y, +m-1, 1).toLocaleString('en-US', {month:'long', year:'numeric'});
}
```
