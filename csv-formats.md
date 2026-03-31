# Bank CSV Formats & Parsing Rules

## Bank detection — `detect_bank(headers)`

Fingerprint the first row of the CSV to identify the bank:

| Return value       | Unique header field to check for          |
|--------------------|-------------------------------------------|
| `'chase_credit'`   | `"Transaction Date"` AND `"Memo"`         |
| `'chase_checking'` | `"Details"` AND `"Balance"`               |
| `'capital_one'`    | `"Card No."`                              |
| `'discover'`       | `"Trans. Date"`                           |
| `'unknown'`        | Fallback                                  |

Normalise headers before comparing: strip whitespace, lowercase.

---

## Chase Credit Card

**Header:** `Transaction Date, Post Date, Description, Category, Type, Amount, Memo`

**Date format:** `%m/%d/%Y`

**Amount sign:** negative = expense, positive = payment/return.

**Row handling:**

| `Type` value  | `Amount` | Action                                  |
|---------------|----------|-----------------------------------------|
| `Sale`        | negative | Include as expense (`abs(amount)`)      |
| `Return`      | positive | Include as expense with negative amount (credit back) — use `flow='expense'` and store as negative so it reduces totals |
| `Payment`     | any      | **Skip** — already tracked via checking |
| anything else | any      | Skip                                    |

**Category mapping:** Use the bank-supplied `Category` column as a starting point, then apply user rules and subscription override on top.

---

## Chase Checking

**Header:** `Details, Posting Date, Description, Amount, Type, Balance, Check or Slip #`

**Date format:** `%m/%d/%Y` (use `Posting Date` column)

**Row handling by `Details` (transaction type):**

| `Details` value        | `Amount` | Action                                                    |
|------------------------|----------|-----------------------------------------------------------|
| `ACH_CREDIT`           | positive | Include as **income** (`flow='income'`)                   |
| `CHASE_TO_PARTNERFI`   | negative | Include as **expense** — these are Zelle payments; category = `"Transfers"` |
| `ACH_DEBIT`            | any      | **Skip** — these are credit card autopayments; already in CC CSV |
| anything else          | any      | Skip                                                      |

**Why skip `ACH_DEBIT`?** Chase checking autopayments appear as a debit here AND as individual purchases in the credit card CSV. Skipping prevents double-counting every purchase.

---

## Capital One

**Header:** `Transaction Date, Posted Date, Card No., Description, Category, Debit, Credit`

**Date format:** `%Y-%m-%d`

**Amount:** `Debit` column = expense amount (positive number); `Credit` column = payment/refund. Treat rows with a non-empty `Debit` as expenses; skip rows where only `Credit` is populated (payments).

**Category normalisation** — map Capital One's categories to standard names:

```python
CAPITAL_ONE_CATEGORY_MAP = {
    "Dining":               "Food & Drink",
    "Groceries":            "Groceries",
    "Merchandise":          "Shopping",
    "Entertainment":        "Entertainment",
    "Healthcare":           "Health & Wellness",
    "Utilities":            "Bills & Utilities",
    "Automotive":           "Gas",
    "Travel":               "Travel",
    "Personal":             "Personal Care",
    "Transfers":            "Transfers",
    "Subscription":         "Subscriptions",
    "Other Travel":         "Travel",
    "Other Services":       "Other",
    # Add more as encountered
}
```

---

## Discover

**Header:** `Trans. Date, Post Date, Description, Amount, Category`

**Date format:** `%m/%d/%Y`

**Amount sign:** positive = expense, negative = payment/credit.

Include rows where `Amount > 0`; skip payments (`Amount <= 0`).

**Category normalisation:**

```python
DISCOVER_CATEGORY_MAP = {
    "Restaurants":          "Food & Drink",
    "Supermarkets":         "Groceries",
    "Amazon":               "Shopping",
    "Home":                 "Shopping",
    "Merchandise":          "Shopping",
    "Entertainment":        "Entertainment",
    "Medical Services":     "Health & Wellness",
    "Services":             "Bills & Utilities",
    "Gas & Automotive":     "Gas",
    "Travel/ Entertainment":"Travel",
    "Payments and Credits": None,   # skip
    "Cashback Bonus":       None,   # skip
}
```

---

## General parsing notes

- Always strip whitespace from every field before processing.
- Skip the header row; detect it by checking if `row[0]` equals the known header field.
- If `_parse_date()` raises a `ValueError`, skip the row and log a warning.
- Pass every parsed row through `apply_user_rules()` and then the subscription regex before storing the bank category.
- `_make_row()` must set `year_month = date[:7]` (first 7 characters of the ISO date string, e.g. `"2026-03"`).
