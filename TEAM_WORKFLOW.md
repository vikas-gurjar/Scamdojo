# SCAMDOJO — Team Workflow

Follow these rules for every change in this repository so the team stays in sync without merge conflicts or broken `main` builds.

## Core Rules

1. **Before starting:** Pull the latest `main` and read `PROGRESS.md` to see current goals, active tasks, blockers, and recent decisions.
2. **Never commit directly to `main`:** Everyone works on their own dedicated branch (`vikas`, `member1`, `member2`, `member3` — or feature branches off your branch if needed).
3. **Edit only your own section of `PROGRESS.md`:** Update only your own row in **In progress** and your own heading under **Per-person log** (avoid editing other teammates' log entries).
4. **After finishing work:** Update `PROGRESS.md`, commit your changes, push your branch to `origin`, and open a Pull Request (PR) targeting `main`.
5. **Lead reviews and merges:** **Vikas** (Team Lead) reviews every PR and merges approved changes into `main`.
6. **Log architecture decisions:** Any architecture, schema, API, or tooling decision goes into the **"Decisions made"** table in `PROGRESS.md` as part of your PR.

---

## Quick Git Cheat Sheet

### Starting a work session
```bash
# 1. Switch to main and pull latest changes
git checkout main
git pull origin main

# 2. Switch to your personal branch and sync it with main
git checkout <your-branch>
git merge main
```
*(Then open and read `PROGRESS.md` before coding.)*

### Finishing a work session
```bash
# 1. Check what changed and verify no .env / secrets are included
git status
git diff

# 2. Update your section in PROGRESS.md, then stage and commit
git add <files>
git commit -m "feat(<area>): short description of your change"

# 3. Push your branch to GitHub
git push origin <your-branch>
```
Then open a Pull Request on GitHub from `<your-branch>` → `main` and notify **Vikas** for review.

## Security Hygiene

- **Never commit** `.env`, API keys, database passwords, Django production `SECRET_KEY` values, or `db.sqlite3` with real user data.
- Always check `git status` and `git diff` before committing.
- If a new environment variable is needed, document its name (with a dummy value) in `.env.example` and mention it in your PR.
