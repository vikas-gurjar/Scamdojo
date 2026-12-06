# SCAMDOJO — Project Context

> **Last updated:** 2026-12-06  
> **Repository:** `https://github.com/vikas-gurjar/Scamdojo.git`

## 1. What SCAMDOJO Is

**ScamDojo** (CS 706: Major Project - I, Department of Computer Science & Engineering, Indore Institute of Science & Technology) is a free, web-based security awareness training platform designed for Indian users (students and small organizations) to practice recognizing and responding to multi-channel social engineering scams in a safe, simulated environment.

### Core Capabilities (Planned in Project Synopsis)
- **Multi-Channel Scam Simulator:** Renders realistic scenarios across five India-relevant channels without sending real messages or calls:
  1. WhatsApp
  2. SMS
  3. Email
  4. UPI payment screens
  5. Phone-call scripts
- **India-Specific Scam Coverage:** 30–40 annotated scenarios covering patterns such as KYC fraud, digital arrest, UPI collect requests, fake job offers, and parcel scams.
- **Sensei Adaptive Engine (Rule-Based):**
  - Tracks learner accuracy per scam category using an Exponential Moving Average (`CategoryStats`).
  - Selects scenarios using a 60% weakest-category / 40% random split to prevent overfitting.
  - Adjusts difficulty dynamically (+1 level after 3 consecutive correct answers, -1 after 2 wrong answers).
  - Computes a weighted Personal Risk Score and provides immediate, explainable red-flag debriefs after submission.
- **Gamification & Trainer Analytics:** 7-belt progression curriculum (`Belt`, `UserBeltProgress`), streaks, and group-level trainer analytics (`TrainerGroup`).
- **Security Principle:** All scoring happens server-side; correct answers and red flags are never sent to the browser before the learner submits.

## 2. Tech Stack

> Based on the project synopsis; actual dependencies will be finalized once the application code is added to this repo.

- **Backend:** Python 3.13, Django (synopsis targets Django 5.0) + Django REST Framework — `TODO: confirm exact versions and requirements.txt`
- **Database:** SQLite (local development), PostgreSQL (production) — `TODO: confirm`
- **Frontend:** Django Templates + HTMX **or** React SPA + Tailwind CSS — `TODO: confirm`
- **Authentication:** Django built-in auth (`AbstractUser` extension) + Sessions / JWT — `TODO: confirm`
- **Testing & Security:** Django `TestCase`, `Pytest`, OWASP ZAP
- **Deployment:** Render.com or Railway.app free tier — `TODO: confirm`

## 3. Folder Structure

Current repository layout in `SCAMDOJO/`:

```text
SCAMDOJO/
├── .gitignore          # Python, Django, Node, IDE, and .env/secret exclusions
├── CONTEXT.md          # Project overview, stack, structure, run guide, ownership
├── PROGRESS.md         # Live sprint status, decisions log, and per-member logs
└── TEAM_WORKFLOW.md    # Branching, PR, and collaboration rules
```

Planned application structure (`TODO: confirm exact Django app and frontend directory names`):

```text
SCAMDOJO/
├── manage.py
├── requirements.txt
├── .env.example        # Sample environment variables (never commit .env)
├── scamdojo/           # Core Django project settings & root URLs (TODO: confirm)
├── apps/               # Domain apps: users, simulator, sensei, analytics (TODO: confirm)
└── ...
```

## 4. How to Run It

> **Current status:** This repository currently contains team-sync documentation and `.gitignore`. Application code has not been committed to `main` yet (`TODO: confirm` exact commands once the Django project is pushed).

Expected local setup once the Django app is added (`TODO: confirm`):

1. **Clone and enter the repository:**
   ```bash
   git clone https://github.com/vikas-gurjar/Scamdojo.git
   cd Scamdojo
   ```
2. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # macOS/Linux:
   source .venv/bin/activate
   ```
3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Configure environment variables:**
   - Copy `.env.example` to `.env` (once available) and set `SECRET_KEY`, `DEBUG=True`, and database config.
   - Never commit `.env` or any secrets.
5. **Run migrations and start the server:**
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```

## 5. Who Owns What

| Member | Branch | Role / Ownership |
| :--- | :--- | :--- |
| **Vikas (`vikas-gurjar`)** | `vikas` | Team Lead — reviews and merges PRs into `main`; module ownership: `TODO: confirm` |
| **member1** (`TODO: confirm real name`) | `member1` | `TODO: confirm` |
| **member2** (`TODO: confirm real name`) | `member2` | `TODO: confirm` |
| **member3** (`TODO: confirm real name`) | `member3` | `TODO: confirm` |

- **Faculty Advisor:** `TODO: confirm`
