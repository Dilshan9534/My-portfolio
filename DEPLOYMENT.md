# Deploying the portfolio

Three pieces go to three places:

| Piece | Goes to | Cost |
|---|---|---|
| React frontend | Vercel or Netlify (static host) | Free |
| Express backend | Render (web service) | Free tier available |
| MySQL database | Aiven (managed MySQL) | Free tier available |

Do them in this order — the backend needs the database URL, and the frontend
needs the backend URL.

---

## Step 0 — Push to GitHub

All three platforms deploy from a Git repo.

```bash
cd portfolio
git init
git add .
git commit -m "Initial portfolio"
git remote add origin https://github.com/your-username/portfolio.git
git push -u origin main
```

Make sure `.env` is in `.gitignore` — never commit real credentials. Only
`.env.example` should be in the repo.

---

## Step 1 — Database (Aiven)

Render only offers managed PostgreSQL, so MySQL comes from elsewhere. Aiven
has an always-free MySQL plan (1 GB storage, 1 GB RAM, no credit card).

1. Sign up at aiven.io and create a new **MySQL** service on the free plan.
2. Wait for it to finish provisioning (a few minutes).
3. From the service overview, copy the **host**, **port**, **user**,
   **password**, and **database name**.
4. Load the schema. From your machine:

```bash
mysql -h YOUR_HOST -P YOUR_PORT -u YOUR_USER -p --ssl-mode=REQUIRED YOUR_DB < backend/schema.sql
```

Note: the `CREATE DATABASE` / `USE` lines at the top of `schema.sql` may need
removing, since Aiven gives you a database that already exists (usually named
`defaultdb`). Delete those two lines and run against the existing database.

5. Edit your real name, bio, experience, projects, skills, and social links —
   either by editing `schema.sql` before loading it, or by connecting with a
   client (MySQL Workbench, TablePlus, DBeaver) afterwards.

**Heads up:** the free Aiven plan powers off after a period of inactivity.
Fine for a portfolio, but you'll get an email warning first.

---

## Step 2 — Backend (Render)

1. Go to render.com → **New** → **Web Service** → connect your GitHub repo.
2. Configure:
   - **Root Directory**: `backend`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Instance Type**: Free
3. Add environment variables (Render dashboard → Environment):

```
DB_HOST=your-aiven-host
DB_PORT=your-aiven-port
DB_USER=avnadmin
DB_PASSWORD=your-aiven-password
DB_NAME=defaultdb
DB_SSL=true
CORS_ORIGIN=https://your-frontend-url.vercel.app
```

(You won't know `CORS_ORIGIN` until Step 3 — leave it out for now, then come
back and add it.)

4. Deploy. When it's live, check `https://your-api.onrender.com/api/health` —
   it should return `{"status":"ok"}`.

**Free tier caveats:**
- The service **spins down after ~15 minutes of no traffic**, and the next
  request takes about a minute to wake it. Your visitors will hit this. A
  $7/month paid instance removes it, or you can accept the cold start.
- Render's free tier **blocks outbound SMTP ports** (25, 465, 587), so the
  nodemailer/Gmail setup will silently fail in production. See "Email in
  production" below.

---

## Step 3 — Frontend (Vercel)

1. Go to vercel.com → **Add New** → **Project** → import your repo.
2. Configure:
   - **Root Directory**: `frontend`
   - **Framework Preset**: Vite (usually auto-detected)
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
3. Add an environment variable:

```
VITE_API_URL=https://your-api.onrender.com
```

No trailing slash. This is read at **build time**, so if you change it later
you must redeploy for it to take effect.

4. Deploy. Copy the resulting URL.
5. Go back to Render and set `CORS_ORIGIN` to that URL, then redeploy the
   backend. Without this the browser will block your API calls.

Netlify works identically — same root directory, build command, and output
directory, with the env var set under Site settings → Environment variables.

---

## Step 4 — Verify

Open your site and check:
- About / Skills / Experience / Projects show **your** data, not the
  placeholder text. If you still see placeholders, the frontend can't reach
  the API — open the browser console and look for CORS or network errors.
- The booking form submits without error.
- Theme toggle and scroll animations work (these are pure frontend, so they
  work even if the API is down).

---

## Email in production

The nodemailer setup uses raw SMTP, which many free hosts block. If booking
emails don't arrive in production, switch to an HTTP-based email API — they
use normal HTTPS, so nothing blocks them:

- **Resend** — 3,000 emails/month free, simplest API
- **Brevo** — 300 emails/day free
- **SendGrid** — has an HTTP API alongside SMTP

You'd replace the `transporter.sendMail(...)` calls in `backend/mailer.js`
with a `fetch()` to the provider's API. The rest of the booking flow is
unchanged, and bookings still save to MySQL either way.

You can also skip email entirely and just check bookings with
`GET /api/appointments` or a database client.

---

## Custom domain

Once it's working, both Vercel and Render let you attach a custom domain for
free (you buy the domain separately, ~$10/year from Namecheap, Cloudflare,
Porkbun). Point the domain at the frontend; the API can stay on its
`onrender.com` URL, or get a subdomain like `api.yourname.com`.

Remember to update `CORS_ORIGIN` on the backend to the new domain.

---

## Alternatives worth knowing

- **Railway** — hosts the Node app *and* MySQL together, which is simpler than
  splitting across two providers. Usage-based pricing, no permanent free tier.
- **Fly.io / DigitalOcean App Platform** — similar all-in-one story.
- **Switch to PostgreSQL** — Render offers managed Postgres directly, so you
  could host everything on Render. Requires porting the SQL (mostly the
  `AUTO_INCREMENT` and `ENUM` bits in `schema.sql`).
- **Drop the backend entirely** — if the booking form isn't essential, put
  your content in `frontend/src/data/placeholder.js` and deploy the frontend
  alone to Vercel. Zero cost, zero cold starts, nothing to maintain.
