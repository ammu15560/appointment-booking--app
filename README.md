# Appointment Booking App

A full-stack appointment booking web application deployed on a free cloud stack. Users can submit an appointment (name, email, and preferred date), which is saved to a PostgreSQL database and displayed in real time under **Recent Bookings**.

## Live Links
- **Live App:** https://appointment-booking-app-lct2.onrender.com
- **Source Code:** https://github.com/ammu15560/appointment-booking--app

> **Note:** This app runs on Render's free tier, so if it has been inactive for ~15 minutes, the first load may take 30–50 seconds to wake up.

---

## Architecture & Tech Stack
- **Frontend:** HTML, CSS, and vanilla JavaScript (`public/index.html`)
- **Backend:** Node.js + Express (`server.js`)
- **Database:** Supabase (PostgreSQL)
- **Hosting:** Render (Free Web Service)

---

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
