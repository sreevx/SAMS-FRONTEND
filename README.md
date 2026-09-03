# SAMS Frontend (Dashboard)

Web dashboards for **SAMS (Smart Attendance Management System)** — the role-based control panel that professors, HODs and admins use to run attendance sessions and watch results live.

Built with React + Vite. It talks to the [`SAMS-BACKEND`](https://github.com/sreevx/SAMS-BACKEND) API (Express + MongoDB).

## What's inside

- **Login** — JWT-based; the token is attached to every request and the app auto-logs-out on a 401.
- **Role-aware dashboards** — the layout and actions change by role:
  - **Professor** — start and manage live sessions for their classes, see today's attendance.
  - **HOD** — oversight across classes and professors, analytics views.
  - **Admin** — manage users, classes, classroom devices and everything else.
- **Dashboard actions** — session controls and quick actions in `DashboardActions`.
- **Charts** — attendance statistics rendered with Recharts.
- **Protected routing** — unauthenticated users are redirected to the login page.

## Tech stack

| Layer     | Technology                         |
| --------- | ---------------------------------- |
| Framework | React 19 + Vite 7                  |
| Routing   | React Router 7                     |
| HTTP      | Axios (JWT interceptor)            |
| Charts    | Recharts                           |
| Styling   | CSS (App.css / index.css)          |

## Project structure

```
SAMS-FRONTEND/
├── src/
│   ├── pages/            # Login, ProfessorDashboard, HodDashboard, AdminDashboard
│   ├── components/       # Sidebar, ProtectedRoute, DashboardActions, UI helpers
│   ├── context/          # AuthContext
│   └── api/axios.js      # API client + JWT / 401 handling
├── index.html
└── vite.config.js
```

## Getting started

```bash
git clone https://github.com/sreevx/SAMS-FRONTEND.git
cd SAMS-FRONTEND
npm install
```

Point the app at the backend (defaults to `http://localhost:5000/api`):

```env
VITE_API_URL=http://localhost:5000/api
```

Run it:

```bash
npm run dev
```

Open `http://localhost:5173` and log in with a user created through the backend (see the backend's `scripts/createAdmin.js` for the first admin).

## Notes

- The dashboard is the professor/HOD/admin side of SAMS. Students mark attendance from a mobile client, so they don't use this app.
- This is a student/hackathon project — the focus is a working end-to-end flow, not production hardening.
