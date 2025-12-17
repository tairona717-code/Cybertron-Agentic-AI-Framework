# Contributing to Cybertron Framework

This repo implements a **governed agentic system**, not a demo.  
Please read before contributing:
- `agents/ALLSPARK.md` (Constitution)
- `agents/data_tracks_v1.2.md` (Protocol)
- `docs/Application_Security_Guide_v1.0.md` (Security)

---

## 1. No Order, No Action

Every change must correspond to a **Data Track** (task order):

- Create a track with unique `TRACK_ID`
- Define: purpose, scope, acceptance criteria, risk, rollback plan

**PRs without a referenced TRACK_ID will be rejected.**

---

## 2. Spec First, Code Second

Feature changes require:
1. **PRD** (if user-facing) → `specs/business/`
2. **SA/SD** (if architectural) → `specs/system/`

Small fixes can use a "Mini-SD" written directly in the Data Track.

---

## 3. Security First

All external inputs, DB calls, API calls, and tool invocations must comply with `docs/Application_Security_Guide_v1.0.md`.

**Every PR description must include:**
```
Security considerations: <brief description>
```

---

## 4. Tests Are Mandatory

| Change Type | Required Tests |
|-------------|----------------|
| New feature | Unit test (minimum) |
| Core flow change | E2E test update |
| Bug fix | Regression test |

**CI must pass before merge.**

---

## 5. Update Memory System

After fixing bugs or discovering patterns, update at least one:

| Folder | Purpose |
|--------|---------|
| `memory/mistakes/` | What went wrong, how to prevent |
| `memory/patterns/` | Reusable rules and decisions |
| `memory/sessions/` | Important iteration summaries |

---

## 6. PR Template

```markdown
## Linked Track
TRACK-YYYYMMDD-XX

## What Changed
- 

## Why
- 

## Tests
- [ ] Unit tests added/updated
- [ ] E2E tests added/updated (if applicable)

## Security Considerations
- 

## Rollback Plan
- 
```

---

## 7. Code Review Checklist

Reviewers should verify:
- [ ] Track ID exists and matches the change
- [ ] Spec exists (PRD/SA/SD or Mini-SD)
- [ ] Security considerations addressed
- [ ] Tests pass
- [ ] No forbidden actions (per ALLSPARK.md)
- [ ] Memory updated (if applicable)

---

## 8. Commit Message Format

```
[TRACK-YYYYMMDD-XX] <type>: <short description>

<optional body>
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`

Example:
```
[TRACK-20251217-001] feat: add momentum strategy generator

Implements RSI + MACD based momentum detection for STRATGEN_V1 pipeline.
```

---

> **Autobots, roll out — but follow the rules.**
