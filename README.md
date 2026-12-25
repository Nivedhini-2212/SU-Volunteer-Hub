# SU Volunteer Hub

A real-time Student Union (SU) volunteer signup and work allocation portal built for **ERM, Ambience, Media, Design, and Publicity** teams.

It replaces chaotic WhatsApp signup threads with a single shareable link, **hard atomic slot limits** (no overbooking even during simultaneous signups), **one-time Team Head invite links**, **manual work allocation**, and **Supabase PostgreSQL** storage with Row Level Security and AES-256-GCM phone encryption.

---

## The Problem It Solves

In college Student Unions, posting volunteer calls in WhatsApp groups causes students to copy-paste long numbered lists, flood the chat, accidentally exceed the required count, and lose track of who is assigned to which shift.

With **SU Volunteer Hub**:
- Heads share **one link** instead of a 100-message thread.
- Students fill their Name and Roll No once; the form **auto-locks at the exact volunteer limit**.
- Simultaneous submissions are serialized by the database so **10 seats never become 12**.
- Only authorized Team Heads can set limits, export rosters, and manually assign shifts (Name, Roll No, Time, and Work to Do).

---

## Key Features

- **5 SU Teams Supported**: **ERM**, **Ambience**, **Media**, **Design**, and **Publicity** (with color-coded badges and filters).
- **Atomic Slot Limits**: Backed by PostgreSQL `BEGIN` + `SELECT ... FOR UPDATE` row locking (or SQLite `BEGIN IMMEDIATE` locally) plus `UNIQUE(call_id, roll_no)` to prevent duplicate signups and overbooking under concurrent load.
- **Live Updates (SSE)**: Every open tab updates seat counts and flips calls to `FULL` instantly via Server-Sent Events (`/api/events`).
- **One-Time First-Run Admin Setup**: Zero hardcoded demo passwords or fake data. On an empty database, the portal prompts once to create the real **SU Core Admin**, then permanently locks the setup endpoint (`409`).
- **One-Time Team Head Invite Links**: SU Core Admin generates single-use, expiring invite links (`/?invite=<token>`) locked to a specific team. Each real head picks **their own full name, username, and password**. Only the SHA-256 hash of the token is stored.
- **Self-Service Password Change**: Every signed-in Head and Admin can update their password (verifies current password and signs out other active devices).
- **Manual Work Allocation**: Heads assign duties by entering **Student Name**, **Roll No**, **Time / Shift**, **Work Description**, and **Status** (`Assigned`, `In Progress`, `Completed`), with quick-fill chips from confirmed volunteers.
- **Student Duty Lookup**: Any student can enter their Roll No on the **Duty Roster** tab to view all confirmed signups and assigned shifts.
- **WhatsApp Share Helper**: Generates a clean, ready-to-paste announcement with a direct deep link (`/?call=<id>`).
- **Roster Management & CSV Export**: Heads can view private phone numbers (decrypted only for authorized heads), remove signups (atomically freeing 1 seat), and export rosters as formula-safe CSV files.
- **Audit Activity Log**: Tracks registrations, limit updates, removals, invites, head removals, password changes, and work allocations.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Node.js `>= 22.5` (built-in `node:http`, `node:crypto`, `node:sqlite`, `process.loadEnvFile`) |
| Production Database | **Supabase PostgreSQL** (`pg` driver) with **Row Level Security (RLS)** |
| Local Test Database | Built-in **SQLite** (`node:sqlite`, WAL mode) when `DATABASE_URL` is unset |
| Real-Time Updates | **Server-Sent Events (SSE)** |
| Frontend | Responsive Vanilla HTML, CSS, and JavaScript (zero build step) |
| Security | `scrypt` salted password hashing, SHA-256 invite hashing, **AES-256-GCM** phone encryption, login rate limiting, `HttpOnly`/`SameSite`/`Secure` cookies, XSS escaping, CSV formula neutralization |

---

## Project Structure

```text
su-volunteer-hub/
├── server.js               # HTTP server, REST API routes, SSE broadcaster, static file server
├── db.js                   # Team constants, atomic volunteer registration, helper queries
├── db-adapter.js           # Dual database adapter (Supabase PostgreSQL / local SQLite)
├── auth.js                 # Password hashing, sessions, cookies, RBAC, login rate limiter
├── crypto-util.js          # AES-256-GCM encryption/decryption for student phone numbers
├── package.json            # Scripts and single runtime dependency (pg)
├── .env.example            # Safe template for environment variables (commit this, NOT .env)
├── .gitignore              # Prevents committing .env, node_modules/, and local DB files
├── supabase/
│   └── schema.sql          # PostgreSQL schema + indexes + RLS lockdown for all 7 tables
├── public/
│   ├── index.html          # Student Portal, Duty Roster, Head Portal & modals
│   ├── styles.css          # Responsive design system & team color tokens
│   └── app.js              # Client logic, live SSE listener, forms & rendering
├── scripts/
│   └── check-supabase.js   # Verifies live Supabase connection and RLS status
├── tests/
│   └── concurrency-test.js # Automated security, encryption & 25-concurrent-signup test suite
└── docs/
    └── PROJECT_GUIDE.md    # Plain-English personal guide & viva/presentation reference
```

---

## Security Architecture

- **Passwords (One-Way Hashing)**: Stored as per-user salted `scrypt` hashes and verified with `crypto.timingSafeEqual`. Plaintext passwords are never stored.
- **One-Time Invite Tokens**: Only SHA-256 hashes (`token_hash`) are saved in `head_invites`. Tokens are single-use, expiring, and revocable.
- **Phone Number Encryption (Optional App-Layer)**: When `PHONE_ENCRYPTION_KEY` is set, student phone numbers are encrypted using **AES-256-GCM** (`enc:v1:<iv>:<tag>:<ciphertext>`) before storage and decrypted only for authorized team heads.
- **Supabase RLS**: Every table in `supabase/schema.sql` enables `ROW LEVEL SECURITY` with no public policies, blocking direct anonymous access via Supabase's REST API.
- **Strict RBAC**: Unauthenticated requests to head routes return `401`. Cross-team actions and head-on-admin actions return `403`.
- **Brute-Force Protection**: `/api/auth/login` rate-limits repeated failed attempts (`429 Too Many Requests`).
- **Safe Sessions & Headers**: `HttpOnly; SameSite=Lax` cookies (auto-adding `Secure` over HTTPS), `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`.
- **Injection Protection**: All SQL queries use parameterized placeholders (`?` → `$1, $2, ...`), all rendered UI text is HTML-escaped, and CSV exports prefix formula characters (`=`, `+`, `-`, `@`).

---

## Setup & Running Locally

### Prerequisites
- **Node.js `>= 22.5`** (tested on Node `v24.13.1`)
- A free **Supabase** project (optional — without `DATABASE_URL`, the server falls back to local SQLite)

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```
Edit `.env` and set:
```env
DATABASE_URL=postgresql://postgres:<URL-ENCODED-PASSWORD>@db.<project-ref>.supabase.co:5432/postgres
PHONE_ENCRYPTION_KEY=<64-hex-chars>
```
- **Important:** URL-encode special characters in your database password (for example, `@` → `%40`).
- **IPv4 Tip:** If your network cannot reach `db.<project-ref>.supabase.co`, copy the **Session pooler** URI from **Supabase Dashboard → Connect**.
- Generate a random 256-bit `PHONE_ENCRYPTION_KEY` with:
  ```bash
  node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
  ```

### 3. Verify Supabase Schema & RLS
```bash
npm run check:supabase
```
*(The server also initializes `supabase/schema.sql` automatically on startup, or you can paste it into Supabase's **SQL Editor**.)*

### 4. Start the Server
```bash
npm start
```
Open **`http://localhost:3000`**.

### 5. First-Time Onboarding
1. Click **Head Portal** (opens **Initial SU Core Admin Setup** automatically when no users exist).
2. Create your real **SU Core Admin** account.
3. Go to **Manage Heads & Invites**, generate one-time invite links for **ERM**, **Ambience**, **Media**, **Design**, and **Publicity**, and send each link directly to that team's real head.
4. Each head opens their link, sets their own username & password, and starts publishing calls and assigning duties.

---

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm start` | Starts the server (auto-loads `.env` if present) |
| `npm run check:supabase` | Tests live Supabase PostgreSQL connection & displays RLS status for all tables |
| `npm run test:concurrency` | Runs the automated test suite (25 simultaneous signups vs limit 10, RBAC, invites, encryption, password change, CSV formula protection, login rate limit) |

---

## API Overview

| Method | Endpoint | Access | Purpose |
|--------|----------|--------|---------|
| `GET` | `/api/meta` | Public | Teams, setup status, storage mode, active user |
| `GET` | `/api/events` | Public | Real-time SSE event stream |
| `GET` | `/api/calls` | Public | List volunteer calls with live filled counts |
| `POST` | `/api/calls/:id/register` | Public | Atomic volunteer signup (enforces cap & unique roll no) |
| `GET` | `/api/lookup?roll_no=...` | Public | Student self-service lookup of signups & duties |
| `GET` | `/api/allocations` | Public | Public team duty schedule (no phone numbers) |
| `GET` | `/api/stats` | Public | Summary statistics per SU team |
| `POST` | `/api/setup/admin` | First-run only | Creates initial SU Core Admin (locks after first user) |
| `POST` | `/api/auth/login` | Public (Rate-limited) | Sign in as Head or Admin |
| `POST` | `/api/auth/logout` | Authenticated | Sign out and delete session |
| `POST` | `/api/auth/change-password` | Authenticated | Change own password & revoke other sessions |
| `GET` | `/api/invites/:token` | Public | Validate a one-time Head invite link |
| `POST` | `/api/invites/:token/accept` | Public (Valid token) | Claim invite and set Head username & password |
| `GET/POST` | `/api/admin/invites` | Admin only | List or generate one-time Head invites |
| `DELETE` | `/api/admin/invites/:id` | Admin only | Revoke an unused invite |
| `GET/DELETE` | `/api/admin/heads` | Admin only | List accounts or remove outgoing team heads |
| `POST/PATCH/DELETE` | `/api/calls` & `/api/calls/:id` | Head/Admin | Create, edit limit/status, or delete calls for authorized team |
| `GET` | `/api/calls/:id/registrations` | Head/Admin | View team roster with decrypted phone numbers |
| `GET` | `/api/calls/:id/export.csv` | Head/Admin | Export formula-safe CSV roster |
| `DELETE` | `/api/registrations/:id` | Head/Admin | Remove a student signup & free 1 slot |
| `POST/PATCH/DELETE` | `/api/allocations` | Head/Admin | Create, update status/details, or delete work allocations |
| `GET` | `/api/activity` | Head/Admin | View team/system audit log |

---

## Deployment Checklist

1. Host on **Render**, **Railway**, **Fly.io**, or a VPS running Node.js `>= 22.5`.
2. Add environment variables on your host:
   - `DATABASE_URL` (use Supabase **Session pooler** URI if host is IPv4-only)
   - `PHONE_ENCRYPTION_KEY` (keep backed up safely so encrypted phone numbers remain readable)
   - `COOKIE_SECURE=true` (when served over HTTPS)
3. **Never commit `.env`, `node_modules/`, or `data/` to GitHub.** (Already protected by `.gitignore`.)

---

## License

Built for college Student Union volunteer coordination. Free to customize for your campus!
