# RoutineTrack

A student wellness tracker that helps university students spot burnout early. Students log a quick daily check-in (sleep, study hours, hydration and stress) and get a **Burnout Risk Index (BRI)** with recovery suggestions. Wellness administrators get a secure console showing which students are under high strain.

Built as my final-year Software Engineering capstone project at USIU-Africa.
<!-- TODO: add the course code/name if you want, e.g. "for APT 4xxx – Capstone Project" -->

<!-- TODO: add a live demo link if you deploy it (e.g. Vercel or Netlify):
**Live demo:** https://your-app.vercel.app
-->

<!-- TODO: add 2–3 screenshots in a docs/ folder, for example:
![Student dashboard](docs/student-dashboard.png)
![Admin console](docs/admin-console.png)
-->

---

## Features

**Students**
- Register and sign in with email and password (Supabase Auth), and stay signed in after a page refresh
- Log a daily check-in: sleep hours, study hours, water intake and stress level, and edit or delete past entries
- See a 7-day Burnout Risk Index with a status (Low Risk, Moderate Risk or High Strain)
- Get recovery suggestions based on recent averages, such as sleep below 7 hours or high stress
- Keep a personal task list
- Try the interactive BRI simulator on the landing page before signing up

**Administrators**
- View every student's 7-day average BRI and risk level
- See campus-wide totals: mean BRI and how many students are in High Strain
- Search students by name, student ID or email, and filter by degree programme
- Flag an account (flagged students can't sign in) or permanently delete a student and all of their records

## How the Burnout Risk Index works

The BRI is a simple heuristic score from 10 to 100, calculated from the student's check-ins over the last 7 days:

```
BRI = clamp(10, 100, average stress × 14 + (8 − average sleep hours) × 7)
```

| BRI | Status |
|---|---|
| above 70 | High Strain |
| 46 – 70 | Moderate Risk |
| 45 or below | Low Risk |

Higher stress and less sleep raise the score. The same calculation (`client/src/utils/bri.js`) drives both the student dashboard and the admin console, so both always show the same number. The BRI is a self-reflection aid, not a clinical measure.

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS 4, lucide-react icons |
| Backend | Supabase: PostgreSQL, Supabase Auth, Row Level Security, SQL functions |
| Language | JavaScript, SQL (PL/pgSQL) |

There is no separate server. The React app talks to Supabase directly, and **the database enforces who can see and change what**.

## Security

The database is the security boundary. Every rule is enforced in PostgreSQL, so it holds even if someone bypasses the frontend.

- **Supabase Auth** handles passwords (hashing, sessions). The app never sees or stores password hashes.
- **Row Level Security** is enabled on `users`, `student_profiles` and `daily_routine_logs`:
  - signed-out visitors can't read anything
  - a student can read and change **only their own** rows
  - only admins can read all students, and they can update only `account_status`
- **Roles live in the database.** New sign-ups are always created as `STUDENT` by a database trigger, so nobody can make themselves an admin through sign-up data.
- **Email confirmation is required** before an auth account is linked to an existing student record, so nobody can take over a student's history by registering with their email.
- **Admin actions are checked server-side.** `admin_delete_student()` verifies the caller is an admin inside the database before deleting anything.
- Supabase settings live in `client/.env`, which is git-ignored.

### What I changed and why
The first version checked passwords in the browser and decided who was an admin from the email text. That meant the `users` table, including password hashes, had to be readable with the public API key. I rebuilt authentication on Supabase Auth and moved all access rules into Row Level Security policies and database functions. The full migration is in [`database/supabase_auth_setup.sql`](database/supabase_auth_setup.sql).

## Getting Started

### Prerequisites
- Node.js 18+
- A free [Supabase](https://supabase.com) project

### 1. Database (one time)
<!-- TODO: export your table definitions from Supabase and commit them as database/schema.sql,
     then add this step:
1. In the Supabase dashboard, open **SQL Editor → New query**, paste `database/schema.sql` and click **Run**.
-->

In the Supabase dashboard, open **SQL Editor → New query**, paste the contents of [`database/supabase_auth_setup.sql`](database/supabase_auth_setup.sql) and click **Run**. The script is safe to run more than once. It:
- links the `users` table to Supabase Auth accounts
- turns on Row Level Security and creates the access policies
- adds the `admin_delete_student` function used by the admin console

Under **Authentication → Sign In / Providers → Email**, choose whether new users must confirm their email address. The app supports both settings.

### 2. Client
```bash
cd client
cp .env.example .env   # fill in the values from Project Settings → API
npm install
npm run dev
```

### Accounts
- **Students** register in the app.
- **Admins** are users whose `users.role` is `ADMIN`. To make someone an admin, change their `role` in the Supabase table editor. They need to register in the app once to get a login.

## Project Structure

```
client/src/
  App.jsx                   page switching and session restore
  supabaseClient.js         Supabase client (reads client/.env)
  services/authService.js   sign in, sign up and profile loading
  utils/bri.js              Burnout Risk Index calculation
  constants/programs.js     degree programme list
  pages/                    Landing, Login, Register, Dashboard, AdminDashboard
  components/dashboard/     TaskList
database/
  supabase_auth_setup.sql   auth, Row Level Security and admin functions
```

## Roadmap
- [ ] Commit the full table schema (`database/schema.sql`)
- [ ] Add automated tests for the BRI calculation and auth flows
- [ ] Add charts showing BRI trends over time
- [ ] Add URL routing (React Router) so pages have their own links
- [ ] Deploy a public demo

## Author

**Stella Ndegwa**, Software Engineering student at USIU-Africa
[GitHub](https://github.com/stellandegwa853) · [LinkedIn](https://www.linkedin.com/in/YOUR-HANDLE) <!-- TODO: add your LinkedIn URL -->
