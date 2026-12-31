# Appointment Booking App

A full-stack appointment booking web application deployed on a free cloud stack. Users can submit an appointment (name, email, and preferred date), which is saved to a PostgreSQL database and displayed in real time under **Recent Bookings**.

## Live Links
- **Live App:** https://appointment-booking-app-lct2.onrender.com
- **Source Code:** https://github.com/ammu15560/appointment-booking--app

> **Note:** This app runs on Render's free tier, so if it has been inactive for ~15 minutes, the first load may take 30–50 seconds to wake up.

## Architecture & Tech Stack
- **Frontend:** HTML, CSS, and vanilla JavaScript (`public/index.html`)
- **Backend:** Node.js + Express (`server.js`)
- **Database:** Supabase (PostgreSQL)
- **Hosting:** Render (Free Web Service)

## Database Setup (Supabase)
1. Create a free project in **Supabase**.
2. Open the **SQL Editor** and create the `bookings` table:

```sql
create table bookings (
  id serial primary key,
  name text not null,
  email text not null,
  date date not null,
  created_at timestamp default now()
);
```

3. Grant the backend service role permission to read and insert bookings:

```sql
GRANT SELECT, INSERT ON TABLE public.bookings TO service_role;
GRANT USAGE, SELECT ON SEQUENCE public.bookings_id_seq TO service_role;
```

4. Copy the **Project URL** and **Secret API key** from **Project Settings → API Keys**.

## Environment Variables
Sensitive credentials are stored in a local `.env` file (excluded from Git via `.gitignore`) and configured directly in Render's **Environment Variables** dashboard. Real values are never committed to GitHub.

| Variable | Purpose | Required |
| --- | --- | --- |
| `SUPABASE_URL` | Connects the Express server to the Supabase project | Yes |
| `SUPABASE_KEY` | Supabase secret API key used by the backend to read/write bookings | Yes |
| `PORT` | Port the Express server listens on (automatically assigned by Render in production; defaults to `3000` locally) | Local only |

## Local Setup
1. Clone the repository:

```bash
git clone [https://github.com/ammu15560/appointment-booking--app.git](https://github.com/ammu15560/appointment-booking--app.git)
cd appointment-booking--app
```

2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file in the project root:

```env
PORT=3000
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_secret_key
```

4. Start the server:

```bash
npm start
```

5. Open `http://localhost:3000` in your browser.

## Cloud Deployment (Render)
1. Push the project to GitHub (ensuring `.env` and `node_modules` are ignored by `.gitignore`).
2. In **Render**, create a **New → Web Service** and connect the GitHub repository.
3. Configure the service:
   - **Runtime:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Instance Type:** Free
4. Add `SUPABASE_URL` and `SUPABASE_KEY` under **Environment Variables**.
5. Click **Deploy Web Service**.

## Rollback Plan (Undoing a Bad Update)
If a new deployment breaks the app, there are two safe ways to roll back:

### Option 1: Instant Rollback via Render Dashboard (Fastest)
1. Open the service dashboard in **Render** and go to **Deploys**.
2. Find the last known working deployment.
3. Click **Rollback to this deploy** (or redeploy that earlier commit).
4. Verify the live site loads and bookings save cleanly.

### Option 2: Code Rollback via Git (Permanent Fix)
1. Check recent commits to find the bad commit hash:

```bash
git log --oneline
```

2. Safely revert the bad commit without erasing Git history:

```bash
git revert <bad-commit-hash>
```

3. Push the revert commit to `main`:

```bash
git push origin main
```

4. Render automatically detects the push and redeploys the reverted, working version.

### Database Changes Note
Rolling back application code does not automatically reverse database schema changes. Before running destructive SQL updates, export or back up affected data and make schema changes backwards-compatible whenever possible.
