# FieldDesk — learning log

This file is yours. Write in it by hand, every day, even when the day was bad.
Three to six lines is enough. If you cannot explain what you typed, do not commit yet.

## The pitch (write it from memory)

> FieldDesk is ...

Say it out loud once a week. If a word feels fuzzy, that word is today's research task.

## Ten things I do not understand yet

Cross them off only after you can explain them to an empty room.

- [ ] Why "check availability, then insert" can double-book
- [ ] What a partial unique index actually stores
- [ ] Why bcrypt needs a cost factor
- [ ] What a JWT contains and what it does *not* prove
- [ ] The difference between 401 and 403 in my own code
- [ ] What optimistic concurrency / `version` protects against
- [ ] Why a Stripe webhook needs the raw request body
- [ ] Why Stripe event IDs must be deduplicated
- [ ] What a MongoDB `$group` stage does
- [ ] Why a free Render web service is slow on first request

Add your own below as they appear:

- [ ]

## Daily log

| Date | Phase | What I typed today | What broke | What I learned | Commit hash |
| --- | --- | --- | --- | --- | --- |
|  | 0 |  |  |  |  |

Copy that row for each day. Example of a good entry:

> "Phase 7 — Two parallel assigns returned 200 and 409. I thought the index was
> on `jobId`, but it is on `(technicianId, date, slot)` where status is `held`.
> Reading `getIndexes()` fixed it. Commit `a1b2c3d`."

## AI / documentation lookup log

Rule from the guide: **15 minutes yourself first** — read the error, open the named
file, reproduce with `curl`, then search official docs. Only then ask AI, and only
as a docs/error explainer. Never ask it to write a phase.

| Date | Problem | What I tried first | Doc / AI query | What I changed | Could I explain it after? |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  | yes / no |

## Phase checkpoints

Mark `done` only when the guide's checkpoint passes and you have committed.

| Phase | Name | Date done | Commit | One thing I learned |
| --- | --- | --- | --- | --- |
| 0 | Research and pencil design |  |  |  |
| 1 | Monorepo, TS config, env |  |  |  |
| 2 | Express skeleton, env validation, errors |  |  |  |
| 3 | Models, indexes, seed |  |  |  |
| 4 | Auth: bcrypt, JWT, RBAC |  |  |  |
| 5 | Services catalog API |  |  |  |
| 6 | Jobs API + state machine + audit |  |  |  |
| 7 | Conflict-safe slot claim |  |  |  |
| 8a | Stripe checkout session |  |  |  |
| 8b | Success fallback |  |  |  |
| 8c | Raw-body webhook |  |  |  |
| 8d | Idempotent finalization |  |  |  |
| 9 | React client foundation |  |  |  |
| 10 | Public pages + booking flow |  |  |  |
| 11 | Three dashboards |  |  |  |
| 12 | Analytics with aggregations |  |  |  |
| 13 | Tests |  |  |  |
| 14 | CI |  |  |  |
| 15 | Deploy |  |  |  |

## Mistakes worth remembering

Write the mistake, the symptom, and the fix. These become interview stories.

1. 
2. 
3. 

## Interview answers

Answer these in one or two sentences each, without looking at the code. Use the
questions in `PROJECT_GUIDE.md` §10. Fill this in during the last phase.

1. Why this project instead of another e-commerce clone?
2. Walk me through a request from button click to database write.
3. Why Vite + REST instead of Next.js server actions?
4. Why CommonJS on the server and ESM on the client?
5. What is bcrypt's cost factor and why 12?
6. Why load the user from MongoDB on every request instead of trusting the token role?
7. Give me a 401 example and a 403 example from your code.
8. Why is JWT in localStorage a tradeoff, not a best practice?
9. What does a partial unique index do that application code cannot?
10. Show the E11000 error and explain how you turn it into a 409.
11. What happens if the job update fails after the slot claim succeeds?
12. Why do you store money as integer poisha?
13. Why must the webhook route be registered before `express.json()`?
14. What does `constructEvent` actually verify?
15. Why dedupe Stripe event IDs if your state updates are guarded?
16. What is optimistic concurrency? Where is `version` used?
17. Which bottleneck would you fix first at 10x users?
18. What did you deliberately leave out, and why?

## Last word

> The goal is not a bigger app. It is a small system where every rule is visible.
