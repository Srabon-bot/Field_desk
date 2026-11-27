# FieldDesk build pack

A guided MERN + TypeScript project for learning the basics properly and ending up
with a resume-ready, deployed full-stack app.

## Start here

1. **`PROJECT_GUIDE.md`** — the full build order, phase by phase. Read §0 before code.
2. **`LEARNING_LOG.md`** — write in it daily: what you typed, what broke, what you learned.
3. **`docs/API.md`** — the API contract. Keep it in sync with every endpoint you build.

## What is not here

There is no scaffolded app on purpose. Phases 1–15 of the guide tell you exactly
which files to create, in which order, with type-it-yourself code skeletons.
Creating the folders yourself is part of the learning.

## The core idea

Customers request a service visit. Admins assign a technician to an exact date and
time slot. A MongoDB partial unique index makes double-booking impossible, a state
machine makes illegal status changes impossible, and a signed Stripe webhook makes
double-charging impossible. Three dashboards make the whole thing usable.

Build it slowly. Commit often. Explain everything.
