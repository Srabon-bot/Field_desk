# FieldDesk — Build Guide (MERN + TypeScript + Stripe)

**Version:** 1.0 · **Your stack:** React 19 + Vite + TypeScript · Express 5 + TypeScript + Mongoose · MongoDB Atlas · Stripe (test mode) · GitHub Actions · Vercel + Render

This is not a spec you skim. It is a build order. Follow it top to bottom, type the code yourself, run every checkpoint, and write one sentence in `LEARNING_LOG.md` each day about what confused you.

---

## 0. Read this first

### 0.1 The rules (do not skip)

1. **Type, don't paste.** You may read a snippet here and retype it. You may not `Ctrl+A`/`Ctrl+C` a whole solution into a file.
2. **AI policy.** AI is allowed only as a *documentation lookup* or *error explainer* after you have spent 15 minutes on the problem yourself: read the error, check the file, search the official docs, then ask. Never ask AI to "write the phase". Log what you asked in `LEARNING_LOG.md`.
3. **Research first, code second.** Every phase has a *Learn first* list. Spend 10–20 minutes there before opening your editor. These are primary sources (MDN, Express, Mongoose, MongoDB, Stripe, Node, React Router).
4. **One phase at a time.** Do not start Phase 6 while Phase 5 is red. A phase is done only when its checkpoint passes and you have committed.
5. **Commit every working step.** Target 35–50 meaningful commits. `git log` is part of your resume. No "final final fix" commits.
6. **Keep secrets out of git.** Only `*.example` files are committed. If you ever paste a key into a file, rotate it and add the file to `.gitignore`.

### 0.2 Daily loop

```
read docs (15 min) → plan today's files (5 min) → code → run checkpoint →
write learning log (3 lines) → commit with a real message
```

### 0.3 Tools you need installed

Check first:

```bash
node -v     # 20.19+ / 22.12+ / 24+ works; this guide was checked on Node 24
npm -v
git --version
```

You also need free accounts: **MongoDB Atlas** (M0 cluster), **Stripe** (test mode), **GitHub**, **Vercel**, **Render**. Create them during Phase 1; don't do it at deploy time.

### 0.4 What "done" means at the end

- [ ] Both apps run locally with one command each.
- [ ] Three demo accounts work: customer, technician, admin.
- [ ] Two parallel slot-claim requests produce exactly one success and one `409`.
- [ ] Stripe test card completes checkout; webhook marks the job paid exactly once.
- [ ] 15+ API tests and 2+ client tests pass in CI on a clean GitHub push.
- [ ] Live client + live API + demo accounts in the README, no errors on hard reload.
- [ ] 35+ commits with descriptive messages.
- [ ] You can answer every question in §10 without looking at the code.

---

## 1. Why this project

### 1.1 What the 2026 research actually says

I read current portfolio/job-market guidance before choosing this. The consistent signals:

- **Fewer entry-level postings, more competition from AI-generated clones.** Recruiters skim for ~5 minutes. They want a live demo, a case-study README, and evidence you understand the system.
- **Depth beats count.** Two or three finished, deployed, explainable projects beat ten tutorials. Generic todo/weather/e-commerce/chat clones are a negative signal.
- **The skills that show up in real junior MERN postings (including Bangladesh):** React/Next.js, TypeScript, Node + Express, REST APIs, MongoDB or SQL, Git, deployment, testing, and increasingly Docker/CI.
- **The projects that stand out** are internal tools and workflows with real constraints: state transitions, permissions, conflict handling, failure handling, audit trails — not more UI pages.

Sources are in §13. Read the "Industry-Grade Projects" and Nucamp pieces once yourself; they explain the reasoning better than a resume coach will.

### 1.2 Why FieldDesk fits *you*

You already built YardClub: roles, catalog, booking, dashboards, analytics, Stripe. The confusing parts were invisible machinery (Better Auth → JWT → JWKS → server actions, webhook idempotency, in-memory analytics), and the code had correctness gaps (read-then-write availability, no DB constraint, no tests, zero commits).

FieldDesk keeps the shape you know and replaces the magic with mechanisms you can explain:

| YardClub (old) | FieldDesk (new) | Why it's better for learning/resume |
| --- | --- | --- |
| Next.js App Router + server actions | React + Vite + explicit REST calls | You see every HTTP request; no framework magic |
| Better Auth + remote JWKS | Your own bcrypt + JWT + middleware | You learn hashing, tokens, 401 vs 403 |
| "Is quantity > 0?" availability | Unique partial index + atomic slot claim | A DB-enforced correctness guarantee you can prove with a test |
| Ad-hoc status strings | Explicit state machine table + optimistic version | You can explain invalid transitions |
| No audit of who changed what | `AuditLog` collection on every state change | Real internal-tool feature |
| Stripe webhook with fragile guards | Raw-body signature + event dedupe + idempotent finalize | Same domain, taught in four small steps |
| In-memory analytics over everything | Real MongoDB `$match`/`$group`/`$lookup` aggregations | Actually learn aggregation pipelines |
| No tests, no commits | node:test + Supertest + CI + 35+ commits | The evidence recruiters look for |

### 1.3 The one-line pitch

> **FieldDesk** is a field-service dispatch app that lets customers request a visit, lets an admin assign a technician to an exact time slot without double-booking, and gives customer, technician, and admin dashboards with a full audit trail and Stripe test payments.

Say this out loud. If you can't explain a word in it, that's today's research task.

### 1.4 Scope — build this, not that

**Core (must finish):**
- 3 roles: `customer`, `technician`, `admin`
- Service catalog with filters, sorting, pagination
- Request a job → admin assigns technician + date + slot
- Conflict-safe slot claims (the headline feature)
- Job state machine + audit log
- Stripe test checkout + signed webhook + idempotent payment finalization
- 3 role dashboards + analytics
- Tests, CI, deployment, case-study README

**Explicit non-goals (say "not in scope" if asked):**
- Email verification, password reset, Google login
- Real production payouts, live Stripe keys, tax, invoicing PDFs
- Real-time chat, WebSockets, Redis, microservices, Docker/Kubernetes
- Mobile app

**Stretch only after everything above is green:** shared TS package, httpOnly cookie auth, scheduled reminder emails, Docker, admin refund endpoint.

---

## 2. Architecture

### 2.1 Request lifecycle

```
Browser (React + Vite, port 5173)
   │  fetch('/jobs', { headers: Authorization: Bearer <JWT> })
   ▼
Express API (port 4000 locally / Render in prod)
   ├── cors( exact CLIENT_URL only )
   ├── POST /api/payments/webhook  ← express.raw() BEFORE express.json()
   ├── express.json()
   ├── /api/auth/* (public)
   ├── verifyToken → verifyRole (DB role, not token role)
   ├── route → Zod parse → service function
   └── Mongoose → MongoDB Atlas
   ▼
ApiResult<T> JSON → typed client → React state
```

**Three rules to repeat until they're boring:**
1. The browser never decides prices, roles, or status. Server does.
2. Every protected route checks the **DB user**, not a role claim in the token.
3. Every write is either a guard in `findOneAndUpdate` or protected by a DB index — never just "we checked before".

### 2.2 Folder tree (create exactly this in Phase 1)

```
fielddesk/
├── PROJECT_GUIDE.md
├── LEARNING_LOG.md
├── .gitignore
├── package.json                 # npm workspaces root, private
├── .github/workflows/ci.yml
├── apps/
│   ├── server/
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   ├── .env.example
│   │   ├── src/
│   │   │   ├── server.ts          # listen() only
│   │   │   ├── app.ts             # Express app, exported for tests
│   │   │   ├── db.ts
│   │   │   ├── env.ts             # Zod-validated process.env
│   │   │   ├── lib/
│   │   │   │   ├── http.ts        # ok()/fail()/asyncHandler()
│   │   │   │   ├── auth.ts        # hash, sign, verify
│   │   │   │   ├── money.ts       # cents helpers
│   │   │   │   ├── slots.ts       # allowed slots config
│   │   │   │   └── stripe.ts      # lazy Stripe client
│   │   │   ├── middleware/
│   │   │   │   └── auth.ts        # verifyToken, requireRole
│   │   │   ├── models/
│   │   │   │   ├── User.ts
│   │   │   │   ├── Service.ts
│   │   │   │   ├── Job.ts
│   │   │   │   ├── SlotClaim.ts
│   │   │   │   ├── Invoice.ts
│   │   │   │   ├── AuditLog.ts
│   │   │   │   └── ProcessedEvent.ts
│   │   │   ├── services/
│   │   │   │   ├── job-service.ts
│   │   │   │   ├── slot-service.ts
│   │   │   │   ├── payment-service.ts
│   │   │   │   └── analytics-service.ts
│   │   │   ├── routes/
│   │   │   │   ├── auth.ts
│   │   │   │   ├── services.ts
│   │   │   │   ├── jobs.ts
│   │   │   │   ├── admin.ts
│   │   │   │   ├── payments.ts
│   │   │   │   └── system.ts
│   │   │   ├── types/
│   │   │   │   ├── domain.ts
│   │   │   │   └── express.d.ts
│   │   │   └── scripts/seed.ts
│   │   └── test/
│   │       ├── setup.ts
│   │       ├── auth.test.ts
│   │       ├── jobs.test.ts
│   │       ├── slots.test.ts
│   │       └── payments.test.ts
│   └── client/
│       ├── package.json
│       ├── vite.config.ts
│       ├── tsconfig.app.json
│       ├── .env.example
│       ├── index.html
│       └── src/
│           ├── main.tsx
│           ├── App.tsx
│           ├── index.css
│           ├── types/api.ts
│           ├── lib/api.ts
│           ├── lib/auth.tsx
│           ├── components/{ui,layout,jobs,services,charts}/
│           └── pages/{public,auth,customer,technician,admin}/
└── docs/
    └── API.md                   # keep in sync with §4; update in every phase
```

### 2.3 State machines (write these on paper before coding)

**Job:**

```
requested ──assign──▶ assigned ──start──▶ in_progress ──finish──▶ completed
    │                    │                    │
    └──cancel────────────┴────cancel──────────┴──▶ cancelled
```

`completed` and `cancelled` are terminal. Only the assigned technician can `start`/`finish`. Only the customer can cancel a `requested` job. Admin can cancel anything and assign anything not terminal.

**Invoice / payment:**

```
unpaid ──checkout──▶ pending ──webhook──▶ paid ──refund event──▶ refunded
                       └──expired/failed──▶ failed
```

**Slot claim:** `held` → `released` (on cancel/reassign). Only `held` claims block a slot.

---

## 3. Data model

Store **all money as integer minor units** (poisha for BDT). Store dates as `"YYYY-MM-DD"` strings and slots as `"HH:MM"` strings. This avoids timezone drift. Never use float money.

### 3.1 Shared domain types (copy into both apps)

`apps/server/src/types/domain.ts` and later `apps/client/src/types/api.ts` should match:

```ts
export type Role = 'customer' | 'technician' | 'admin';
export type JobStatus =
  | 'requested' | 'assigned' | 'in_progress' | 'completed' | 'cancelled';
export type PaymentStatus = 'unpaid' | 'pending' | 'paid' | 'failed' | 'refunded';

export interface AuthUser {
  id: string;
  name: string;
  email: string;
  role: Role;
}

export type ApiResult<T> =
  | { ok: true; data: T }
  | { ok: false; error: string; code?: string };

export interface ServiceDTO {
  id: string;
  slug: string;
  name: string;
  category: string;
  description: string;
  baseFeeCents: number;
  hourlyRateCents: number;
  durationMinutes: number;
  area: string;
  terms: string;
  active: boolean;
}

export interface JobDTO {
  id: string;
  reference: string;
  customerId: string;
  serviceId: string;
  technicianId: string | null;
  date: string;
  slot: string;
  address: string;
  phone: string;
  notes: string;
  estimatedCents: number;
  status: JobStatus;
  paymentStatus: PaymentStatus;
  version: number;
  createdAt: string;
}
```

**Why duplicated types?** A shared package means build order, path aliases, and Vite config bugs. Duplicate these 40 lines on purpose. If you want a shared package later, that's Stretch #1.

### 3.2 Collections and indexes

| Collection | Important fields | Indexes |
| --- | --- | --- |
| `users` | name, email (lowercased), passwordHash, role, phone, address, active | `{ email: 1 }` **unique** |
| `services` | name, slug, category, baseFeeCents, hourlyRateCents, durationMinutes, area, terms, active | `{ slug: 1 }` unique; `{ active:1, category:1, createdAt:-1 }` |
| `jobs` | reference, customerId, serviceId, technicianId, date, slot, address, phone, notes, estimatedCents, status, paymentStatus, version | `{ reference:1 }` unique; `{ customerId:1, createdAt:-1 }`; `{ technicianId:1, date:1 }`; `{ status:1, createdAt:-1 }` |
| `slotclaims` | technicianId, date, slot, jobId, status | **partial unique**: `{ technicianId:1, date:1, slot:1 }` where `{ status:'held' }` |
| `invoices` | jobId, amountCents, currency, status, stripeSessionId, stripePaymentIntentId | `{ jobId:1 }` unique; `{ stripeSessionId:1 }` sparse unique; `{ stripePaymentIntentId:1 }` sparse unique |
| `auditlogs` | actorId, actorRole, action, entity, entityId, from, to, metadata | `{ entityId:1, createdAt:-1 }` |
| `processevents` | eventId, type, receivedAt | `{ eventId:1 }` unique |

Read the [MongoDB partial index docs](https://www.mongodb.com/docs/manual/core/index-partial/) and [unique index docs](https://www.mongodb.com/docs/manual/core/index-unique/) now. The partial unique index is the whole ballgame: **the database, not your code, rejects the second claim.**

### 3.3 Example seed documents

```js
// services
{
  slug: 'ac-repair', name: 'AC Repair & Service', category: 'Home Appliances',
  baseFeeCents: 150000,          // 1500 BDT
  hourlyRateCents: 60000,        // 600 BDT/hour
  durationMinutes: 90,           // 1500 + 900 = 2400 BDT
  area: 'Dhaka', active: true
}

// a held claim
{ technicianId: '<id>', date: '2026-12-05', slot: '10:00',
  jobId: '<id>', status: 'held' }
```

### 3.4 Money helper

```ts
// apps/server/src/lib/money.ts
export const toMinor = (taka: number): number => Math.round(taka * 100);
export const toMajor = (cents: number): string => (cents / 100).toFixed(2);
export const estimateCents = (service: {
  baseFeeCents: number;
  hourlyRateCents: number;
  durationMinutes: number;
}): number =>
  Math.round(service.baseFeeCents +
    (service.hourlyRateCents * service.durationMinutes) / 60);
```

All prices sent to Stripe come from `estimateCents()` on the server. A client-supplied price is never trusted.

---

## 4. API contract

Base URL: `/api`. Every response is `ApiResult<T>`. Errors use proper HTTP codes: `400` validation, `401` no/invalid token, `403` wrong role, `404` missing, `409` conflict (illegal transition or taken slot), `500` unexpected.

### 4.1 Public

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/health` | DB ping + uptime, used by Render health check |
| GET | `/services` | `q`, `category`, `minPrice`, `maxPrice`, `sort`, `page`, `limit` |
| GET | `/services/:slug` | One active service |
| GET | `/stats` | Counts for landing page |

### 4.2 Auth

| Method | Path | Guard | Body / purpose |
| --- | --- | --- | --- |
| POST | `/auth/register` | public | `{ name, email, password, role: 'customer'|'technician', phone?, address? }` → JWT + user |
| POST | `/auth/login` | public | `{ email, password }` → JWT + user |
| GET | `/auth/me` | token | Current DB user |
| POST | `/auth/logout` | token | Returns `{ ok: true }`; client deletes token. **JWT stateless limitation** — document it. |

Password rule (Zod): min 8, at least one uppercase, one lowercase, one digit. Message surfaces on both client and server.

### 4.3 Customer

| Method | Path | Guard | Notes |
| --- | --- | --- | --- |
| POST | `/jobs` | customer | `{ serviceId, date, slot, address, phone, notes }` → `requested`, server computes price |
| GET | `/jobs/mine` | customer | Own jobs + status counts, paged |
| GET | `/jobs/:id` | customer/technician/admin | Owner-or-participant check |
| POST | `/jobs/:id/checkout` | customer, owns job | Returns Stripe Checkout `url` |
| POST | `/payments/verify` | customer | `{ sessionId }` → finalizes if paid |
| POST | `/jobs/:id/cancel` | customer, owns job | Only from `requested`; releases claim if assigned |

### 4.4 Technician

| Method | Path | Guard | Notes |
| --- | --- | --- | --- |
| GET | `/jobs/assigned` | technician | Own assigned/in_progress jobs |
| GET | `/schedule?from=&to=` | technician | Calendar data from assigned jobs |
| PATCH | `/jobs/:id/status` | technician, assigned | `{ status: 'in_progress'|'completed' }` |
| GET | `/analytics/technician` | technician | Completed count, earnings, monthly series |

### 4.5 Admin

| Method | Path | Guard | Notes |
| --- | --- | --- | --- |
| GET | `/jobs` | admin | Filters + pagination |
| PATCH | `/jobs/:id/assign` | admin | `{ technicianId, date, slot }` → creates slot claim |
| POST | `/jobs/sweep` | `x-cron-secret` | Cancels stale `requested` jobs older than 48h |
| GET/POST/PATCH/DELETE | `/services` and `/services/:id` | admin | Catalog moderation |
| GET | `/users` | admin | Paged users, role filter |
| PATCH | `/users/:id` | admin | `{ role?, active? }`; block self-demotion |
| GET | `/analytics/admin` | admin | Platform totals + monthly series |
| GET | `/audit?entity=&entityId=&page=` | admin | Audit trail |

### 4.6 Stripe webhook

`POST /payments/webhook` — no JWT, verified by `Stripe-Signature`. Events: `checkout.session.completed`, `checkout.session.expired`, `charge.refunded`. Always returns `200` for duplicates, `400` for bad signature, `500` so Stripe retries real errors.

### 4.7 Keep the doc honest

Every phase, update `docs/API.md` with what you actually built. YardClub's README advertised endpoints that didn't exist — don't repeat that. Your tests should be able to drive every endpoint listed here.

---

## 5. Environment setup (Phase 1 does this)

### 5.1 Root

```bash
mkdir -p /home/srabon/Projects/fielddesk
cd /home/srabon/Projects/fielddesk

cat > package.json <<'EOF'
{
  "name": "fielddesk",
  "private": true,
  "workspaces": ["apps/server", "apps/client"],
  "scripts": {
    "dev:server": "npm run dev -w apps/server",
    "dev:client": "npm run dev -w apps/client",
    "build": "npm run build -w apps/server && npm run build -w apps/client",
    "typecheck": "npm run typecheck -w apps/server && npm run typecheck -w apps/client",
    "test": "npm run test -w apps/server && npm run test -w apps/client",
    "seed": "npm run seed -w apps/server"
  },
  "engines": { "node": ">=20.19.0" }
}
EOF

cat > .gitignore <<'EOF'
node_modules/
dist/
.env
.env.*
!.env.example
coverage/
*.log
.DS_Store
.vercel/
EOF

git init
```

**Why server CommonJS and client ESM?** The server uses `module: CommonJS` so relative imports don't need `.js` suffixes at runtime — one less beginner trap. The client is ESM because Vite expects it. Both still use TypeScript strict mode.

### 5.2 Server package

```bash
mkdir -p apps/server/src/{lib,middleware,models,services,routes,types,scripts} apps/server/test
cat > apps/server/package.json <<'EOF'
{
  "name": "@fielddesk/server",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc -p tsconfig.json",
    "start": "node dist/server.js",
    "typecheck": "tsc --noEmit",
    "test": "node --import tsx --test test/*.test.ts",
    "seed": "tsx src/scripts/seed.ts"
  }
}
EOF

cat > apps/server/tsconfig.json <<'EOF'
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "CommonJS",
    "moduleResolution": "Node",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "sourceMap": true,
    "types": ["node"]
  },
  "include": ["src/**/*.ts"],
  "exclude": ["dist", "node_modules", "test"]
}
EOF

npm install express@5 mongoose@8 zod@3 cors dotenv jsonwebtoken bcryptjs stripe node-cron -w apps/server
npm install -D typescript@5 tsx @types/node @types/express@5 @types/cors @types/jsonwebtoken @types/bcryptjs supertest @types/supertest mongodb-memory-server -w apps/server
```

`apps/server/.env.example` (copy to `.env` locally, fill real values; never commit `.env`):

```dotenv
PORT=4000
CLIENT_URL=http://localhost:5173
CORS_ORIGINS=http://localhost:5173
MONGODB_URI=mongodb+srv://USER:PASSWORD@cluster.mongodb.net/fielddesk
JWT_SECRET=replace-with-a-long-random-string
JWT_EXPIRES_IN=1d
STRIPE_SECRET_KEY=sk_test_replace_me
STRIPE_WEBHOOK_SECRET=whsec_replace_me
CRON_SECRET=replace-with-a-long-random-string
CURRENCY=bdt
```

### 5.3 Client package

From the repo root:

```bash
npm create vite@latest apps/client -- --template react-ts
npm install react-router lucide-react recharts zod tailwindcss @tailwindcss/vite -w apps/client
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom -w apps/client
```

`apps/client/.env.example`:

```dotenv
VITE_API_URL=http://localhost:4000/api
```

Vite exposes only `VITE_*` variables to the browser. Restart the dev server after changing `.env`.

### 5.4 Atlas + Stripe accounts

1. **Atlas:** create free M0 cluster → Database Access user → Network Access `0.0.0.0/0` for the demo (note in README that production should restrict IPs) → copy connection string into server `.env`.
2. **Stripe:** switch to **Test mode** → copy test secret key → install [Stripe CLI](https://docs.stripe.com/stripe-cli) and run `stripe listen --forward-to localhost:4000/api/payments/webhook` → copy the printed `whsec_...` into `.env`.
3. Test card: `4242 4242 4242 4242`, any future expiry, any CVC.

---

## 6. TypeScript survival kit

Read this once. Come back when `tsc` yells.

```ts
// Status unions are your best friend — they make illegal states unrepresentable
type JobStatus = 'requested' | 'assigned' | 'in_progress' | 'completed' | 'cancelled';

// `satisfies` checks a map without widening its values
const JOB_TRANSITIONS = {
  requested: ['assigned', 'cancelled'],
  assigned: ['in_progress', 'cancelled'],
  in_progress: ['completed', 'cancelled'],
  completed: [],
  cancelled: [],
} as const satisfies Record<JobStatus, readonly JobStatus[]>;

// Zod at the boundary: parse unknown JSON into a typed value
const LoginSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});
type LoginInput = z.infer<typeof LoginSchema>;

// Express request augmentation — apps/server/src/types/express.d.ts
declare global {
  namespace Express {
    interface Request { user?: AuthUser }
  }
}
export {};
```

Rules:
- Never use `any`. Use `unknown` + Zod `parse` at HTTP boundaries.
- `Record<Status, X>` forces you to handle every status. Use it for transition maps and label maps.
- Type errors are design feedback, not obstacles. Read the whole error before changing code.
- Keep `noUncheckedIndexedAccess` **off** in this project (don't add it to tsconfig yet). It's useful later, but it will slow you down now.

---

## 7. Phase-by-phase build

Each phase: **Goal → Learn first → Do → Checkpoint → Commit**. Do not skip the checkpoint.

---

### Phase 0 — Research and pencil design

**Goal:** Know what you're building before touching code.

**Do:**
1. Read §1 and the sources in §13. Write the one-liner on the first page of `LEARNING_LOG.md`.
2. On paper, draw three things: the request lifecycle, the job state machine, and the slot-claim index.
3. Write down 10 things you *don't* understand yet (JWKS, webhooks, partial indexes, etc.). Cross them off as phases teach them.

**Checkpoint:** You can explain to a friend why "check availability then insert" can double-book, and why a unique index fixes it.

**Commit:** none yet. Paper counts.

---

### Phase 1 — Monorepo, TS config, env

**Goal:** Both apps scaffolded, secrets ignored, one root command set.

**Learn first:** [npm workspaces](https://docs.npmjs.com/cli/using-npm/workspaces), [Vite + React TS template](https://vite.dev/guide/), [Tailwind v4 Vite plugin](https://tailwindcss.com/docs/installation).

**Do:** Run §5.1–5.3. Add `apps/client/src/index.css`:

```css
@import "tailwindcss";
:root { color-scheme: light dark; }
```

Add the Vite plugin in `apps/client/vite.config.ts`:

```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  plugins: [react(), tailwindcss()],
  server: { port: 5173 },
});
```

Then `npm install` at the root, copy both `.env.example` files to `.env`, and confirm `git status` does **not** show `.env`.

**Checkpoint:** `npm run typecheck` (it will complain about missing files — that's expected now; by Phase 2 it must be clean). `git check-ignore -v apps/server/.env` prints a rule.

**Commit:** `chore: scaffold fielddesk monorepo with typed workspaces`

---

### Phase 2 — Express skeleton, env validation, errors

**Goal:** A server that fails loudly on bad config and returns predictable JSON.

**Learn first:** [Express 5 routing](https://expressjs.com/en/guide/routing.html), [Express error handling](https://expressjs.com/en/guide/error-handling.html), [HTTP status codes (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status).

**Do:**

`apps/server/src/env.ts`:

```ts
import { z } from 'zod';
import 'dotenv/config';

const Env = z.object({
  PORT: z.coerce.number().default(4000),
  CLIENT_URL: z.string().url(),
  MONGODB_URI: z.string().min(1),
  JWT_SECRET: z.string().min(32, 'JWT_SECRET must be at least 32 chars'),
  JWT_EXPIRES_IN: z.enum(['1h', '1d', '7d']).default('1d'),
  CORS_ORIGINS: z.string().optional(),
  STRIPE_SECRET_KEY: z.string().startsWith('sk_test_'),
  STRIPE_WEBHOOK_SECRET: z.string().startsWith('whsec_'),
  CRON_SECRET: z.string().min(16),
  CURRENCY: z.string().length(3).default('bdt'),
});

export const env = Env.parse(process.env);
```

`apps/server/src/lib/http.ts`:

```ts
import type { RequestHandler } from 'express';
import type { ApiResult } from '../types/domain';

export const ok = <T>(data: T): ApiResult<T> => ({ ok: true, data });
export const fail = (error: string, code?: string): ApiResult<never> =>
  ({ ok: false, error, code });

export const asyncHandler =
  (fn: (req: import('express').Request, res: import('express').Response) => Promise<void>): RequestHandler =>
  (req, res, next) => { fn(req, res).catch(next); };
```

`apps/server/src/db.ts`:

```ts
import mongoose from 'mongoose';
import { env } from './env';

export async function connectDB(): Promise<void> {
  if (mongoose.connection.readyState === 1) return;
  await mongoose.connect(env.MONGODB_URI, { serverSelectionTimeoutMS: 8000 });
}
```

`apps/server/src/app.ts` (order matters — webhook raw body goes before `express.json()`):

```ts
import express from 'express';
import cors from 'cors';
import { env } from './env';
import { connectDB } from './db';
import { fail } from './lib/http';

export function createApp() {
  const app = express();
  app.use(cors({
    origin: [env.CLIENT_URL, ...(env.CORS_ORIGINS?.split(',').map((s) => s.trim()) ?? [])],
    credentials: false,
  }));

  app.get('/api/health', async (_req, res) => {
    try {
      await connectDB();
      res.json({ ok: true, data: { status: 'up', uptime: process.uptime() } });
    } catch {
      res.status(503).json(fail('Database unavailable'));
    }
  });

  // Phase 8 adds: app.post('/api/payments/webhook', express.raw(...), handler)
  app.use(express.json({ limit: '1mb' }));
  app.use('/api', (_req, res) => res.status(404).json(fail('Not found')));
  app.use((err: Error, _req: express.Request, res: express.Response, _next: express.NextFunction) => {
    console.error(err);
    res.status(500).json(fail('Unexpected error'));
  });
  return app;
}
```

`apps/server/src/server.ts`: `createApp().listen(env.PORT, () => console.log('API :' + env.PORT));`

**Checkpoint:** `npm run dev:server`, then `curl localhost:4000/api/health` returns JSON with `"ok":true`. Remove `JWT_SECRET` from `.env` temporarily and confirm the server refuses to start with a Zod error, then restore it.

**Commit:** `feat(server): add validated config, health check, and JSON error envelope`

---

### Phase 3 — Models, indexes, seed

**Goal:** Schema and indexes exist before any route uses them.

**Learn first:** [Mongoose schemas](https://mongoosejs.com/docs/guide.html), [Mongoose validation](https://mongoosejs.com/docs/validation.html), [partial indexes](https://www.mongodb.com/docs/manual/core/index-partial/).

**Do:** Create all seven model files from §3.2. Two important details:

`SlotClaim.ts`:

```ts
const SlotClaimSchema = new Schema({
  technicianId: { type: Schema.Types.ObjectId, ref: 'User', required: true },
  date: { type: String, required: true },        // YYYY-MM-DD
  slot: { type: String, required: true },        // HH:MM
  jobId: { type: Schema.Types.ObjectId, ref: 'Job', required: true },
  status: { type: String, enum: ['held', 'released'], default: 'held' },
}, { timestamps: true });

SlotClaimSchema.index(
  { technicianId: 1, date: 1, slot: 1 },
  { unique: true, partialFilterExpression: { status: 'held' }, name: 'one_held_claim_per_slot' }
);
```

Every schema gets a JSON transform so the client sees `id`, never `_id` or `passwordHash`:

```ts
schema.set('toJSON', {
  transform: (_doc, ret: Record<string, unknown>) => {
    ret.id = String(ret._id);
    delete ret._id;
    delete ret.__v;
    delete ret.passwordHash;
    return ret;
  },
});
```

`apps/server/src/scripts/seed.ts`: connect, `deleteMany` on all collections, insert 3 users (`admin@fielddesk.test`, `tech@fielddesk.test`, `customer@fielddesk.test`, password `Demo@123`), 12 services, and print the accounts. Hash passwords with bcrypt (Phase 4 helper) — it's fine to write the hash helper now.

**Checkpoint:** `npm run seed` prints accounts. In mongosh or Atlas UI, `db.slotclaims.getIndexes()` shows `one_held_claim_per_slot` with a partial filter.

**Commit:** `feat(db): add Mongoose models, partial unique slot index, and seed script`

---

### Phase 4 — Auth: bcrypt, JWT, RBAC

**Goal:** Real registration/login with role checks on the server.

**Learn first:** [OWASP password storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), [jsonwebtoken README](https://github.com/auth0/node-jsonwebtoken), [Express middleware](https://expressjs.com/en/guide/using-middleware.html).

**Do:**

`apps/server/src/lib/auth.ts`:

```ts
import bcrypt from 'bcryptjs';
import jwt from 'jsonwebtoken';
import { env } from '../env';
import type { AuthUser } from '../types/domain';

export const hashPassword = (plain: string) => bcrypt.hash(plain, 12);
export const comparePassword = (plain: string, hash: string) => bcrypt.compare(plain, hash);

export const signToken = (user: AuthUser): string =>
  jwt.sign(
    { name: user.name, email: user.email, role: user.role }, // no role trust; DB wins later
    env.JWT_SECRET,
    { subject: user.id, expiresIn: env.JWT_EXPIRES_IN, issuer: 'fielddesk', audience: 'fielddesk-client' }
  );

export const verifyToken = (token: string) =>
  jwt.verify(token, env.JWT_SECRET, { issuer: 'fielddesk', audience: 'fielddesk-client' }) as
    { sub: string; name: string; email: string; role: string };
```

`apps/server/src/middleware/auth.ts`: extract `Bearer`, verify, then **load the user from MongoDB** and use `user.role` from the DB. Throw 401 for missing/invalid token, 403 for wrong role, 403 for inactive user.

`apps/server/src/routes/auth.ts`: Zod schemas for register/login, unique email handling (`E11000` → `409 'Email already registered'`), `GET /me`.

Mount `/api/auth/*` before protected routes.

**Checkpoint (curl):**

```bash
TOKEN=$(curl -s localhost:4000/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"customer@fielddesk.test","password":"Demo@123"}' \
  | node -pe 'JSON.parse(require("fs").readFileSync(0,"utf8")).data.token')
curl localhost:4000/api/auth/me -H "Authorization: Bearer $TOKEN"
```

Then test a technician token against an admin-only placeholder route: expect `403`, not `401`.

**Commit:** `feat(auth): add bcrypt, signed JWTs, DB-backed role guards`

---

### Phase 5 — Services catalog API

**Goal:** Public list/detail with server-side search, filter, sort, pagination.

**Learn first:** [Mongoose queries](https://mongoosejs.com/docs/queries.html), [MongoDB `$regex`](https://www.mongodb.com/docs/manual/reference/operator/query/regex/), [pagination patterns](https://www.mongodb.com/docs/manual/reference/method/cursor.skip/).

**Do:** `apps/server/src/routes/services.ts`:

- `GET /api/services`: build a `FilterQuery` from Zod-parsed query params. Escape regex special characters. Use `.skip((page-1)*limit).limit(limit).sort(sortMap[sort])`. Return `{ items, page, limit, total, pages }`.
- `GET /api/services/:slug`: only `active: true`, else 404.
- Admin CRUD in `routes/admin.ts` later; for now write `POST/PATCH/DELETE` handlers with `requireRole(['admin'])`.

**Checkpoint:** `curl 'localhost:4000/api/services?q=ac&category=Home%20Appliances&sort=price_asc&page=1&limit=6'` returns 6 or fewer items and a `pages` count. An unknown `sort` value falls back to `createdAt` instead of crashing.

**Commit:** `feat(services): add filtered catalog with server-side pagination`

---

### Phase 6 — Jobs API + state machine + audit log

**Goal:** Job creation, scoped lists, guarded transitions, audit trail.

**Learn first:** [MongoDB atomicity](https://www.mongodb.com/docs/manual/core/write-operations-atomicity/), [Mongoose `findOneAndUpdate`](https://mongoosejs.com/docs/api/model.html#model.Model.findOneAndUpdate), [optimistic concurrency idea](https://en.wikipedia.org/wiki/Optimistic_concurrency_control) (read the first two paragraphs only).

**Do:**

`apps/server/src/services/job-service.ts`:

```ts
import { JOB_TRANSITIONS, type JobStatus } from '../types/domain'; // your as const satisfies map

export async function transition(jobId: string, next: JobStatus, version: number) {
  const job = await Job.findById(jobId);
  if (!job) return { error: 'Job not found', status: 404 as const };
  const allowed = JOB_TRANSITIONS[job.status] as readonly JobStatus[];
  if (!allowed.includes(next)) {
    return { error: `Cannot go from ${job.status} to ${next}`, status: 409 as const };
  }
  // The version guard is the real protection: two simultaneous patches can't both win.
  const updated = await Job.findOneAndUpdate(
    { _id: jobId, version, status: job.status },
    { $set: { status: next }, $inc: { version: 1 } },
    { new: true }
  );
  if (!updated) return { error: 'Job changed while you were editing. Reload.', status: 409 as const };
  return { job: updated };
}
```

After every successful transition, write an `AuditLog` with actor id/role, `from`, `to`, and timestamp. Creation computes price server-side with `estimateCents()`.

`apps/server/src/routes/jobs.ts`: mount `/jobs/mine` and `/jobs/assigned` **before** `/jobs/:id` or Express will treat "mine" as an id.

**Checkpoint:** Try `PATCH` an in_progress job back to requested: `409` and no audit row. Two parallel `PATCH` calls with the same version: one `200`, one `409`.

**Commit:** `feat(jobs): add state machine with version guards and audit log`

---

### Phase 7 — Conflict-safe slot claim (the headline feature)

**Goal:** Prove the database rejects double-booking.

**Learn first:** [unique indexes](https://www.mongodb.com/docs/manual/core/index-unique/), [partial indexes](https://www.mongodb.com/docs/manual/core/index-partial/), [MongoDB error code 11000](https://www.mongodb.com/docs/manual/reference/error-codes/).

**Do:** `apps/server/src/services/slot-service.ts`:

```ts
export async function claimSlot(technicianId: string, date: string, slot: string, jobId: string) {
  assertValidDate(date);               // YYYY-MM-DD, not in the past
  assertAllowedSlot(slot);             // from lib/slots.ts config
  try {
    return await SlotClaim.create({ technicianId, date, slot, jobId, status: 'held' });
  } catch (err) {
    if (typeof err === 'object' && err !== null && 'code' in err && err.code === 11000) {
      return { conflict: true };
    }
    throw err;
  }
}

export async function releaseSlot(jobId: string) {
  await SlotClaim.updateMany({ jobId, status: 'held' }, { $set: { status: 'released' } });
}
```

Admin `PATCH /jobs/:id/assign` flow:
1. Validate technician exists, active, role `technician`.
2. `claimSlot()` → on conflict return `409 'Slot already taken'`.
3. `Job.findOneAndUpdate({ _id, status: 'requested', version }, { $set: { technicianId, date, slot, status: 'assigned' }, $inc: { version: 1 } })`.
4. If step 3 fails, `releaseSlot(jobId)` (rollback) and return `409`.
5. If reassigning a job that had an old claim, release the old claim *after* the new one succeeds.
6. Audit: `requested → assigned`.

Customer cancel of a `requested` job: transition + (if a claim somehow exists) release.

**Checkpoint:** Seed one technician and one job. Fire two `PATCH /assign` requests in parallel with the same technician/date/slot:

```bash
for i in 1 2; do
  curl -s -o /tmp/r$i.json -w '%{http_code}\n' -X PATCH localhost:4000/api/jobs/$JOB_ID/assign \
    -H "Authorization: Bearer $ADMIN_TOKEN" -H 'Content-Type: application/json' \
    -d "{\"technicianId\":\"$TECH_ID\",\"date\":\"2026-12-05\",\"slot\":\"10:00\",\"version\":0}" &
done; wait
cat /tmp/r1.json /tmp/r2.json
```

Expected: one `200`, one `409`. This is the single best interview story in the project — keep the output as a screenshot in the README.

**Commit:** `feat(slots): prevent double-booking with partial unique index and rollback`

---

### Phase 8 — Stripe test checkout + signed webhook (four small steps)

**Learn first:** [Checkout Sessions](https://docs.stripe.com/checkout/quickstart), [webhook signatures](https://docs.stripe.com/webhooks/signature), [idempotency](https://docs.stripe.com/api/idempotent_requests), [supported currencies](https://docs.stripe.com/currencies), [test cards](https://docs.stripe.com/testing).

**Step 8a — Session creation.** `POST /jobs/:id/checkout` (customer owns job, status `assigned`, invoice `unpaid`):

```ts
const invoice = await Invoice.findOne({ jobId, status: 'unpaid' });
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{
    quantity: 1,
    price_data: {
      currency: env.CURRENCY,                 // bdt
      unit_amount: invoice.amountCents,       // integer poisha
      product_data: { name: `FieldDesk ${service.name}` },
    },
  }],
  client_reference_id: String(jobId),
  metadata: { jobId: String(jobId), invoiceId: String(invoice._id) },
  success_url: `${env.CLIENT_URL}/jobs/${jobId}?payment=success`,
  cancel_url: `${env.CLIENT_URL}/jobs/${jobId}?payment=cancelled`,
}, { idempotencyKey: `fd-checkout-${invoice._id}-${invoice.updatedAt.getTime()}` });

await Invoice.updateOne({ _id: invoice._id, status: 'unpaid' }, {
  $set: { status: 'pending', stripeSessionId: session.id },
});
res.json(ok({ url: session.url }));
```

**Step 8b — Success fallback.** `POST /payments/verify` takes `sessionId`, retrieves it from Stripe, checks ownership via metadata, then calls the same `finalizePaid()` used by the webhook. Never trust the client's "I paid" flag.

**Step 8c — Raw-body webhook.** In `app.ts`, **before** `express.json()`:

```ts
app.post('/api/payments/webhook', express.raw({ type: 'application/json' }), webhookHandler);
```

Handler:

```ts
const event = stripe.webhooks.constructEvent(
  req.body as Buffer, req.headers['stripe-signature'] as string, env.STRIPE_WEBHOOK_SECRET
);
if (await ProcessedEvent.exists({ eventId: event.id })) {
  return res.json(ok({ received: true, duplicate: true }));
}
switch (event.type) {
  case 'checkout.session.completed': await finalizePaid(event.data.object); break;
  case 'checkout.session.expired':  await markFailed(event.data.object); break;
  case 'charge.refunded':           await markRefunded(event.data.object); break;
}
try {
  // Record only AFTER successful processing, so a failed run can be retried by Stripe.
  await ProcessedEvent.create({ eventId: event.id, type: event.type });
} catch (err) {
  if (isDuplicateKey(err)) return res.json(ok({ received: true, duplicate: true }));
  throw err;
}
res.json(ok({ received: true }));
```

Explain out loud: `express.json()` would turn the body into an object, so the signature (computed over the exact bytes) would fail. That's why this route is registered first. Also explain why the event id is inserted *after* processing: inserting it first would swallow Stripe retries when your handler fails halfway.

**Step 8d — Idempotent finalization.** In `payment-service.ts`:

```ts
await Invoice.findOneAndUpdate(
  { stripeSessionId: session.id, status: { $in: ['unpaid', 'pending'] } },
  { $set: { status: 'paid', stripePaymentIntentId: paymentIntentId, paidAt: new Date() } }
);
await Job.findOneAndUpdate(
  { _id: jobId, paymentStatus: { $nin: ['paid', 'refunded'] } },
  { $set: { paymentStatus: 'paid' } }
);
```

Check `session.amount_total === invoice.amountCents` and `session.currency === env.CURRENCY` before updating. On mismatch, write an audit entry and mark `failed` — don't silently accept.

**Checkpoint:** Start `stripe listen`, open the booking flow, pay with `4242…`, and confirm:
- one Invoice row with `status: 'paid'`
- one `checkout.session.completed` row in `processevents`
- re-delivering the same event via `stripe trigger` doesn't create a second row
- client shows "Paid" only after `/payments/verify` or webhook confirms

**Commit:** `feat(payments): add Stripe checkout, raw-body webhook, and idempotent finalize`

---

### Phase 9 — React client foundation

**Goal:** Typed API client, auth state, protected routes, layout.

**Learn first:** [React Router v7](https://reactrouter.com/start/library/installation) — in v7 import from `react-router`, **not** `react-router-dom`; [fetch (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API).

**Do:** `apps/client/src/lib/api.ts`:

```ts
import type { ApiResult } from '../types/api';

export class ApiError extends Error {
  constructor(message: string, readonly status: number) { super(message); }
}

export async function api<T>(path: string, options: RequestInit = {}): Promise<T> {
  const token = localStorage.getItem('fielddesk_token');
  const res = await fetch(`${import.meta.env.VITE_API_URL}${path}`, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      ...options.headers,
    },
  });
  const body = await res.json() as ApiResult<T>;
  if (!body.ok) throw new ApiError(body.error, res.status);
  return body.data;
}
```

`apps/client/src/lib/auth.tsx`: context with `{ user, token, login, register, logout, loading }`. On mount, if a token exists, call `/auth/me`; if it fails, clear token. This fixes YardClub's "reload on private route kicks me to login" bug.

`<RequireRole allow={['admin']}>`: while loading show a skeleton, then redirect to the user's own home or `/login?next=…`.

`apps/client/src/App.tsx`: `createBrowserRouter` with layouts for public, customer (`/app`), technician (`/tech`), admin (`/admin`).

**Checkpoint:** Log in as admin, hard-reload `/admin/jobs`, stay logged in. Log in as customer, visit `/admin/jobs`, get redirected to `/app/jobs`.

**Commit:** `feat(client): add typed API client, auth context, and role-guarded routes`

---

### Phase 10 — Public pages + booking flow

**Goal:** Landing, catalog, service detail, slot picker, job creation.

**Do:**
- `pages/public/Home.tsx`: hero, 4 stats from `/stats`, 6 services, "how it works", static testimonials.
- `pages/public/Services.tsx`: search/filter/sort/pagination driven by URL search params (like YardClub, but simpler).
- `pages/public/ServiceDetail.tsx`: price breakdown from `baseFeeCents`/`hourlyRateCents`, terms, "Request this service" → `/app/jobs/new?service=slug`.
- `components/jobs/SlotPicker.tsx`: date input + slot buttons from `lib/slots.ts` (same list as server), disabled in the past. Server still validates.
- `pages/customer/NewJob.tsx`: controlled form + Zod validation → `POST /jobs` → navigate to `/jobs/:id`.

**Checkpoint:** A guest clicking "Request" lands on login with `?next=`; after login they return to the form. Submitting shows the exact price the server calculated, not a client-calculated one.

**Commit:** `feat(client): add catalog, service detail, and slot-based job request`

---

### Phase 11 — Three dashboards

**Goal:** Every role has a useful workspace.

**Do:**
- **Customer:** `/app/jobs` table (reference, service, date/slot, status, payment status), `/jobs/:id` detail with audit timeline, cancel button for `requested`, "Pay now" for `assigned + unpaid`, profile edit.
- **Technician:** `/tech/schedule` grouped by date, `/tech/jobs` with "Start" / "Complete" buttons that send the current `version`, `/tech/earnings` summary.
- **Admin:** `/admin/jobs` with filters and an assign dialog (technician + date + slot), `/admin/users`, `/admin/services` CRUD, `/admin/audit`, `/admin/analytics`.

Build one small `components/ui/` set by hand (Button, Card, Badge, Table, Select, Modal, Skeleton, EmptyState). No shadcn generator — you want to understand every line.

**Checkpoint:** Admin assigns a job → technician sees it in `/tech/schedule` → technician starts and completes it → customer sees the timeline update with 4 audit entries. A stale "Complete" click (old version) returns a friendly "Job changed, reload" toast.

**Commit:** `feat(dashboard): add customer, technician, and admin workspaces`

---

### Phase 12 — Analytics with real aggregations

**Goal:** Replace YardClub's in-memory loops with MongoDB aggregations.

**Learn first:** [`$match`](https://www.mongodb.com/docs/manual/reference/operator/aggregation/match/), [`$group`](https://www.mongodb.com/docs/manual/reference/operator/aggregation/group/), [`$lookup`](https://www.mongodb.com/docs/manual/reference/operator/aggregation/lookup/), [`$addFields`](https://www.mongodb.com/docs/manual/reference/operator/aggregation/addFields/).

**Do:** In `services/analytics-service.ts`:

- Admin: total users by role, services active, jobs by status (`$group`), monthly completed jobs (`$group` on `$substr` of `createdAt`), net revenue from paid invoices (`$group` with `$sum`).
- Technician: same but with an initial `$match: { technicianId: ObjectId(userId) }`.

Return typed DTOs; render with Recharts `BarChart` and a status pie/donut. Add a date-range filter that changes the `$match`.

**Checkpoint:** Seed data shows 12 services, 3 users, and charts that match a manual `db.jobs.countDocuments()` check.

**Commit:** `feat(analytics): add role-scoped MongoDB aggregations and charts`

---

### Phase 13 — Tests

**Goal:** A green suite that proves the two hard things.

**Learn first:** [node:test](https://nodejs.org/api/test.html), [Supertest](https://github.com/ladjs/supertest), [mongodb-memory-server](https://github.com/nodkz/mongodb-memory-server).

**Do:** `apps/server/test/setup.ts`:

```ts
import { MongoMemoryServer } from 'mongodb-memory-server';
import mongoose from 'mongoose';
import { after, beforeEach } from 'node:test';

let mongod: MongoMemoryServer;

export async function startTestDb() {
  mongod = await MongoMemoryServer.create();
  await mongoose.connect(mongod.getUri('fielddesk_test'));
}
export async function clearDb() {
  for (const collection of Object.values(mongoose.connection.collections)) {
    await collection.deleteMany({});
  }
}
export async function stopTestDb() {
  await mongoose.disconnect();
  await mongod.stop();
}
```

Note: `createApp()` reads validated env at import time. In tests, set safe fake env values **before** importing the app (put them in a `test/.env.test` loaded first, or set `process.env` at the top of `setup.ts`). Keep Stripe calls mocked with a small fake in `test/mocks/stripe.ts` — tests must never hit the real API.

Required cases:
1. `auth.test.ts` — register, duplicate email 409, weak password 400, login, `/me` 401 without token, admin route 403 for customer.
2. `jobs.test.ts` — create computes server price; illegal transition 409 with no audit row; stale version 409.
3. `slots.test.ts` — **two parallel assigns, one 200 and one 409**; cancel releases the claim so a third assign succeeds.
4. `payments.test.ts` — webhook with bad signature 400; duplicate event id 200 with no second invoice; amount mismatch marks failed.

Client tests (Vitest): `RequireRole` redirect, `SlotPicker` disables past slots.

**Checkpoint:** `npm test` from the root is green on a clean machine (only `npm ci` before it).

**Commit:** `test: cover auth, transitions, slot race, and webhook idempotency`

---

### Phase 14 — CI

**Goal:** Every push proves the project still works.

**Do:** `.github/workflows/ci.yml`:

```yaml
name: ci
on: [push, pull_request]
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run typecheck
      - run: npm test
      - run: npm run build
```

Add a second workflow (or a job) with `schedule: cron: '0 5 * * *'` that `curl`s `https://YOUR-API/api/jobs/sweep` with `x-cron-secret` from GitHub Secrets. That's your cron job without a paid worker.

**Checkpoint:** Push to GitHub, open Actions, all four steps green. Fix anything red before deploying.

**Commit:** `ci: run typecheck, tests, and build on every push`

---

### Phase 15 — Deploy

**Goal:** Live links a recruiter can click cold.

**Do (in order):**
1. Create the Atlas cluster/user; put the real URI in Render env, not in git.
2. **Render API:** New → Web Service → repo root; Build `npm ci && npm run build -w apps/server`; Start `npm run start -w apps/server`; Node 24; Health Check `/api/health`. Set all server env vars with production `CLIENT_URL` (your Vercel URL, no trailing slash).
3. **Vercel client:** Import repo; Root Directory = repo root; Framework = Vite; Build `npm ci && npm run build -w apps/client`; Output `apps/client/dist`; env `VITE_API_URL=https://YOUR-API/api`.
4. **CORS:** server `CLIENT_URL` and `CORS_ORIGINS` must exactly equal the Vercel origin. No wildcard.
5. **Stripe webhook:** add endpoint `https://YOUR-API/api/payments/webhook` in test mode; subscribe to the three events; copy signing secret to Render env; redeploy.
6. **Seed production** with demo users (use strong passwords, put them only in README).

**Smoke test checklist (do all, in order):**
- [ ] `/api/health` returns 200 on Render
- [ ] Landing loads on Vercel with no console errors
- [ ] Register a throwaway user; log out; hard-reload a private route; still logged in
- [ ] Login as each demo role; each dashboard loads
- [ ] Admin assigns a slot; a second assign of the same slot returns 409 in UI
- [ ] Stripe test payment completes; invoice is paid; reload shows Paid
- [ ] Webhook event appears once in `auditlogs`/`processevents`
- [ ] Cold-start the API after 20 min idle and note the delay in README

**Commit:** `docs: add live URLs, demo accounts, and deployment notes`

---

## 8. README template (case study, not a list)

```markdown
# FieldDesk

> One line pitch.

## The problem
Small service companies lose jobs to double-booked technicians and scattered
status updates. FieldDesk gives dispatch, technicians, and customers one timeline.

[Live demo](https://...) · [API](https://...) · [Video walkthrough (2 min)](link)

## Features
- ...

## Architecture
(browser → Express → Mongoose → Atlas diagram)

## The two hard problems
1. **Double-booking:** read-then-write can race. We use a partial unique index on
   (technicianId, date, slot) where status = held, and a concurrency test proves
   one of two parallel claims loses with 409.
2. **Payments:** Stripe can deliver an event twice. We dedupe by event id and make
   finalization a guarded findOneAndUpdate, so the invoice is paid exactly once.

## Stack
React 19, Vite, TypeScript, React Router, Tailwind, Recharts, Express 5,
Mongoose, Zod, JWT + bcrypt, Stripe, node:test + Supertest, Vitest,
GitHub Actions, Vercel, Render, MongoDB Atlas.

## Run locally
npm ci
cp apps/server/.env.example apps/server/.env  # fill values
cp apps/client/.env.example apps/client/.env
npm run seed
npm run dev:server
npm run dev:client

## Demo accounts
admin@fielddesk.test / ******  (admin)
tech@fielddesk.test / ******   (technician)
customer@fielddesk.test / ****** (customer)

## Tests
npm test    # 16 server + 2 client tests

## Tradeoffs / limits
- JWT stored in localStorage: simple and explicit, not XSS-proof. A production
  upgrade would use httpOnly cookies + refresh rotation (documented, not built).
- Free Render web service sleeps after ~15 min idle; first request may take ~30s.
- No email verification, password reset, or live payouts by design.

## What I'd add next
...
```

Replace the `******` with your demo password. Do **not** put real secrets in the README (YardClub did; don't copy that).

---

## 9. Resume bullets (fill in your real numbers)

- Built a **full-stack TypeScript field-service platform** with three role workspaces, 30+ REST endpoints, server-side search/filter/pagination, and MongoDB aggregations for analytics.
- Prevented technician double-booking with a **partial unique index and atomic slot claims**; wrote a concurrency test proving exactly one of two parallel assignments succeeds (`409` for the loser).
- Implemented **Stripe test Checkout with raw-body webhook verification, event-ID deduplication, and guarded idempotent finalization**; payment state cannot be corrupted by repeated webhooks.
- Enforced a **job state machine with optimistic version guards** and an audit log of every transition; illegal transitions return `409` with no write.
- Added `node:test` + Supertest + Vitest coverage and **GitHub Actions CI** (typecheck, tests, build); deployed live on Vercel/Render with Atlas and documented demo accounts.

Do not claim numbers you didn't measure. Run `find apps -name '*.test.ts' | wc -l` and count endpoints from `docs/API.md`.

---

## 10. Interview prep — 20 questions to answer without looking

1. Why this project instead of another e-commerce clone?
2. Walk me through a request from button click to database write.
3. Why Vite + REST instead of Next.js server actions?
4. Why CommonJS on the server and ESM on the client?
5. What is bcrypt's cost factor and why 12?
6. Why load the user from MongoDB on every request instead of trusting the token role?
7. 401 vs 403 — give one example from your code.
8. Why is JWT in localStorage a tradeoff, not a best practice?
9. What does a partial unique index do that application code cannot?
10. Show the E11000 error and explain how you turn it into a 409.
11. What happens if the job update fails after the slot claim succeeds?
12. Why do you store money as integer poisha?
13. Why must the webhook route be registered before `express.json()`?
14. What does `constructEvent` actually verify?
15. Why dedupe Stripe event IDs if your state updates are guarded?
16. What is optimistic concurrency? Where is `version` used?
17. How would you add a Docker container? What would change?
18. How would you support 10x users? Name three bottlenecks and fixes.
19. Which test would you write first if a bug report came in tomorrow?
20. What did you deliberately leave out, and why?

Write short answers in the last section of `LEARNING_LOG.md`. Say "I didn't implement that" honestly when asked about stretch items.

---

## 11. Troubleshooting playbook

| Symptom | Likely cause | First check |
| --- | --- | --- |
| `E11000 duplicate key error` on assign | Another held claim owns the slot (this is success!) | Inspect `processevents`/`slotclaims`; return 409, don't crash |
| `401` on every protected route | Missing `Bearer` prefix, or token expired | Print token payload with `jwt.decode` locally |
| `403` for the right user | Token role stale; DB role changed | Reload user from DB in middleware |
| CORS blocked in browser | Origin mismatch or trailing slash | Compare `CLIENT_URL` with Vercel URL byte-for-byte |
| Stripe signature verification failed | Body parsed before webhook, or wrong `whsec_` | Confirm route order in `app.ts`; restart `stripe listen` |
| Stripe amount mismatch | Float/decimal or wrong minor unit | Log `session.amount_total` vs `invoice.amountCents` |
| `CastError` on ObjectId | Bad id from URL/body | Validate with Zod/ObjectId.isValid before query |
| Wrong date/slot after save | `new Date()` timezone shift | Store `YYYY-MM-DD` string + `HH:MM` string |
| `import.meta.env.VITE_API_URL` undefined | Variable lacks `VITE_` prefix or dev server not restarted | Check `.env` name and restart Vite |
| Render first request takes 30s | Free web service sleeps | Expected; document it in README |
| `npm ci` fails in CI | Lockfile not committed | Commit root `package-lock.json` |
| Tests wipe real data | Test URI not a memory server | Confirm `mongodb-memory-server` in `setup.ts` |

**Debugging rule:** read the first line of the error, find the file it names, reproduce with `curl` before changing code. Never "try random fixes".

---

## 12. Stretch goals (only when core is green)

1. Extract duplicated DTO types into `packages/shared` with npm workspaces.
2. Move JWT from localStorage to httpOnly cookies + CSRF token; document the threat model.
3. Admin refund endpoint with idempotency keys; handle `charge.refunded` accumulating amounts.
4. Email reminders via a scheduled GitHub Action + Resend/Nodemailer.
5. Docker Compose for local API + Mongo; document it.
6. Replace localStorage slot list with `GET /api/slots` so only one source of truth exists.

---

## 13. Sources used for the research

- [Nucamp — Top Full Stack Portfolio Projects for 2026](https://nucamp.co/blog/top-10-full-stack-portfolio-projects-for-2026-that-actually-get-you-hired) — portfolio packaging, depth over count, live demo + case-study README
- [Techavera — MERN Stack Project Ideas](https://techavera.com/blog/mern-stack-project-ideas-to-add-to-your-portfolio) — recruiter criteria: real backend logic, deployed, documented, explainable
- [Industry-Grade Projects](https://github.com/utkarsh-deployes/Industry-Grade-Projects) and its [Full Stack guide](https://github.com/utkarsh-deployes/Industry-Grade-Projects/blob/main/Projects/Full-Stack-Developer.md) — internal tools, workflow systems, system design signals
- [Bdjobs software job listings](https://www.bdjobs.com/) — current local signals: React/Next.js, TypeScript, Node/Express, REST, MongoDB/SQL, Git, deployment, testing
- Primary technical docs linked inside each phase (MDN, Express, MongoDB, Mongoose, React Router, Vite, Tailwind, Stripe, Node, npm)

---

### Last word

You are not trying to out-AI the AI-generated projects. You are trying to build a small system where **every rule is visible**: who can do what, which state is legal, why a second booking fails, why a repeated webhook doesn't double-charge. If you can explain those four things in an interview, this project has done its job.
