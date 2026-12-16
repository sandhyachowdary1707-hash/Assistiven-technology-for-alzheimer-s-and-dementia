# Assistive Technology for Alzheimer's and Dementia

A full-stack Flask and SQLite daily-living assistant prototype designed to support people living with Alzheimer's and dementia alongside their caregivers.

## Features

- **Unified Interactive Workspace (`/`, `/unified`, `/studio`)** — Combines the recipient home view, active reminder prompt, and caregiver portal in a single workspace.
- **Recipient Tablet Views**
  - **Screen A — Home (`/home`, `/screen-a`)**: Displays the current time, date, part of day, next scheduled task, daily schedule, and quick-dial caregiver/medical contacts.
  - **Screen B — Reminder Prompt (`/prompt`, `/prompt/<occ_id>`, `/screen-b`)**: Large confirmation (`DONE`) and limited snooze controls.
- **Caregiver Portal (`/caregiver`, `/screen-c`)** — Create and remove daily routines, manage quick contacts, monitor the `EVENT_LOG` audit trail, track task completion rate, and view escalation alerts.
- **3-Screen Showcase (`/all-screens`, `/showcase`)** — Side-by-side interactive view of Screens A, B, and C.
- **Deterministic Reminder Engine (`backend/reminder_engine.py`)** — Plans daily occurrences using a 7-bit `days_mask`, shows prompts on time, expires unconfirmed reminders after their time window (`missed`), enforces `max_snoozes`, and triggers caregiver alerts after consecutive misses on opted-in tasks.
- **Background Scheduler (`backend/scheduler_service.py`)** — Runs APScheduler every 10 seconds in persistent local environments (disabled automatically when `VERCEL` is set).

## Project Structure

```text
├── frontend/
│   └── templates/           # Jinja2 HTML templates (base, home, prompt, caregiver, unified_app, all_screens)
├── backend/
│   ├── __init__.py
│   ├── app.py               # Flask routes, caregiver actions, and JSON API endpoints
│   ├── reminder_engine.py   # Core deterministic reminder rules & state machine
│   └── scheduler_service.py # APScheduler integration
├── database/
│   ├── __init__.py
│   ├── schema.sql           # 6-table SQLite schema (CAREGIVER, PERSON, TASK, OCCURRENCE, EVENT_LOG, CONTACT)
│   ├── database.py          # Connection helper, initialization, seed data, and queries
│   ├── init_db.py           # Standalone database initialization script
│   └── assistant.db         # Local SQLite database
├── deployment/
│   ├── api/index.py         # Vercel WSGI entrypoint importing backend.app
│   ├── vercel.json          # Vercel rewrite configuration
│   ├── requirements.txt     # Python dependencies (Flask, APScheduler, python-dateutil)
│   └── .vercelignore        # Deployment ignore rules
├── tests/
│   └── test_reminder_engine.py # 10 unit tests (T1–T10) for reminder rules
└── docs/
    ├── implementation_plan.md
    ├── build_full_ipr_doc.py
    ├── capture_and_update_screenshots.py
    └── assets/              # Prototype figures and screen captures
```

## API Endpoints

- `GET /api/status` — Current time metadata, active prompt, completion rate, and alert count.
- `POST /api/confirm/<occ_id>` — Marks an occurrence `done` and logs confirmation.
- `POST /api/snooze/<occ_id>` — Snoozes an occurrence if within `max_snoozes`.
- `POST /api/trigger-test-prompt` — Triggers an immediate demo prompt.
- `POST /api/simulate-miss` — Simulates a missed occurrence to demonstrate caregiver escalation.
- `POST /api/reset-data` — Drops and re-seeds the SQLite database to its initial state.

## Running Locally

1. Create and activate a virtual environment:
   ```zsh
   python3 -m venv .venv
   source .venv/bin/activate
   ```
2. Install dependencies:
   ```zsh
   pip install -r deployment/requirements.txt
   ```
3. (Optional) Initialize/seed the SQLite database manually:
   ```zsh
   python database/init_db.py
   ```
4. Start the Flask development server:
   ```zsh
   python backend/app.py
   ```
5. Open `http://127.0.0.1:5000/` in your browser.

## Running Tests

With `pytest` installed in your environment:
```zsh
pytest tests/test_reminder_engine.py -v
```

## Deployment Note

Vercel configuration files (`vercel.json`, `requirements.txt`, `.vercelignore`, and `api/index.py`) are grouped under `deployment/`. If deploying directly to Vercel from the repository root without custom project settings, Vercel's default auto-discovery expects `vercel.json`, `requirements.txt`, and `api/` at the repository root.
