# FieldDesk API contract

Living document. Keep this in sync with `PROJECT_GUIDE.md` §4 and with the tests.
Mark a row `[x]` only when an endpoint exists **and** has a passing test.

Base URL local: `http://localhost:4000/api`
Base URL production: `https://YOUR-API/api`

Every response uses this envelope:

```ts
type ApiResult<T> =
  | { ok: true; data: T }
  | { ok: false; error: string; code?: string };
```

Status codes: `400` validation · `401` no/invalid token · `403` wrong role ·
`404` missing · `409` conflict (illegal transition, taken slot, duplicate email) ·
`500` unexpected.

## Progress

- [ ] Public: health, services, service detail, stats
- [ ] Auth: register, login, me, logout
- [ ] Customer: jobs, checkout, verify, cancel
- [ ] Technician: assigned, schedule, status, analytics
- [ ] Admin: jobs, assign, users, services, audit, analytics, sweep
- [ ] Payments: webhook

---

## Public

### GET `/health`

No auth. Pings MongoDB.

```json
{ "ok": true, "data": { "status": "up", "uptime": 12.4 } }
```

### GET `/services`

Query: `q`, `category`, `minPrice`, `maxPrice`, `sort`, `page`, `limit`.
Allowed `sort` values: `createdAt`, `price_asc`, `price_desc`. Unknown values fall back
to `createdAt`. Server escapes regex characters in `q`.

```json
{
  "ok": true,
  "data": {
    "items": [{ "id": "…", "slug": "ac-repair", "name": "AC Repair & Service", "baseFeeCents": 150000 }],
    "page": 1,
    "limit": 6,
    "total": 12,
    "pages": 2
  }
}
```

### GET `/services/:slug`

Returns one `active` service or `404`.

### GET `/stats`

Landing counters: active services, completed jobs, technicians, cities.

---

## Auth

### POST `/auth/register`

```json
{ "name": "Rahim", "email": "rahim@example.com", "password": "Demo@123", "role": "customer", "phone": "", "address": "" }
```

`role` must be `customer` or `technician`. Password: min 8, uppercase, lowercase,
digit. Duplicate email → `409`. Returns `{ token, user }`.

### POST `/auth/login`

```json
{ "email": "customer@fielddesk.test", "password": "Demo@123" }
```

Returns `{ token, user }`. Wrong credentials → `401` with a generic message.

### GET `/auth/me`

Header: `Authorization: Bearer <token>`. Returns the current DB user (`id`, `name`,
`email`, `role`). The role comes from MongoDB, not from the token.

### POST `/auth/logout`

Returns `{ ok: true }`. The client deletes the token. Stateless JWT limitation:
the old token stays valid until expiry — document this, do not pretend it is revoked.

---

## Customer

All routes require `role: customer` unless stated.

### POST `/jobs`

```json
{
  "serviceId": "…",
  "date": "2026-12-05",
  "slot": "10:00",
  "address": "Dhaka",
  "phone": "017…",
  "notes": "Please call before arriving"
}
```

Server computes `estimatedCents`; client price is ignored. Creates a job with
`status: 'requested'`, `paymentStatus: 'unpaid'`, `version: 0`, and a unique
`reference`. Validation error → `400`.

### GET `/jobs/mine`

Own jobs only, paged, with status counts.

### GET `/jobs/:id`

Allowed for the customer owner, the assigned technician, or an admin. Anyone else → `403`.

### POST `/jobs/:id/checkout`

Requires owns job + `status: 'assigned'` + invoice `unpaid`. Returns `{ url }` from
Stripe Checkout. Uses an idempotency key derived from invoice id + `updatedAt`.

### POST `/payments/verify`

```json
{ "sessionId": "cs_test_…" }
```

Retrieves the session from Stripe, checks `client_reference_id`/metadata ownership,
calls the same `finalizePaid()` as the webhook.

### POST `/jobs/:id/cancel`

Only from `requested` for customers. Releases a held slot claim if one exists.
Writes an audit row.

---

## Technician

### GET `/jobs/assigned`

Own assigned/in_progress jobs only.

### GET `/schedule?from=YYYY-MM-DD&to=YYYY-MM-DD`

Assigned jobs grouped by date for the calendar view.

### PATCH `/jobs/:id/status`

```json
{ "status": "in_progress", "version": 0 }
```

Allowed only for the assigned technician. Legal transitions:
`assigned → in_progress → completed`. Stale `version` → `409`.

### GET `/analytics/technician`

Completed count, net earnings from paid invoices, monthly completed series.

---

## Admin

### GET `/jobs`

Filters: `status`, `technicianId`, `q`, `page`, `limit`.

### PATCH `/jobs/:id/assign`

```json
{ "technicianId": "…", "date": "2026-12-05", "slot": "10:00", "version": 0 }
```

1. Validate technician is active and has role `technician`.
2. Create held `SlotClaim`. `E11000` → `409 { code: 'SLOT_TAKEN' }`.
3. Update job with `{ _id, status: 'requested', version }` guard.
4. On update failure, release the new claim and return `409`.
5. Write audit row `requested → assigned`.

### POST `/jobs/sweep`

Header: `x-cron-secret`. Cancels stale `requested` jobs older than 48h and releases
claims. Returns `{ cancelled }`.

### `/services` CRUD

`GET /services` (public list), `POST /services`, `PATCH /services/:id`,
`DELETE /services/:id` (admin only). Deleting a service used by a job should be
blocked with `409` or soft-deleted via `active: false` — choose one and document it.

### `/users`

`GET /users?page=&role=`; `PATCH /users/:id` with `{ role?, active? }`.
Self-demotion and self-deactivation → `409`.

### `/audit`

Filters: `entity`, `entityId`, `page`. Returns newest first.

### GET `/analytics/admin`

Platform totals, jobs by status, monthly completed jobs, net revenue from paid
invoices. Use aggregation pipelines, not `find().toArray()` loops.

---

## Payments webhook

### POST `/payments/webhook`

No JWT. Header: `Stripe-Signature`. Body must be the **raw** bytes, so this route is
registered before `express.json()`.

Events handled:

| Event | Action |
| --- | --- |
| `checkout.session.completed` | `finalizePaid()` — guarded invoice + job update |
| `checkout.session.expired` | mark invoice `failed`, job payment `failed` |
| `charge.refunded` | mark invoice `refunded` |

Flow:

1. `constructEvent(rawBody, signature, secret)` → `400` on bad signature.
2. If `ProcessedEvent.exists({ eventId })` → `200 { duplicate: true }`.
3. Process the event. Guarded updates make repeated processing harmless.
4. Insert `ProcessedEvent` **after** successful processing, so Stripe retries work
   when the handler fails halfway.
5. Unexpected error → `500` so Stripe retries.

`finalizePaid()` must verify `amount_total === invoice.amountCents` and
`currency === 'bdt'` before writing. Mismatch → mark `failed` + audit row.

---

## Error examples

```json
{ "ok": false, "error": "Slot already taken", "code": "SLOT_TAKEN" }
```

```json
{ "ok": false, "error": "Cannot go from completed to requested" }
```

```json
{ "ok": false, "error": "Invalid token or session", "code": "UNAUTHORIZED" }
```

If you change an endpoint here, change the guide, the client call, and the test in
the same commit. Documentation drift is a bug.
