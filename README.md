# spending-tracker — Claude Code Skill

A [Claude Code](https://claude.ai/code) skill that scaffolds a fully-functional local spending tracker app from scratch.

## What it builds

Running `/spending-tracker` in Claude Code generates:
- A **Flask + SQLite backend** that imports CSV exports from any bank
- A **vanilla JS dashboard** with category charts, cashflow view, and transaction editor
- A **generic CSV parser** that auto-detects column layout — no bank-specific configuration needed

## Onboarding

The skill walks through 4 setup questions via a clickable browser UI (rendered in the Claude Code preview panel):

1. Which spending categories to track
2. Whether to enable monthly budget limits
3. Whether to show spending insights (top category + month-over-month)
4. Dashboard style (simple list vs detailed charts)

## Installation

Copy this skill into your Claude Code skills directory:

```bash
cp -r . ~/.claude/skills/spending-tracker/
```

Then in any Claude Code session:

```
/spending-tracker ./my-finance-app
```

## Reference files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill instructions (phases 0–4) |
| `architecture.md` | DB schema, category rules engine, API route specs |
| `csv-formats.md` | Known bank CSV formats for reference |
| `frontend-guide.md` | UI patterns, JS conventions, CSS design system |
| `onboarding-features.md` | Conditional feature specs (budgets, insights, dashboard styles) |
| `onboarding.html` | Interactive setup wizard template |

## Built with

[Claude Code](https://claude.ai/code)
