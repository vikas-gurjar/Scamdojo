# SCAMDOJO — Team Progress

> Read this file before starting work. Edit **only your own section** (and your row in **In progress**) on your own branch, then open a PR to `main`.

## Current goal

Set up the team Git workflow, finalize architecture decisions (frontend choice, Django project layout), and scaffold the initial Django backend and core models.

## Done

- Initialized clean `SCAMDOJO` Git repository connected to `https://github.com/vikas-gurjar/Scamdojo.git`
- Added `.gitignore`, `CONTEXT.md`, `PROGRESS.md`, and `TEAM_WORKFLOW.md`
- Created team branches: `vikas`, `member1`, `member2`, `member3`

## In progress

| Name | Task | Branch |
| :--- | :--- | :--- |
| **Vikas** | Confirm module ownership, stack choices, and initial Django project setup | `vikas` |
| **member1** | `TODO: assign first task` | `member1` |
| **member2** | `TODO: assign first task` | `member2` |
| **member3** | `TODO: assign first task` | `member3` |

## Blocked

- *None currently.*

## Decisions made

| Date | Decision | Rationale | Decided by |
| :--- | :--- | :--- | :--- |
| 2026-12-06 | Use `main` as protected integration branch with per-member branches (`vikas`, `member1`, `member2`, `member3`) and PR reviews by Vikas | Prevents direct overwrites on `main` and keeps team sync structured | Vikas |
| 2026-12-06 | Keep all scoring and red-flag evaluation server-side | Prevents learners from inspecting answers/red flags in browser payloads before submission (per project synopsis) | Project Synopsis |
| 2026-12-06 | Use rule-based Sensei adaptive engine (EMA accuracy + 60/40 weak/random split) | Keeps adaptation explainable, deterministic, and zero-cost without external LLM API fees | Project Synopsis |

## Next up

- Confirm frontend approach (Django Templates + HTMX vs React SPA + Tailwind CSS) and update `CONTEXT.md` + `Decisions made`
- Assign module ownership across `vikas`, `member1`, `member2`, and `member3`
- Scaffold Django project (`manage.py`, `requirements.txt`, `.env.example`, custom `User` model, `Belt`, `Scenario`, `Attempt`, `CategoryStats`)
- Seed initial India-focused scam scenarios across the 5 channels (WhatsApp, SMS, Email, UPI, Phone call)

---

## Per-person log

### Vikas (`vikas`)
- **2026-12-06:** Created `SCAMDOJO` repo, connected GitHub remote (`vikas-gurjar/Scamdojo`), added `CONTEXT.md`, `PROGRESS.md`, `TEAM_WORKFLOW.md`, `.gitignore`, and initialized team branches (`vikas`, `member1`, `member2`, `member3`).

### member1 (`member1`)
- *No entries yet.*

### member2 (`member2`)
- *No entries yet.*

### member3 (`member3`)
- *No entries yet.*
