# HireBlind — Frontend

> **Bias-free AI resume screening.** React + Vite SPA with role-based routing, a multi-step admin screening workflow, and a recruiter view showing only anonymised, AI-ranked candidates.

🌐 **Live Demo:** [https://frontend-hireblind.vercel.app/](https://frontend-hireblind.vercel.app/)

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Pages & Components](#pages--components)
- [Auth Flow](#auth-flow)
- [Role-Based Routing](#role-based-routing)
- [Connecting to the Backend](#connecting-to-the-backend)
- [Deployment](#deployment)

---

## Overview

The HireBlind frontend is a lightweight React SPA that exposes two distinct role-based experiences:

- **Admin** — Sets up a hiring session (job title + description), uploads candidate resumes in bulk, triggers the PII anonymisation + AI scoring pipeline, and receives a session ID to hand off to the recruiter.
- **Recruiter** — Enters a session ID and sees only anonymised, ranked candidates with AI-generated reasoning, strengths, and gaps — no names, no contact details, no demographic signals.

Both roles share a compliance panel (EU AI Act Article 13 transparency report) and an audit log tab.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 18 |
| Build tool | Vite 5 |
| Styling | Vanilla CSS (`styles/globals.css`) |
| HTTP | Native `fetch` API |
| Auth | JWT stored in `localStorage` |
| Linting | ESLint + `eslint-plugin-react` |
| Deploy | Vercel (static build) |

---

## Project Structure

```
frontend/
├── index.html                  # App shell — single mount point
├── vite.config.js              # Vite config: React plugin, dev proxy, esbuild minify
├── package.json
└── src/
    ├── index.jsx               # ReactDOM.createRoot mount
    ├── App.jsx                 # Root component: session restore, role routing, auth handlers
    ├── styles/
    │   └── globals.css         # Global design system, layout utilities, component styles
    ├── pages/
    │   ├── LoginPage.jsx       # Login + register form, role selection, JWT storage
    │   ├── AdminDashboard.jsx  # 3-step screening workflow (job → upload → run)
    │   └── RecruiterDashboard.jsx  # Session loader, tabbed view (candidates / compliance / audit)
    └── components/
        ├── ResumeUpload.jsx    # Drag-or-click file upload, multipart POST, per-file status
        ├── CandidateRanking.jsx    # Ranked candidate cards with score, reasoning, override UI
        ├── CompliancePanel.jsx     # EU AI Act Article 13 report viewer
        └── AuditLog.jsx            # Timestamped event log table for a session
```

---

## Getting Started

### Prerequisites

- Node.js ≥ 16
- HireBlind backend running (see `backend/README.md`)

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
```

Set `VITE_API_URL` to point at your backend (see [Environment Variables](#environment-variables)).

### 3. Start the dev server

```bash
npm run dev
```

Opens at `http://localhost:5173` by default.

### 4. Log in with a demo account

| Email | Password | Role |
|---|---|---|
| `admin@hireblind.com` | `admin123` | Admin |
| `recruiter@hireblind.com` | `recruiter123` | Recruiter |

> Demo accounts are created by running `node config/seed.js` in the backend.

---

## Environment Variables

Create a `.env` file in the `frontend/` directory:

```env
VITE_API_URL=http://localhost:5000
```

For production, set this to your deployed backend URL (e.g. `https://hireblind-backend.onrender.com`).

> Vite only exposes variables prefixed with `VITE_` to the browser bundle.

---

## Pages & Components

### `LoginPage.jsx`

Single page handling both **login** and **register** (toggle between modes).

- Sends credentials to `POST /api/auth/login` or `POST /api/auth/register`
- On success, calls `onAuthSuccess(userData)` in `App.jsx` which stores the JWT and sets the user state
- Register form includes a role selector (`admin` / `recruiter`)

---

### `AdminDashboard.jsx`

Three-step sequential workflow:

#### Step 1 — Set Job Description
- Inputs: job title, job description (textarea), optional recruiter email
- Calls `POST /api/auth/set-job-description`
- Receives and displays a **Session ID** — this is the key passed to the recruiter

#### Step 2 — Upload Resumes
- Uses the `<ResumeUpload />` component
- Minimum 5 files required (enforced by backend)
- Shows per-file upload status (✓ / ✗)

#### Step 3 — Run Screening
- Disabled until both Step 1 and Step 2 are complete
- Sequential pipeline on click:
  1. `POST /api/screening/anonymise` — strips PII from all resumes
  2. `POST /api/screening/score` — AI scores anonymised resumes
- Live status messages: `Anonymising...` → `Scoring...` → `Complete!`

---

### `RecruiterDashboard.jsx`

Session-based viewer with three tabs:

| Tab | Component | Content |
|---|---|---|
| 🏆 Top Candidates | `CandidateRanking` | AI-ranked candidate cards |
| 📜 Compliance Report | `CompliancePanel` | Article 13 transparency report |
| 📋 Audit Log | `AuditLog` | All session events with timestamps |

The recruiter enters a Session ID (provided by the admin, or emailed automatically if recruiter email was set). Pressing Enter or clicking Load fetches `GET /api/screening/:sessionId`.

---

### `ResumeUpload.jsx`

Multipart file upload component.

- Accepts PDF and DOCX files via click or drag-and-drop
- `POST /api/resumes/upload` with `files[]` + `sessionId`
- Renders status for each file after upload
- Calls `onUploadComplete(resumes)` callback on success

---

### `CandidateRanking.jsx`

Renders one card per ranked candidate:

- Anonymous label (`Candidate A`, `Candidate B`, etc.)
- Score badge (1–10) with colour coding
- AI reasoning paragraph
- Strengths list + gaps list
- Explainability tags
- Override button — prompts for a reason, posts to `POST /api/screening/override`

No candidate names or contact details are ever shown.

---

### `CompliancePanel.jsx`

Fetches `GET /api/audit/compliance-report` and renders a structured report:

- **Transparency** — total/processed/scored candidate counts
- **Data Processing** — PII fields removed, average per resume, types removed
- **Human Oversight** — number of manual overrides, recruiter decision authority
- **Risk Mitigation** — bias detection, audit trail, explainability, data minimisation
- **Compliance Summary** — Article 13 status (`COMPLIANT`) + recommendations

---

### `AuditLog.jsx`

Fetches `GET /api/audit/log?sessionId=...` and displays a timestamped table of events:

| Action | Example |
|---|---|
| `resumes_uploaded` | 10 files parsed |
| `pii_anonymisation` | 73 PII fields removed |
| `candidates_scored` | Top candidate scored 8/10 |
| `ranking_override` | Candidate moved, reason logged |

---

## Auth Flow

```
User submits credentials
        │
        ▼
POST /api/auth/login
        │
        ▼
  { token, uid, email, role }
        │
        ▼
localStorage.setItem('hireblind_token', token)
        │
        ▼
App.jsx sets user + userRole state
        │
        ▼
Role-based render: <AdminDashboard> or <RecruiterDashboard>
```

On every page load, `App.jsx` runs `GET /api/auth/verify` with the stored token to restore the session. If the token is expired or invalid, it is cleared and the user is returned to the login screen.

All API calls pass the token as:
```
Authorization: Bearer <token>
```

---

## Role-Based Routing

Routing is handled entirely in `App.jsx` via React state — no router library required:

```jsx
if (!user)              return <LoginPage />;
if (role === 'admin')   return <AdminDashboard />;
if (role === 'recruiter') return <RecruiterDashboard />;
return <AccessDenied />;
```

Role is stored in the JWT payload and verified server-side on every protected request. The frontend role state is only used for rendering; all actual access control is enforced by the backend.

---

## Connecting to the Backend

The Vite dev server proxies all `/api` requests to the backend:

```js
// vite.config.js
proxy: {
  '/api': {
    target: process.env.VITE_API_URL || 'http://localhost:5000',
    changeOrigin: true,
  }
}
```

In production, `VITE_API_URL` is baked into the bundle at build time, so the frontend makes direct cross-origin requests to the Render-hosted backend.

---

## Deployment

### Vercel (recommended)

1. Push the `frontend/` directory to GitHub
2. Import the repo in [Vercel](https://vercel.com)
3. Set **Root Directory** to `frontend`
4. Add environment variable: `VITE_API_URL=https://your-backend.onrender.com`
5. Build command: `npm run build` | Output directory: `dist`

### Manual build

```bash
npm run build
# Output is in frontend/dist/ — serve as a static site
```
