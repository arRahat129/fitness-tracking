# Fitness SaaS Application — Product & Technical Plan

## Product Summary

A **web-only, responsive** SaaS platform where **multiple gym owners** subscribe to the platform, onboard their gym, invite staff/trainers, and manage members. All users sign in through a **single portal** and select (or are routed to) their gym context after authentication.

| Decision | Your Choice |
|---|---|
| Platform | Web only (responsive) |
| MVP scope | Full suite |
| Tenancy | Single login portal + gym context after sign-in |
| Payments | Stripe for platform subscriptions + gym member billing |
| Frontend | Next.js (JavaScript), Tailwind, HeroUI + DaisyUI utilities |
| Backend | Express.js (JavaScript) |
| Database | MongoDB Atlas — **native driver only** (no Mongoose) |
| Auth | Better Auth |
| UX | React Icons, Framer Motion, Lenis, dark/light theme provider |
| Deploy | Vercel (Next.js) + Railway/Render (Express API) |

---

## Recommended Role Model

Use **6 roles** scoped per gym (except Super Admin):

```mermaid
flowchart TB
  subgraph platform [Platform Level]
    SuperAdmin[SuperAdmin]
  end
  subgraph gym [Gym Tenant]
    Owner[GymOwner]
    Admin[GymAdmin]
    Staff[FrontDeskStaff]
    Trainer[Trainer]
    Member[Member]
  end
  SuperAdmin --> Owner
  Owner --> Admin
  Admin --> Staff
  Admin --> Trainer
  Owner --> Member
  Staff --> Member
  Trainer --> Member
```

| Role | Scope | Key Permissions |
|---|---|---|
| **Super Admin** | Platform | Manage all gyms, platform plans, billing overrides, support |
| **Gym Owner** | One gym | Full gym control, Stripe Connect setup, staff invites, subscription |
| **Gym Admin** | One gym | Members, memberships, schedules, reports (no billing ownership transfer) |
| **Front Desk Staff** | One gym | Check-in, member lookup, basic member CRUD |
| **Trainer** | One gym | Assign workouts, manage classes, view/update member progress |
| **Member** | One gym | View schedule, log workouts/nutrition, track progress, pay dues |

A user can belong to **multiple gyms** with different roles (e.g. Member at Gym A, Trainer at Gym B).

---

## High-Level Architecture

```mermaid
flowchart LR
  User[Browser] --> NextApp[Next.js on Vercel]
  NextApp --> ExpressAPI[Express API on Railway]
  ExpressAPI --> MongoDB[(MongoDB Atlas)]
  ExpressAPI --> Stripe[Stripe + Stripe Connect]
  NextApp --> BetterAuth[Better Auth]
  BetterAuth --> MongoDB
  ExpressAPI --> Email[Resend or SendGrid]
```

**Monorepo structure** (recommended):

```
fitness-tracking/
├── plan.md
├── .gitignore               # ignores all .env files
├── apps/
│   ├── web/                 # Next.js frontend
│   │   ├── .env             # frontend secrets (local — not committed)
│   │   ├── .env.example     # template committed to git
│   │   └── ...
│   └── api/                 # Express.js REST API (server lives here)
│       ├── .env             # backend secrets incl. MongoDB Atlas URI (local — not committed)
│       ├── .env.example     # template committed to git
│       ├── src/
│       │   ├── index.js           # Express entry point (starts server)
│       │   ├── config/
│       │   │   └── env.js         # loads & validates .env vars
│       │   ├── db/
│       │   │   └── mongodb.js     # MongoDB Atlas connection (native driver)
│       │   ├── middleware/        # auth, RBAC, rate limit
│       │   ├── routes/            # /api/v1/* route handlers
│       │   └── services/          # business logic
│       └── package.json
├── packages/
│   └── shared/              # Shared constants, validation schemas (JS)
└── README.md
```

- **Next.js (`apps/web`)**: UI, Better Auth client/session, server actions only where needed for auth cookies
- **Express (`apps/api`)**: Standalone Node server — all business logic, Stripe webhooks, MongoDB access, RBAC enforcement
- **Shared (`packages/shared`)**: Role enums, API route constants, Zod/Joi validation (JS)

---

## Server API Location & Environment Configuration

### Where the API server lives

The Express API is a **separate app** at **`apps/api/`**. It is **not** inside the Next.js app. During development it runs on its own port (default `4000`); in production it deploys to **Railway/Render** while the Next.js frontend deploys to **Vercel**.

```
apps/api/src/index.js   →  starts Express, listens on PORT from .env
apps/api/src/db/mongodb.js   →  connects to MongoDB Atlas using MONGODB_URI from .env
```

The Next.js frontend calls the API via `NEXT_PUBLIC_API_URL` (e.g. `http://localhost:4000` locally, `https://api.yourapp.com` in production).

### MongoDB Atlas (you provide the connection)

The database is hosted on **MongoDB Atlas** (cloud). You will supply the connection string; we store it in **`apps/api/.env`** — never hard-coded in source files and never committed to git.

**`apps/api/.env`** (created locally by you — gitignored):

```env
# Server
PORT=4000
NODE_ENV=development

# MongoDB Atlas — you provide this connection string
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/fitness_tracking?retryWrites=true&w=majority
MONGODB_DB_NAME=fitness_tracking

# Auth
BETTER_AUTH_SECRET=your-random-secret-here
BETTER_AUTH_URL=http://localhost:3000

# Stripe
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Email
RESEND_API_KEY=re_...

# CORS — frontend origin allowed to call this API
CLIENT_URL=http://localhost:3000
```

**`apps/web/.env`** (frontend — gitignored):

```env
NEXT_PUBLIC_API_URL=http://localhost:4000
BETTER_AUTH_SECRET=your-random-secret-here
BETTER_AUTH_URL=http://localhost:3000
```

### .env rules

| File | Location | Committed to git? |
|---|---|---|
| `.env` | `apps/api/.env`, `apps/web/.env` | **No** — contains real secrets |
| `.env.example` | Same folders | **Yes** — documents required keys with placeholder values |

- **`dotenv`** loads `apps/api/.env` at server startup in `src/config/env.js`
- **`src/db/mongodb.js`** reads `process.env.MONGODB_URI`, creates a singleton `MongoClient`, and exports `getDb()` for all routes
- Root **`.gitignore`** includes `.env` and `**/.env` so secrets are never pushed
- On **Railway/Render**, the same variables are set in the hosting dashboard (not via a file)
- On **Vercel**, frontend env vars are set in the Vercel project settings

---

## Multi-Tenancy Strategy

Every gym is a **tenant** document. All tenant-scoped data includes `gymId`.

- **Gym onboarding**: Owner signs up → creates gym profile → selects platform plan → completes Stripe Connect onboarding
- **Gym context**: After login, user sees a **gym switcher** if they belong to multiple gyms; API requires `X-Gym-Id` header or session-stored active gym
- **Data isolation**: All Express queries filter by `{ gymId }` + role permissions; never trust client-only filtering
- **Indexes**: Compound indexes on `(gymId, ...)` for members, check-ins, workouts, etc.

---

## MongoDB Collections (Native Driver)

| Collection | Purpose |
|---|---|
| `users` | Better Auth user records |
| `gyms` | Tenant profile, settings, Stripe Connect account ID |
| `gym_memberships` | `{ userId, gymId, role, status }` — RBAC join table |
| `platform_plans` | SaaS tiers (Basic/Pro/Enterprise) |
| `gym_subscriptions` | Gym owner's platform subscription (Stripe sub ID) |
| `member_plans` | Membership tiers per gym (Monthly, Annual, PT package) |
| `members` | Member profile extensions per gym |
| `check_ins` | Attendance / front-desk check-in log |
| `exercises` | Global + gym-custom exercise library |
| `workout_templates` | Trainer-created workout plans |
| `member_workouts` | Assigned/completed workouts |
| `classes` | Group class schedule |
| `class_bookings` | Member class reservations |
| `nutrition_logs` | Daily food/calorie entries |
| `progress_records` | Weight, body fat, measurements, photos metadata |
| `notifications` | In-app notification queue |
| `audit_logs` | Admin actions for compliance |

Use **MongoDB transactions** for payment + membership state changes.

---

## Authentication (Better Auth)

- Email/password + optional Google OAuth for MVP
- Session stored in HTTP-only cookies (Next.js handles auth routes via Better Auth)
- Express middleware validates session token forwarded from Next.js (or shared session store)
- **Invitation flow**: Gym Owner/Admin sends email invite → user accepts → `gym_memberships` record created with role

---

## Payments (Stripe)

### 1. Platform subscription (gym pays you)

- Stripe Products/Prices for platform tiers
- Checkout Session on gym onboarding
- Webhooks: `customer.subscription.created/updated/deleted` → update `gym_subscriptions`
- Lock gym features if subscription lapses (grace period configurable)

### 2. Member billing (gym collects from members)

- **Stripe Connect** (Express accounts) — each gym connects their Stripe account
- Gym creates member plans → members pay via Checkout or saved payment methods
- Platform can take **application fee** (% per transaction) as revenue share
- Webhooks: `payment_intent.succeeded`, `invoice.paid` → update member status

```mermaid
sequenceDiagram
  participant Owner as GymOwner
  participant Platform as PlatformStripe
  participant Connect as StripeConnect
  participant Member as Member
  Owner->>Platform: Subscribe to SaaS plan
  Owner->>Connect: Complete Connect onboarding
  Member->>Connect: Pay membership fee
  Connect->>Platform: Application fee
  Connect->>Owner: Payout to gym account
```

---

## Feature Modules (Full Suite MVP)

### Module 1 — Platform & Gym Onboarding

- Super Admin dashboard: list gyms, MRR, churn, plan management
- Gym Owner registration wizard: gym details → plan selection → Stripe Connect
- Gym settings: branding (logo, colors), business hours, timezone

### Module 2 — Member Management

- CRUD members, assign membership plans, freeze/cancel
- Member portal: profile, active plan, payment history, upcoming classes

### Module 3 — Check-In & Front Desk

- QR code or search-based check-in
- Daily attendance view, visit history per member

### Module 4 — Workouts & Classes

- Exercise library (seed global exercises; gyms can add custom)
- Workout template builder (sets, reps, rest)
- Trainer assigns workouts to members; member marks complete
- Class schedule (recurring), capacity limits, booking/cancellation

### Module 5 — Nutrition & Progress

- Nutrition log: meals, macros, daily targets
- Progress tracker: weight, measurements, optional progress photos (store in S3/Cloudinary)
- Charts on member dashboard (recharts or similar)

### Module 6 — Notifications & Reports

- In-app notifications (new workout assigned, class reminder, payment due)
- Email via Resend/SendGrid for invites, payment receipts, reminders
- Reports: revenue, active members, attendance trends, retention (gym admin/owner)

---

## Frontend UX Stack

| Library | Use |
|---|---|
| **HeroUI** | Primary components: tables, modals, forms, nav, cards |
| **DaisyUI** | Utility patterns where HeroUI lacks a quick primitive |
| **Tailwind CSS** | Layout, spacing, responsive design |
| **Framer Motion** | Page transitions, modal enter/exit, micro-interactions |
| **Lenis** | Smooth scroll on marketing/landing pages |
| **React Icons** | Icon set across app |
| **Theme provider** | `next-themes` for dark/light toggle, synced with HeroUI tokens |

**Key pages:**

- `/` — Marketing landing
- `/login`, `/register` — Auth
- `/select-gym` — Gym picker after login
- `/dashboard` — Role-aware home (different per role)
- `/members`, `/check-in`, `/workouts`, `/classes`, `/nutrition`, `/progress`, `/reports`, `/settings`, `/billing`

---

## API Design (Express)

RESTful JSON API under `/api/v1/`:

- `POST /auth/*` — delegated to Better Auth on Next.js; Express validates sessions
- `GET/POST /gyms`, `GET /gyms/:id`
- `GET/POST /members`, `POST /members/:id/check-in`
- `GET/POST /workouts`, `/classes`, `/nutrition`, `/progress`
- `POST /stripe/webhook` — raw body, signature verification
- `GET /reports/:type` — role-gated

**RBAC middleware:** `requireRole(['GymOwner', 'GymAdmin'])` on every route.

---

## Security Essentials

- Validate `gymId` on every tenant route server-side
- Stripe webhook signature verification
- Rate limiting on auth and check-in endpoints
- Input validation (Zod in JS) on all write endpoints
- CORS: allow only `CLIENT_URL` from `.env` (Vercel frontend origin in production)
- All secrets (MongoDB Atlas URI, Stripe keys, auth secret) live in `.env` files locally and in hosting dashboards in production — **never committed to git**

---

## Implementation Phases

### Phase 0 — Foundation (Week 1–2)

- [ ] Monorepo scaffold: `apps/web`, `apps/api`, `packages/shared`
- [ ] Create `.env.example` files for `apps/api` and `apps/web`; add `.env` to `.gitignore`
- [ ] You provide `MONGODB_URI` in `apps/api/.env`; wire up `src/db/mongodb.js` (native driver singleton)
- [ ] Better Auth setup with email/password
- [ ] Theme provider, HeroUI + Tailwind config, base layout
- [ ] Express health check + auth middleware (`apps/api/src/index.js` on port 4000)

### Phase 1 — Tenancy & Platform Billing (Week 3–4)

- [ ] Gym CRUD, gym membership join table, gym switcher UI
- [ ] Super Admin minimal panel
- [ ] Stripe platform subscriptions + webhooks
- [ ] Gym onboarding wizard

### Phase 2 — Members & RBAC (Week 5–6)

- [ ] Full role enforcement on API
- [ ] Member CRUD, membership plans
- [ ] Stripe Connect onboarding for gyms
- [ ] Member payment checkout

### Phase 3 — Operations (Week 7–8)

- [ ] Check-in system
- [ ] Staff/trainer invite flows
- [ ] Audit logging

### Phase 4 — Fitness Features (Week 9–11)

- [ ] Exercise library, workout templates, assignments
- [ ] Class scheduling and bookings
- [ ] Nutrition logging
- [ ] Progress tracking + charts

### Phase 5 — Notifications & Reports (Week 12)

- [ ] In-app notifications
- [ ] Email integration
- [ ] Admin/owner report dashboards

### Phase 6 — Polish & Launch (Week 13–14)

- [ ] Framer Motion page transitions
- [ ] Lenis on landing page
- [ ] Responsive QA, error states, empty states
- [ ] Deploy to Vercel + Railway, production Stripe mode

---

## Key Dependencies

**Frontend (`apps/web`):**
`next`, `better-auth`, `@heroui/react`, `tailwindcss`, `daisyui`, `react-icons`, `framer-motion`, `@studio-freight/lenis`, `next-themes`, `@tanstack/react-query`

**Backend (`apps/api`):**
`express`, `mongodb`, `dotenv`, `better-auth` (server adapter), `stripe`, `zod`, `cors`, `helmet`, `express-rate-limit`, `resend`

---

## Open Items (Non-Blocking — Defaults Chosen)

| Item | Default for MVP |
|---|---|
| File uploads (progress photos) | Cloudinary free tier |
| Email provider | Resend |
| Data fetching | TanStack Query on frontend |
| Validation | Zod (JavaScript) |
| CI | GitHub Actions — lint + test on PR |

---

## Success Criteria for MVP Launch

- Gym owner can sign up, pay platform subscription, connect Stripe, invite staff
- Staff can check in members; trainers can assign workouts
- Members can log nutrition, track progress, pay membership online
- Super Admin can view all gyms and platform revenue
- Dark/light mode works across all pages
- App is responsive on mobile browsers
