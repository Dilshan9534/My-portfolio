# Portfolio — React + Node + MySQL

A personal portfolio site with About, Experience, and Projects sections, plus a
"book an appointment" contact form that saves requests to MySQL.

## Structure

```
portfolio/
  backend/     Express API + MySQL
  frontend/    React (Vite)
```

## 1. Set up the database

Make sure MySQL is running locally, then:

```bash
mysql -u root -p < backend/schema.sql
```

This creates the `portfolio_db` database with `profile`, `experience`,
`projects`, and `appointments` tables, and inserts placeholder sample data —
edit the `INSERT` statements at the bottom of `backend/schema.sql`, or just
update the rows directly in MySQL, to add your real name, bio, experience,
and projects.

## 2. Run the backend

```bash
cd backend
cp .env.example .env   # fill in your DB credentials
npm install
npm run dev             # starts on http://localhost:5000
```

## 3. Run the frontend

```bash
cd frontend
npm install
npm run dev              # starts on http://localhost:5173
```

The Vite dev server proxies `/api` requests to `http://localhost:5000`, so
just open http://localhost:5173.

## Getting notified of bookings

By default, bookings just land in the `appointments` table — you'd have to
check MySQL or call `GET /api/appointments` to see them. To get an email the
moment someone books, fill in the SMTP section of `backend/.env`:

```
OWNER_EMAIL=you@example.com
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=you@example.com
SMTP_PASS=your-app-password
SMTP_FROM=you@example.com
```

- If you use Gmail, you need an **app password** (not your normal password) —
  enable 2FA on your Google account, then generate one at
  myaccount.google.com/apppasswords.
- Any SMTP provider works (Gmail, Outlook, SendGrid, Mailgun, etc.) — just
  swap the host/port/credentials.
- Leave `SMTP_HOST` blank and email sending is skipped silently — bookings
  still save to the database either way.
- The visitor who booked also gets a short "request received" confirmation
  email automatically.

## Customizing

- **Your info**: edit the rows in the `profile`, `experience`, `projects`, and
  `skills` tables (via MySQL directly, or extend the API with an admin form
  later). The `profile` row also holds your `github_url`, `linkedin_url`,
  `leetcode_url`, and `whatsapp_number` — set those to your real accounts and
  the sidebar icons / WhatsApp button will link to them automatically. Leave
  any of them blank and that icon just won't render.
- **WhatsApp number**: store it in `whatsapp_number` as digits only, with
  country code and no `+`, spaces, or dashes (e.g. `15551234567` for a US
  number). The floating button in the bottom-right opens a chat with you on
  `wa.me`.
- **Design**: colors, fonts, and layout tokens are in `frontend/src/index.css`.
  The drifting background shapes behind the About section are pure CSS
  (`.hero-orb`) and respect `prefers-reduced-motion`. They span the full
  viewport width and scale with `clamp()`/`vw`, so they adapt to any screen.
- **Dark / light theme**: the button in the top-right corner toggles it. The
  choice is saved to `localStorage` and defaults to your OS preference on a
  first visit. An inline script in `index.html` applies the theme before the
  first paint so there's no flash. Both palettes live at the top of
  `index.css` — `:root` for dark, `:root[data-theme='light']` for light.
- **Scroll animations**: elements fade and slide up as they come into view.
  Add `data-reveal` to any element to opt it in; `useScrollReveal.js` picks it
  up with an IntersectionObserver. Add an inline `transitionDelay` to stagger
  items within a group (see `Projects.jsx` for the pattern).
- **Appointment booking**: `POST /api/appointments` rejects double-bookings
  for the same date + time. `GET /api/appointments` lists all requests so you
  can review and confirm them (e.g. from a MySQL client, or wire up a small
  admin page later).

## API summary

| Method | Endpoint                     | Purpose                      |
|--------|-------------------------------|-------------------------------|
| GET    | `/api/profile`                | Your info                    |
| GET    | `/api/skills`                 | Skills list                  |
| GET    | `/api/experience`             | Work history                 |
| GET    | `/api/projects`               | Project list                 |
| POST   | `/api/appointments`           | Book a call                  |
| GET    | `/api/appointments`           | List bookings (admin)        |
| PUT    | `/api/appointments/:id/status`| Confirm/cancel a booking      |
