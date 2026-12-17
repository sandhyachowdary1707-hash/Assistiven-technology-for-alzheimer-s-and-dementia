# Assistive Technology for Alzheimer's and Dementia

<img width="1470" height="918" alt="Screenshot 2026-12-17 at 11 43 58 AM" src="https://github.com/user-attachments/assets/9de45abc-86fa-431f-9e26-148835864a58" />

A calm, easy-to-use **daily-living assistant web application** built for people living with early-stage Alzheimer's or dementia and their family caregivers.

---

## What Is This Project About?

### The Problem
People living with memory loss often forget everyday essentials—like taking blood pressure medication, eating meals on time, or going for a walk. Standard smartphone reminders are cluttered, confusing, and easy to dismiss by mistake. Meanwhile, family caregivers feel constant anxiety and often either check in too much or miss warning signs when routines slip.

### Our Solution
This application gives **both the person and their caregiver** a simple, stress-free system that works together:
- **For the person with dementia:** A clutter-free tablet screen showing the time of day, what is coming up next, gentle voice-assisted reminders, and large one-tap buttons for **DONE**, **Snooze**, or calling trusted family/doctors.
- **For the caregiver:** A dedicated management portal to set daily routines, keep an automatic activity log, track completion rates, and receive alerts **only when it truly matters** (after consecutive missed reminders on important tasks, avoiding false alarms).

---

## How It Works — Step by Step

1. **Step 1: The Caregiver Sets Up the Daily Routine (`Caregiver Portal`)**
   - A family member adds daily tasks (e.g., *"Take morning blood pressure medication"* at `09:00`, *"Have your lunch"* at `12:30`), chooses which days of the week each task repeats, sets how many snoozes are allowed, sets how long the task stays open, and opts in for alerts on critical tasks.
   - The caregiver also adds trusted quick-dial contacts (e.g., daughter, GP, nurse).

2. **Step 2: The Person Sees a Calm Home Screen (`Screen A: Home`)**
   - Instead of overwhelming lists, the screen clearly shows the day, date, current time, part of day (*Morning, Afternoon, Evening, Night*), the next upcoming task, and large one-tap call buttons.

3. **Step 3: An On-Time Reminder Appears (`Screen B: Reminder Prompt`)**
   - At the exact scheduled time, the background scheduler triggers a clear reminder screen with optional audio chimes and browser voice read-aloud (`Web Speech API`).
   - The person has just two simple choices: tap the large **DONE** button, or tap **Snooze** (up to the limit set by the caregiver).

4. **Step 4: Smart Safety Net & Escalation**
   - If the person taps **DONE**, the task is marked complete and any miss streak resets to zero.
   - If the person does not respond before the caregiver's time window expires, the system automatically marks that occurrence as **missed**.
   - **No alarm fatigue:** A single accidental miss does not spam the caregiver. Only **2 consecutive misses** on an opted-in task trigger a caregiver escalation alert.

5. **Step 5: Complete Visibility & History**
   - Every prompt, snooze, completion, and miss is saved to an audit log (`EVENT_LOG`), allowing caregivers to review daily patterns and monitor the overall completion rate.
   - An interactive **Unified Workspace (`/`)** and **3-Screen Showcase (`/all-screens`)** also let investors and evaluators test live prompts, simulate missed tasks, and reset demo data in seconds.

---

## Skills & Technologies Used

| Area | Skills & Technologies | Why It Matters |
|---|---|---|
| **Backend & Web API** | Python, Flask (`backend/app.py`) | Serves all screens and REST API endpoints (`/api/status`, `/api/confirm`, `/api/snooze`, demo triggers). |
| **Core Business Logic** | Deterministic Rule Engine (`backend/reminder_engine.py`) | Pure Python state machine enforcing 5 predictable, testable rules—no black-box surprises in healthcare routines. |
| **Background Automation** | `APScheduler` (`backend/scheduler_service.py`) | Automatically checks due reminders and expired time windows every 10 seconds in local environments. |
| **Database Design** | SQLite & SQL (`database/schema.sql`, `database/database.py`) | Zero-setup, single-file 6-table relational database (`CAREGIVER`, `PERSON`, `TASK`, `OCCURRENCE`, `EVENT_LOG`, `CONTACT`) keeping personal routine data local and private. |
| **Frontend & Accessibility** | HTML5, CSS3, JavaScript, Jinja2 Templates, Web Audio & Web Speech API (`frontend/templates/`) | High-contrast, large-button UI designed for cognitive accessibility, plus gentle audio chimes and spoken prompts. |
| **Quality Assurance** | Automated Unit Testing with `pytest` (`tests/test_reminder_engine.py`) | 10 automated test scenarios (`T1–T10`) proving on-time prompting, snooze caps, window timeouts, and caregiver alert rules. |
| **Cloud Deployment** | Vercel Serverless Config (`deployment/`) | Packaged with `vercel.json` and a WSGI entrypoint (`deployment/api/index.py`) for quick web demos. |

---

## Project Folder Structure

```text
├── frontend/
│   └── templates/           # Screen A (home), Screen B (prompt), Screen C (caregiver), unified_app, all_screens
├── backend/
│   ├── __init__.py
│   ├── app.py               # Flask web routes, caregiver CRUD actions, and JSON APIs
│   ├── reminder_engine.py   # 5 deterministic reminder, snooze, timeout, and escalation rules
│   └── scheduler_service.py # Background APScheduler job runner
├── database/
│   ├── __init__.py
│   ├── schema.sql           # 6-table SQLite relational schema
│   ├── database.py          # DB connections, seeding, audit logging, and completion-rate queries
│   ├── init_db.py           # Standalone DB initializer
│   └── assistant.db         # Local SQLite database file
├── deployment/
│   ├── api/index.py         # Vercel WSGI entrypoint
│   ├── vercel.json          # Vercel routing config
│   ├── requirements.txt     # Python dependencies (Flask, APScheduler, python-dateutil)
│   └── .vercelignore        # Deployment exclusions
├── tests/
│   └── test_reminder_engine.py # 10 unit tests (T1–T10)
└── docs/
    ├── build_full_ipr_doc.py
    ├── capture_and_update_screenshots.py
    └── assets/              # Prototype figures and screen captures
```

---

## Quick Start (Run Locally)

1. **Create and activate a virtual environment:**
   ```zsh
   python3 -m venv .venv
   source .venv/bin/activate
   ```
2. **Install dependencies:**
   ```zsh
   pip install -r deployment/requirements.txt
   ```
3. **Start the application:**
   ```zsh
   python backend/app.py
   ```
4. **Open in your browser:**
   - **Unified Demo Workspace:** `http://127.0.0.1:5000/`
   - **Patient Home (Screen A):** `http://127.0.0.1:5000/home`
   - **Reminder Prompt (Screen B):** `http://127.0.0.1:5000/prompt`
   - **Caregiver Portal (Screen C):** `http://127.0.0.1:5000/caregiver`
   - **3-Screen Showcase:** `http://127.0.0.1:5000/all-screens`

## Running Unit Tests

With `pytest` installed:
```zsh
pytest tests/test_reminder_engine.py -v
```

## Deployment Note

Vercel configuration files (`vercel.json`, `requirements.txt`, `.vercelignore`, and `api/index.py`) are grouped under `deployment/`. If deploying directly to Vercel from the repository root without custom root directory settings, Vercel's default auto-discovery expects `vercel.json`, `requirements.txt`, and `api/` at the repository root.
