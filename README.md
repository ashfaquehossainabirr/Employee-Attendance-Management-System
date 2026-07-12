# TimeKeep — Employee Attendance Management System

A full-stack attendance tracker with clock in/out, daily/weekly/monthly
reports, late & overtime tracking, and admin vs employee roles.

**Stack:** React (Vite) · Node.js + Express · MongoDB · JWT authentication

---

## Project structure

```
attendance-system/
├── backend/     Express API (MongoDB + JWT)
└── frontend/    React app (Vite), fully responsive
```

## 1. Prerequisites

- Node.js 18+
- A MongoDB database — either a local instance (`mongod`) or a free
  [MongoDB Atlas](https://www.mongodb.com/atlas) cluster.

### Option A: Docker Compose (fastest)

```bash
docker compose up --build
```

This starts MongoDB, the API (port 5000), and the frontend (port 5173) together.
Edit the `JWT_SECRET` in `docker-compose.yml` before using this beyond local testing.

### Option B: Run manually

## 2. Backend setup

```bash
cd backend
cp .env.example .env      # then edit .env with your MongoDB URI & JWT secret
npm install
npm run seed               # optional: creates admin@company.com / Admin@123
npm run dev                 # starts the API on http://localhost:5000
```

Key `.env` values:

| Variable | Purpose |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Long random string used to sign tokens |
| `WORK_START_TIME` / `WORK_END_TIME` | Office hours (24h `HH:MM`) used for late/overtime math |
| `LATE_GRACE_MINUTES` | Minutes of grace before a clock-in counts as late |
| `STANDARD_WORK_HOURS` | Hours before extra time counts as overtime |
| `CLIENT_URL` | Frontend origin, for CORS |

## 3. Frontend setup

```bash
cd frontend
cp .env.example .env       # points to your API, defaults to http://localhost:5000/api
npm install
npm run dev                 # starts the app on http://localhost:5173
```

## 4. Using the app

- The **first account you register** automatically becomes an **admin**
  (or run `npm run seed` in `backend/` for a ready-made admin login).
- Admins can add/deactivate/remove employees from **Employees**, view the
  live **Overview** of who's clocked in, and pull **Team Reports** (daily,
  weekly, monthly) per employee or across the whole team.
- Employees land on the **Clock In/Out** screen, punch in/out, and check
  **My Reports** for their own history, lateness, and overtime.
- Everyone can submit and track **Leave Requests** (employees) or review and
  approve/reject them (admins), and read **Notices & Announcements** posted
  by admins — with pinning and priority levels (normal/important/urgent).
- **Payroll**: admins set a monthly base salary and hourly overtime rate per
  employee (in Employees → Edit), then generate payslips for any month —
  computed automatically from that month's attendance and approved leave.
  Employees see their own payslips and can print/save them as PDF from the
  browser's print dialog.

## How payroll is calculated

For a given month, per employee:

- **Working days** = days in that month that aren't one of the employee's
  configured weekend days (default Sat/Sun — set per employee in
  Employees → Edit, e.g. a Fri/Sat weekend for a different schedule).
- **Per-day rate** = configured monthly salary ÷ working days in the full month.
- **Proration for new hires**: if an employee's joining date falls inside the
  payroll period, only working days from their joining date onward count —
  their earned salary is scaled down accordingly, and the payslip is marked
  "prorated". Generating payroll for a month entirely before someone's
  joining date is skipped automatically with a clear reason.
- **Absent days** = employed working days − (days clocked in) − (approved
  *paid* leave days). Unpaid leave counts as absent for pay purposes.
- **Absent deduction** = absent days × per-day rate.
- **Late deduction** = late arrivals × per-day rate × `LATE_DEDUCTION_FRACTION`
  (default 10%, configurable in `backend/.env`).
- **Overtime pay** = overtime hours × the employee's overtime rate.
- **Net pay** = earned (prorated) salary + overtime pay + bonus − absent
  deduction − late deduction − other deductions.

Bonus and "other deductions" are manual adjustments an admin can add to a
payslip before marking it paid — useful for one-off reimbursements, tax
withholding, etc. Once a payslip is marked **paid**, it's locked and can no
longer be edited or deleted (generate a new one if a correction is needed).

Only one payslip can exist per employee per month — trying to generate a
duplicate is skipped, not overwritten.

> **Upgrading an existing install?** Employees created before this feature
> won't have a real joining date on file — it defaults to "today" until an
> admin sets the correct one in Employees → Edit. Set it once per employee
> to get accurate proration on their next payslip.

## How late & overtime attendance figures are calculated

- A clock-in after `WORK_START_TIME + LATE_GRACE_MINUTES` is marked **late**,
  with the exact number of minutes late stored on the record.
- Worked time is `clockOut - clockIn`. Anything beyond `STANDARD_WORK_HOURS`
  is logged as **overtime**.
- All of this is configurable per-workspace in `backend/.env` without
  touching code.

## API overview

| Method | Route | Description |
|---|---|---|
| POST | `/api/auth/register` | Create an account (first user = admin) |
| POST | `/api/auth/login` | Log in, returns a JWT |
| GET | `/api/auth/me` | Current user profile |
| GET | `/api/attendance/today` | Today's attendance record |
| POST | `/api/attendance/clock-in` | Clock in |
| POST | `/api/attendance/clock-out` | Clock out |
| GET | `/api/attendance/history` | Own history (optional `from`/`to`) |
| GET | `/api/reports/my?period=` | Own daily/weekly/monthly report |
| GET | `/api/reports/team?period=` | Admin: team-wide report |
| GET | `/api/reports/overview` | Admin: live today snapshot |
| GET | `/api/reports/my/export?period=` | Download own report as CSV |
| GET | `/api/reports/team/export?period=` | Admin: download team report as CSV |
| GET/POST/PATCH/DELETE | `/api/users` | Admin: manage employee accounts |
| POST | `/api/leaves` | Employee: submit a leave request |
| GET | `/api/leaves/my` | Employee: view own leave requests |
| DELETE | `/api/leaves/:id` | Cancel a pending leave request |
| GET | `/api/leaves?status=` | Admin: view all leave requests |
| PATCH | `/api/leaves/:id` | Admin: approve/reject a leave request |
| GET | `/api/notices` | Everyone: list notices (pinned first) |
| POST/PATCH/DELETE | `/api/notices` | Admin: create, edit, pin, or delete a notice |
| POST | `/api/payroll/generate` | Admin: generate payslip(s) for a month |
| GET | `/api/payroll/my` | Employee: view own payslips |
| GET | `/api/payroll?year=&month=&status=` | Admin: list all payslips |
| GET | `/api/payroll/:id` | View a single payslip (owner or admin) |
| PATCH | `/api/payroll/:id` | Admin: adjust bonus/deductions/notes (pending only) |
| PATCH | `/api/payroll/:id/mark-paid` | Admin: mark a payslip as paid |
| DELETE | `/api/payroll/:id` | Admin: delete a pending payslip |

## Responsiveness

The UI uses a collapsible sidebar (desktop) that becomes a hamburger-triggered
drawer plus a bottom tab bar on mobile (≤900px), fluid card grids, and a
horizontally-scrollable table on narrow screens — tested down to 360px wide.

## Production notes

This is a solid starting point. Before shipping to real users, consider:
password reset flows, rate limiting on auth routes, refresh tokens,
audit logging for admin actions, and pagination on large report queries.

---

## Deploying: Render (backend) + Vercel (frontend)

This deploys straight from each platform's dashboard. The repo includes
`frontend/vercel.json`, which tells Vercel to serve `index.html` for every
route — required because this is a single-page app using React Router;
without it, refreshing any page other than the homepage (e.g. `/reports`)
would 404.

### 1. Push this project to a GitHub (or GitLab) repo

Both Render and Vercel deploy by connecting to a Git repo — not a zip upload.

```bash
cd attendance-system
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<you>/attendance-system.git
git push -u origin main
```

### 2. Get a MongoDB database

Use [MongoDB Atlas](https://www.mongodb.com/atlas) (free tier is fine):
1. Create a free cluster.
2. Under **Network Access**, add `0.0.0.0/0` (allow from anywhere) — Render's
   free tier doesn't have a fixed IP, so this is the simplest option for now.
3. Under **Database Access**, create a user with a password.
4. Copy the connection string (looks like
   `mongodb+srv://user:pass@cluster.mongodb.net/attendance_system`).

### 3. Deploy the backend to Render (manual web service)

1. Go to [render.com](https://render.com) → **New** → **Web Service**.
2. Connect your GitHub repo.
3. Configure it:
   - **Root Directory**: `backend`
   - **Runtime**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
   - **Instance Type**: Free
4. Under **Environment Variables**, add these one by one:

   | Key | Value |
   |---|---|
   | `MONGO_URI` | your Atlas connection string from step 2 |
   | `JWT_SECRET` | any long random string |
   | `JWT_EXPIRES_IN` | `7d` |
   | `WORK_START_TIME` | `09:00` |
   | `WORK_END_TIME` | `18:00` |
   | `LATE_GRACE_MINUTES` | `10` |
   | `STANDARD_WORK_HOURS` | `8` |
   | `CLIENT_URL` | a placeholder for now, e.g. `http://localhost:5173` |

   (Render sets `PORT` automatically — the app already reads
   `process.env.PORT`, so don't set it yourself.)
5. Click **Create Web Service**. Render gives you a URL like
   `https://timekeep-backend.onrender.com`.
6. Confirm it's alive: visit `https://timekeep-backend.onrender.com/api/health`
   — you should see `{"status":"ok", ...}`.

> Render's free tier spins down after inactivity, so the first request after
> idling can take 30–60 seconds to wake up. This is normal.

### 4. Deploy the frontend to Vercel (manual import)

1. Go to [vercel.com](https://vercel.com) → **Add New Project**, import the
   same GitHub repo.
2. In the import screen, set **Root Directory** to `frontend` (important —
   this is a monorepo, and Vercel needs to know where the app lives).
3. Vercel auto-detects the **Vite** framework preset, which fills in:
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`

   It also reads `vercel.json` automatically for the rewrite rule — nothing
   to configure by hand.
4. Add an environment variable:
   - `VITE_API_URL` = `https://timekeep-backend.onrender.com/api` (your
     Render URL from step 3, with `/api` appended)
5. Click **Deploy**. Vercel gives you a URL like
   `https://attendance-system.vercel.app`.

### 5. Connect the two: update CORS

Go back to your Render service → **Environment**, and set:
```
CLIENT_URL=https://attendance-system.vercel.app
```
(your actual Vercel URL, no trailing slash, no path). Save — Render
redeploys automatically. Without this step, the backend rejects requests
from your deployed frontend with a CORS error.

### 6. Create your first admin account

Open your deployed frontend and register — the **first account created
becomes admin automatically**. From then on, the admin can add employees
from the **Employees** page instead of everyone registering themselves.

### Redeploys

Both platforms auto-redeploy on every push to `main` once connected — no
extra steps needed for future updates.

### Already deployed and seeing `/#/login` in the URL?

An earlier version of this app used `HashRouter` (URLs like `/#/login`) to
avoid needing `vercel.json`. If your live site still shows that, pull the
latest code (plain `BrowserRouter` + `vercel.json` is now included), push,
and let Vercel redeploy — the `#` will disappear. Visiting the site while
logged out redirecting to `/login` at all is expected behavior, not a bug.
