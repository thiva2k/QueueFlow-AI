# QueueFlow AI

**Predictive queue management for service offices.**

QueueFlow AI helps service centres manage walk-in queues with live token tracking, counter operations, and explainable service-time estimates. Citizens can book a token and follow their place in the queue; staff can manage counters and respond to delays; public displays keep waiting areas informed.

> **Project status:** Demonstration MVP. This repository contains a FastAPI backend, React frontend, automated tests, and a split Render + Vercel deployment configuration. It is not presented as a fully production-hardened, multi-tenant service.

<p align="center">
  <a href="https://project-0ppn4.vercel.app">Live demo</a>
  ·
  <a href="https://queueflow-ai-backend.onrender.com/docs">API documentation</a>
  ·
  <a href="https://github.com/thiva2k/QueueFlow-AI">Source code</a>
</p>

---

## Contents

- [Overview](#overview)
- [Key capabilities](#key-capabilities)
- [How prediction works](#how-prediction-works)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Project structure](#project-structure)
- [Run locally](#run-locally)
- [Configuration](#configuration)
- [Tests](#tests)
- [Deployment](#deployment)
- [Demo walkthrough](#demo-walkthrough)
- [Security and data considerations](#security-and-data-considerations)
- [Current limitations](#current-limitations)

## Overview

Traditional queue systems often tell a visitor only which token is being served. QueueFlow AI takes a more useful approach: it estimates when a visitor is likely to be served and updates that estimate as queue conditions change.

The system brings three operational views together:

| View | Purpose |
| --- | --- |
| **Citizen portal** | Book a token, receive a QR-enabled ticket, and check estimated service and arrival times. |
| **Staff control centre** | Call and serve tokens, manage counters, monitor delays, and review queue performance. |
| **Public display** | Show now-serving tokens, called counters, upcoming tokens, and average waiting time. |

The project is designed around a practical service-office workflow and uses synthetic demo data for demonstrations.

## Key capabilities

### Citizen experience

- Book a service token through a browser-based portal.
- Receive a token number, QR code, shareable status link, estimated service time, and recommended arrival time.
- Look up a token from the tracking page.
- Follow changes to queue position and timing through automatic polling.
- Cancel an eligible waiting or called token.
- Opt in to browser notifications when the token is approaching its turn.
- Print a ticket receipt without printing the rest of the page.

### Staff operations

- View queue activity and counter status from an operations dashboard.
- Call the next waiting token, start service, complete service, or mark a token as missed.
- Pause and resume counters.
- Simulate service delays during demonstrations.
- Review the prediction factors behind an estimated service time.
- Monitor an on-time SLA summary and identify counters running behind schedule.

### Analytics and public display

- Review queue totals and service activity over a selectable period.
- Explore hourly, daily, and service-level breakdowns.
- Display now-serving and called tokens, next-up tokens, and average wait on a lobby screen.
- Use the public display in kiosk mode.

## How prediction works

QueueFlow AI recalculates estimates when queue state changes. The calculation considers:

1. **Queue position** — tokens ahead in waiting, called, and serving states.
2. **Counter availability** — the number of active counters processing the queue.
3. **Service duration** — recent completed service times, or a model-based estimate when there is not yet enough history.
4. **Live overruns** — active counters that have exceeded their expected service duration.

When completed service history is available, the system uses a recency-weighted estimate based on recent visits. For a cold start, it uses the service-time model, which is trained on synthetic records representing time-of-day and queue-load patterns. The configured service duration remains the fallback if the model is unavailable.

The prediction panel exposes the inputs behind the recommendation rather than presenting an unexplained number. Where sufficient recent history exists, it also estimates a confidence range from observed service-time variation.

The recommended arrival time is normally **15 minutes before** the estimated service time, but it is never pushed into the past. When no counters are active, the system pauses the estimate instead of inventing an arrival time.

These estimates are operational guidance, not guaranteed appointment times. Real-world accuracy will depend on representative service history and local operating conditions.

## Architecture

~~~mermaid
flowchart TB
    subgraph Users
        C[Citizen]
        S[Staff]
        D[Public display]
    end

    subgraph Frontend
        CP[Booking and token tracking]
        AD[Staff dashboard and analytics]
        PD[Public display]
    end

    API[FastAPI REST API]
    ROUTES[API routers and validation]
    PRED[Queue and prediction services]
    DB[(SQLAlchemy database)]

    C --> CP
    S --> AD
    D --> PD
    CP --> API
    AD --> API
    PD --> API
    API --> ROUTES
    ROUTES --> PRED
    ROUTES --> DB
    PRED --> DB
~~~

The application is split into two deployable services:

- **Frontend:** React single-page application built with Vite and served as a static site.
- **Backend:** FastAPI application exposing REST endpoints and persisting application state through SQLAlchemy.

SQLite is the local default. The backend also supports PostgreSQL through the QUEUEFLOW_DATABASE_URL setting.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 18, Vite 6, Tailwind CSS 4 |
| UI and interaction | Framer Motion, Lucide React |
| Backend | Python 3.12, FastAPI, Uvicorn |
| Data validation | Pydantic |
| ORM and persistence | SQLAlchemy, SQLite, PostgreSQL |
| Prediction | scikit-learn and recent service-duration history |
| Testing | pytest, HTTPX, Playwright-based browser smoke tests |
| Deployment | Vercel (frontend), Render (backend) |

## Project structure

~~~text
QueueFlow-AI/
├── backend/
│   ├── app/
│   │   ├── routers/          # Service, counter, token, and admin endpoints
│   │   ├── services/         # Queue prediction and supporting services
│   │   ├── auth.py            # Staff endpoint protection
│   │   ├── database.py        # SQLAlchemy engine and sessions
│   │   ├── models.py          # Database models
│   │   ├── schemas.py         # Pydantic request/response schemas
│   │   └── main.py            # FastAPI application
│   ├── tests/                 # API and database tests
│   ├── .env.example           # Backend configuration template
│   ├── requirements.txt
│   └── test_flow.py           # Backend flow smoke test
├── frontend/
│   ├── src/
│   │   ├── components/        # Shared UI components
│   │   └── pages/             # Citizen, staff, analytics, and display views
│   ├── .env.example           # Frontend configuration template
│   ├── package.json
│   └── vercel.json            # SPA route fallback
└── render.yaml                # Render Blueprint for the backend
~~~

## Run locally

### Prerequisites

- Python **3.12.11** (pinned in backend/.python-version)
- Node.js and npm
- Git

### 1. Clone the repository

~~~bash
git clone https://github.com/thiva2k/QueueFlow-AI.git
cd QueueFlow-AI
~~~

### 2. Set up the backend

~~~bash
cd backend
python -m venv .venv
~~~

Activate the virtual environment.

**Linux / macOS**

~~~bash
source .venv/bin/activate
~~~

**Windows PowerShell**

~~~powershell
.venv\Scripts\Activate.ps1
~~~

Install dependencies:

~~~bash
python -m pip install -r requirements.txt
~~~

Create the local environment file.

**Linux / macOS**

~~~bash
cp .env.example .env
~~~

**Windows PowerShell**

~~~powershell
Copy-Item .env.example .env
~~~

Seed the demo data and start the API:

~~~bash
python -m app.seed
uvicorn app.main:app --reload
~~~

The API is available at:

- API base: http://127.0.0.1:8000
- Interactive API docs: http://127.0.0.1:8000/docs
- Health check: http://127.0.0.1:8000/health

### 3. Set up the frontend

Open a second terminal from the repository root:

~~~bash
cd frontend
npm install
~~~

Create the local frontend environment file.

**Linux / macOS**

~~~bash
cp .env.example .env
~~~

**Windows PowerShell**

~~~powershell
Copy-Item .env.example .env
~~~

The example file points the frontend to the local API:

~~~env
VITE_API_BASE_URL=http://127.0.0.1:8000
~~~

Start the development server:

~~~bash
npm run dev
~~~

Vite serves the application at http://127.0.0.1:5173.

### 4. Open the application

| Page | Local URL |
| --- | --- |
| Landing page | http://127.0.0.1:5173/ |
| Citizen booking | http://127.0.0.1:5173/book |
| Token lookup | http://127.0.0.1:5173/track |
| Example token status | http://127.0.0.1:5173/token/A-021 |
| Staff dashboard | http://127.0.0.1:5173/admin |
| Analytics | http://127.0.0.1:5173/analytics |
| Public display | http://127.0.0.1:5173/display |
| Kiosk display | http://127.0.0.1:5173/display?kiosk=true |

The example token URL is illustrative; token numbers depend on the current database state.

## Configuration

Configuration templates are provided in backend/.env.example and frontend/.env.example.

### Backend

| Variable | Purpose | Default |
| --- | --- | --- |
| CORS_ORIGINS | Comma-separated browser origins allowed to call the API. | http://localhost:5173,http://127.0.0.1:5173 |
| QUEUEFLOW_DATABASE_URL | SQLAlchemy database connection URL. | sqlite:///./queueflow.db |
| STAFF_API_KEY | Optional shared key required by protected staff endpoints. | Unset (demo mode) |
| SEED_ON_START | Seed demo data when the database is empty at startup. | true |

For PostgreSQL, use a SQLAlchemy URL such as:

~~~env
QUEUEFLOW_DATABASE_URL=postgresql+psycopg://USER:PASSWORD@HOST:5432/DATABASE
~~~

For a deployment that uses real data, set SEED_ON_START=false and use a managed database with appropriate backups and access controls.

### Frontend

| Variable | Purpose | Default |
| --- | --- | --- |
| VITE_API_BASE_URL | Backend API base URL used by the browser app. | http://127.0.0.1:8000 |
| VITE_STAFF_API_KEY | Optional header value sent with API requests when configured. | Unset |

**Important:** Vite embeds VITE_* variables into the browser bundle. Anything configured with a VITE_ prefix must be treated as public and must never contain a sensitive secret. Do not rely on a key shipped to a browser as the security boundary for a real staff application. Use server-side authentication or an authenticated backend/proxy design for production staff access.

## Tests

### Backend unit and API tests

From the backend directory with the virtual environment activated:

~~~bash
python -m pytest
~~~

### Backend flow smoke test

Start the backend, then run this from a second terminal:

~~~bash
cd backend
python test_flow.py
~~~

The flow test exercises the health check, seeded services and counters, token creation, staff queue actions, counter pause/resume, delay simulation, and prediction recalculation.

### Frontend build and browser smoke tests

From frontend:

~~~bash
npm run build
npm run smoke
npm run smoke:e2e
~~~

The browser smoke tests require the backend dependencies, frontend dependencies, and a compatible Chrome/Playwright browser installation. The end-to-end smoke flow covers citizen booking, the ticket receipt and QR link, token status updates after a simulated delay, and the public display.

## Deployment

The repository is configured for a split deployment: **FastAPI on Render** and **React/Vite on Vercel**.

### Backend — Render

The root render.yaml contains a Render Blueprint configuration.

| Setting | Value |
| --- | --- |
| Root directory | backend |
| Runtime | Python |
| Build command | pip install -r requirements.txt |
| Start command | uvicorn app.main:app --host 0.0.0.0 --port $PORT |
| Health check | /health |

Configure CORS_ORIGINS to include the exact deployed frontend origin, without a trailing slash. Configure QUEUEFLOW_DATABASE_URL with a managed PostgreSQL connection string for persistent data.

### Frontend — Vercel

Create a Vercel project from this repository and use:

| Setting | Value |
| --- | --- |
| Root directory | frontend |
| Install command | npm install |
| Build command | npm run build |
| Output directory | dist |

Set VITE_API_BASE_URL to the deployed backend URL when building for production. The repository currently includes a production example in frontend/.env.production.

The frontend/vercel.json rewrite sends application routes back to index.html, allowing direct navigation and page refreshes on routes such as /admin, /book, and /token/{tokenNumber}.

### Deployment sequence

1. Deploy the backend and confirm its /health endpoint returns {"status":"ok"}.
2. Deploy the frontend with VITE_API_BASE_URL pointing to the backend.
3. Add the deployed frontend origin to the backend's CORS_ORIGINS.
4. Restart or redeploy the backend after changing CORS configuration.
5. Run the citizen booking, staff dashboard, and public display flows against the deployed services.

### Hosting note

The current Render Blueprint uses the free plan and does not provision persistent storage for SQLite. A SQLite database on an ephemeral filesystem can be lost when the service restarts or is redeployed. For persistent deployments, use managed PostgreSQL and configure QUEUEFLOW_DATABASE_URL.

## Demo walkthrough

A useful end-to-end demonstration:

1. Open /admin, /book, and /display?kiosk=true in separate browser tabs.
2. In the staff dashboard, select **Reset Demo Data** to start with a known queue.
3. In the citizen portal, create a token and review the receipt, QR code, and status link.
4. Open the token status page and note its estimated service and recommended arrival times.
5. In the staff dashboard, call the next token and start serving it.
6. Use the delay simulation on a serving token.
7. Return to the citizen status page and observe the prediction update.
8. Open the public display to review now-serving counters and upcoming tokens.

The demo is most effective when it shows the complete feedback loop: a staff-side event changes the queue, the prediction engine recalculates, and the citizen-facing estimate reflects the new conditions.

## Security and data considerations

- Staff and counter mutation endpoints can be protected with STAFF_API_KEY. When the variable is unset, the backend runs in open demo mode and logs a warning.
- Citizen-facing booking and read endpoints are not gated by the staff key.
- The token creation request accepts a national ID or phone field, but that field is intentionally omitted from API read responses. It is still stored by the application; do not submit real personal information to a public demo.
- The demo seed data is synthetic.
- A shared key placed in a VITE_* frontend variable is visible to users of the built application. It is not a substitute for proper staff authentication.

## Current limitations

QueueFlow AI is an MVP and has the following boundaries:

- No individual staff accounts, role-based access control, or multi-tenant organisation model.
- No native SMS, WhatsApp, or payment integration.
- Citizen notifications are opt-in browser notifications.
- Live updates use polling rather than WebSockets.
- The cold-start service-time model is trained on synthetic records; production accuracy requires representative operational data and evaluation.
- SQLite on ephemeral hosting is suitable only for disposable demos, not persistent production records.
- The application has not been represented as independently security-audited or certified for regulated environments.

---

<p align="center">
  Built as a practical exploration of predictive systems, full-stack product engineering, and operational workflow design.
</p>
