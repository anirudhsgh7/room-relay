<div align="center">

# RoomRelay

**Book a room. Unlock access. Keep trust.**

[![Next.js](https://img.shields.io/badge/Next.js-16.4.3-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.3.1-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9.3-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.3.3-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Postgres](https://img.shields.io/badge/Postgres-Neon-4169E1?logo=postgresql&logoColor=white)](https://neon.tech/)
[![Tests](https://img.shields.io/badge/tests-205_passing-2E7D32?logo=vitest&logoColor=white)](#testing)
[![Prototype](https://img.shields.io/badge/status-prototype-C9A227)](#security-and-limitations)
[![Live demo](https://img.shields.io/badge/live_demo-room--relay.vercel.app-0F766E?logo=vercel&logoColor=white)](https://room-relay.vercel.app)

![RoomRelay homepage](docs/screenshots/homepage.png)

*The public landing page at `/`, captured from the seeded demo. Drop the file at `docs/screenshots/homepage.png` (1440 × 960).*

</div>

> [!WARNING]
> **RoomRelay is a prototype, not a production access-control system.** All accounts and credentials in this repository are public demo fixtures. Access checks are software simulations: no NFC reader, relay, lock, or physical door is connected, and an `ALLOW` result never represents a real unlock. A pending request is not permission to enter.

<details>
<summary><strong>Contents</strong></summary>

- [Overview](#overview)
- [Visual identity](#visual-identity)
- [How it works](#how-it-works)
- [Feature tour](#feature-tour)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Data model and invariants](#data-model-and-invariants)
- [Getting started](#getting-started)
- [Demo accounts](#demo-accounts)
- [Usage](#usage)
- [HTTP API](#http-api)
- [Testing](#testing)
- [Deployment](#deployment)
- [Security and limitations](#security-and-limitations)
- [Repository notes](#repository-notes)
- [Troubleshooting](#troubleshooting)
- [License](#license)

</details>

## Overview

RoomRelay is a university room-booking and access-management prototype that treats the whole room lifecycle as one connected workflow: discovering a free room, submitting a request, reviewing it fairly, issuing time-bound (simulated) access, checking out, reporting an issue, and keeping an accountable history of every step.

It is built for students and club leads, room managers, and administrators — and as a reference implementation for developers who want to see a policy-heavy workflow modelled with Next.js, server-side authorization, Postgres transactions, and database-enforced invariants.

| Who | What they get |
| --- | --- |
| **Students and club leads** | Discover rooms by time, capacity, building, and facilities; submit a request; follow its status; cancel; check in/out; report a condition issue. |
| **Room managers** | A queue scoped to assigned rooms, eligibility and allocation context, reasoned decisions, waitlist settlement, closures, opening hours, and booking rules. |
| **Administrators** | Institution-wide review, room creation and manager assignment, impact previews before destructive changes, incident resolution, and campus-wide access history. |
| **Developers and reviewers** | A realistic, policy-driven workflow with explicit trust boundaries, append-only history, and 205 tests across 23 files. |

### Design choices that shape the product

- **Pending is not permission.** A request is deliberately not a booking. Only a manager decision makes it approved, and only the access service can move it to `checked_in`.
- **Demo-first authentication.** Public fixture accounts sign in with server-verified passwords; the session is an HTTP-only JWT cookie, and role/account status is re-read from Postgres on every protected request.
- **Published rules, not hidden judgement.** Every room uses one of three allocation rules, and the same plain-language rule is shown to requesters, managers, and administrators.
- **Access is a policy decision.** Credential ownership, active state, room state, booking state, and the exact half-open time window are rechecked on every attempt.
- **History is evidence.** Access events, audit events, and condition reports are append-only. Resolved incidents and removed closures are immutable.
- **Campus time is explicit.** Dates and times are stored as UTC and converted with `@js-temporal/polyfill`; DST gaps and folds are rejected rather than silently shifted.
- **The assistant is grounded and read-only.** “Ask RoomRelay” answers from live data and published policy. It never writes data, never approves anything, and does not call an external AI model.

## Visual identity

The interface is a custom campus-operations system built on Tailwind CSS v4. The palette and type scale live in `app/globals.css` as `@theme` variables — there is no separate `tailwind.config` file.

| Element | Value | Where it appears |
| --- | --- | --- |
| **Ink** | `#061521` · `#0A1D2D` · `#102B3F` | Sidebar, headings, dark panels, primary text |
| **Brand teal** | `#5EEAD4` · `#2DD4BF` · `#14B8A6` | Primary actions, focus rings, logo strokes |
| **Deep teal** | `#0F9185` · `#0F766E` | Links, eyebrow text, interactive accents |
| **Sand** | `#FBFAF6` · `#F4F1E8` · `#E8E3D5` | Page background, cards, borders, quiet surfaces |
| **Flag amber** | `#A9681C` on `#FDF4E3` | Pending review, attention, requirements to check |
| **Flag red** | `#A63F32` on `#FCEDED` | Declined, denied, problems, destructive actions |
| **Flag green** | `#28705D` on `#EDF8F3` | Approved, allowed, success states |
| **Display type** | Iowan Old Style · Palatino · Georgia | Page titles and editorial headings |
| **UI type** | Avenir Next · Segoe UI · system sans | Body copy, forms, navigation, tables |
| **Mono type** | SFMono-Regular · Consolas | Room codes, booking references, technical labels |
| **Mark** | Arched doorway / room outline | `app/icon.svg` favicon, `BrandMark`, `Wordmark` |

> [!TIP]
> The brand mark is a doorway drawn with two arches and a floor line in brand teal on ink. The same motif appears in the favicon and the wordmark used in the public header and workspace sidebar.

## How it works

### The lifecycle at a glance

| # | Stage | What happens | Main entry points |
| --- | --- | --- | --- |
| 1 | **Discover** | Active rooms are filtered by date/time, capacity, building, and facilities. Availability reflects hours, closures, and confirmed bookings. | `/app/rooms`, `/app/rooms/[code]` |
| 2 | **Request** | A student submits a server-validated request. It becomes `pending`, or `waitlisted` when it joins a conflict waitlist. | `/app/rooms/[code]/request` |
| 3 | **Review** | The assigned manager or an admin approves or declines with a reason. Eligibility, allocation order, closures, and conflicts are rechecked. | `/app/manager/queue`, `/app/manager/requests/[id]` |
| 4 | **Settle** | Approving one request moves conflicting pending requests to the waitlist (or declines them when no waitlist exists), with notifications and positions. | `settleConflictsAfterApproval` |
| 5 | **Access** | The requester runs a simulated tap. The server checks the credential, room, booking state, and exact `[start_at, end_at)` window. | `/app/access`, `POST /api/access/check` |
| 6 | **Check out** | The requester records the room condition. A clean checkout completes; an issue opens an incident. | `/app/bookings/[id]` |
| 7 | **Resolve** | A manager reviews the incident; an administrator records the final resolution. The booking completes when no unresolved incidents remain. | `/app/incidents`, `/app/incidents/[id]` |
| 8 | **Audit** | Access events, audit events, condition reports, and the lifecycle timeline preserve what happened and who decided it. | `/app/access/history`, `/app/bookings/[id]` |

### Request pipeline

1. **Validate input** with Zod: room code, local date and times, purpose, group, attendance, acknowledgement, and an idempotency UUID.
2. **Build the interval** with Temporal in the campus timezone. Cross-midnight requests, end-before-start, and DST transitions are rejected with safe messages.
3. **Re-resolve the actor** from the database; only active student accounts can submit.
4. **Load the room and policy** and check capacity, slot boundaries, maximum duration, minimum notice, and maximum advance days.
5. **Check the schedule**: opening hours, active closures, confirmed-booking conflicts (including the changeover buffer), duplicate pending requests, and the per-person active-request quota.
6. **Write atomically**: insert the `pending` or `waitlisted` booking, append the audit event, and notify the room manager when the request is `pending`.
7. **Make retries safe**: the requester-scoped submission key is unique. Reusing it with the same payload returns the original receipt; reusing it with a different payload is rejected.

### Decision pipeline

1. **Re-resolve the reviewer** and confirm they are an active manager assigned to the room, or an admin.
2. **Check the request state**: only `pending` requests can be approved; a `waitlisted` request can only be declined.
3. **Recheck current room policy**: room active, requests enabled, start in the future, duration/slot limits, capacity, and opening hours.
4. **Check eligibility**: outstanding required checks must be verified, or explicitly overridden for this booking with a reason of at least 20 characters.
5. **Check allocation standing**: requests ahead under the room’s published rule must be approved first, or the manager records an allocation exception of at least 20 characters.
6. **Recheck closures and confirmed conflicts** inside the transaction.
7. **Update optimistically** with `WHERE id = ? AND status = 'pending'`, then append the decision audit event and notify the requester.
8. **Settle conflicts**: conflicting pending requests move to the waitlist or are declined with a reason. Waitlist positions are computed after the moves, and promotion after a cancellation returns requests to human review — never automatic approval.

### Access engine

1. **Verify the request**: browser origin, session cookie, JSON body, and a UUID event nonce.
2. **Reject replays** by checking the nonce (`correlation_id`) and the request hash; a mismatched replay is a `409`.
3. **Resolve the fresh actor**, load the room, apply the per-actor rate limit, and load the credential.
4. **Fail closed**: unknown credential, unowned credential, revoked credential, inactive room, no approved booking, or an attempt outside the booking window all produce a `DENY` with a distinct reason code.
5. **Record the decision** as an `access_events` row plus an `audit_events` row in the same transaction. The one exception is an unknown room ID, which is denied before an event can reference a room row.
6. **Check in on the first valid tap**: an `approved` booking becomes `checked_in`; the access event and audit row are appended atomically. There is no hardware call.

## Feature tour

### Discovery and requests

- Active room catalog with URL-backed filters for date and time, minimum capacity, building, and facilities.
- Room detail pages with opening hours, facilities, policy summary, eligibility requirements, planned closures, and the room’s published allocation rule.
- Server-validated request forms with room hours, slot boundaries, capacity, notice, advance, duration, conflict, duplicate, and quota checks.
- Requester-scoped idempotency keys, safe alternative times, and a clear “this is not approved access” acknowledgement.
- Requester-only “My bookings” list and request receipt with decision reason, cancellation reason, eligibility warnings, and lifecycle history.

### Decisions, fairness, and waitlists

- Manager queue scoped to assigned rooms; administrators see the whole institution.
- Filters for status, room, date, eligibility review, and conflict state.
- Request detail with requester context, room policy, current eligibility, overlapping requests, allocation standing, and audit history.
- Reasoned approval or rejection; decision reasons are requester-visible and stored atomically with an audit event.
- Per-booking eligibility overrides with a recorded reason. The override does not change the requester’s profile eligibility.
- Three published allocation rules:
  - **First come, first served** — earliest request wins.
  - **Best use of space** — the largest expected group wins.
  - **Fair share** — the requester with the fewest confirmed minutes in that room over the last 30 days, including time already booked ahead, wins.
- Under every rule, requests that already meet the room requirements rank first; ties break on submission time and then a stable reference.
- Approving out of order requires a recorded allocation exception.
- Approving one request settles conflicting pending requests into the waitlist or declines them when the room keeps no waitlist.
- Cancelling or checking out early releases the time and promotes eligible waitlisted requests back to manager review. Promotion is never automatic approval.

### Access and the booking lifecycle

- Simulated access-check page for the requester’s own credentials and an active room.
- Every attempt is evaluated against the persisted account status; credential ownership, active state, and revocation; room active state; the requester’s own approved or checked-in booking; and the exact half-open booking window `[start_at, end_at)`.
- Safe denial reason codes such as `CREDENTIAL_REVOKED`, `BOOKING_NOT_APPROVED`, `OUTSIDE_BOOKING_WINDOW`, `ROOM_INACTIVE`, and `RATE_LIMITED`.
- Requester-scoped nonces plus a request hash for replay protection.
- Access events and audit records appended in the same transaction. The first valid check changes `approved` to `checked_in`.
- Role-scoped access history: students see their own attempts, managers see assigned rooms, administrators see the institution-wide log.
- Requester check-out with a required condition report:
  - **Left as found** completes the booking.
  - **Issue found** opens an incident and moves the booking to `incident`.
- Incident workflow: manager review and administrator final resolution. A booking completes only when every linked incident is resolved.
- Connected lifecycle timeline merging request, decision, access, condition, incident review, resolution, and completion events.

### Room operations

- Administrators can add rooms, edit room details, assign managers, open or close a room, set weekly hours, add closures, and configure booking rules.
- A room’s assigned manager can edit its hours, closures, and booking rules, but not its core details or manager assignment.
- Impact previews before destructive changes:
  - Closing a room or adding a closure shows affected bookings first.
  - Bookings in use are never interrupted.
  - Reducing capacity warns about upcoming bookings above the new capacity.
  - Raising the changeover buffer is refused when it would make existing approved bookings collide.
- Closures are removed, not deleted, and every closure action is audited.
- Notifications for request submission, decisions, cancellations, waitlist moves, incident updates, room assignments, reminders, and overdue check-outs.
- Reminders are generated on workspace page loads (at most once a minute per server process) or by `npm run reminders`.
- Role-aware home pages and navigation with scoped badge counts.

### Assistant

“Ask RoomRelay” is a deterministic, read-only assistant. It can:

- find free rooms from plain-language requests such as “a room for 10 tomorrow 2–4pm with a projector”;
- check one named room at a specific time;
- explain eligibility, closures, cancellation, check-in, check-out, waitlists, and allocation rules;
- summarise the signed-in person’s bookings and waitlist positions;
- summarise what needs attention for a manager or administrator.

It never writes data, never makes an approval or access decision, and links to the real forms instead.

### Implemented vs. planned

| Capability | Status |
| --- | --- |
| Room discovery, filters, detail, and published rules | ✅ Implemented |
| Pending requests, validation, idempotency, and safe alternatives | ✅ Implemented |
| Manager/admin queue and reasoned decisions | ✅ Implemented |
| Eligibility overrides and allocation exceptions | ✅ Implemented |
| Waitlists, promotion after cancellation, and notifications | ✅ Implemented |
| Simulated access checks and role-scoped access history | ✅ Implemented |
| Requester check-out, condition reports, and incident workflow | ✅ Implemented |
| Lifecycle timeline and audit history | ✅ Implemented |
| Room administration, hours, closures, and booking rules | ✅ Implemented |
| In-app notifications and reminder sweep | ✅ Implemented |
| Deterministic read-only assistant | ✅ Implemented |
| Postgres/Neon, Vercel configuration, Docker, CI, and tests | ✅ Implemented |
| Email, SMS, push delivery, or calendar export | — Not implemented |
| Photo upload or object storage | — Not implemented |
| Analytics, payments, or trust scores | — Not implemented |
| Automatic no-show classification, penalties, or sanctions | — Not implemented |
| Manager/admin check-out on behalf of a requester | — Not implemented |
| Appeals or AI-generated incident findings | — Not implemented |
| Physical NFC/QR reader, relay, lock, or door actuation | — Not implemented |
| Offline access or production anti-cloning hardware protocols | — Not implemented |
| Admin credential-binding/revocation UI or full user administration | — Not implemented |
| “Request changes” workflow or automatic approval from a waitlist | — Not implemented |
| External AI model | — Not implemented (the assistant is deterministic) |

## Screenshots

All screenshots are 1440 × 960 PNGs captured from a production build against the seeded demo database. The public homepage is shown at the top of this README; the screens below cover the signed-in workflow. They live in `docs/screenshots/` and are linked with relative Markdown paths.

| Student dashboard | Room discovery |
| --- | --- |
| ![Student dashboard](docs/screenshots/student-dashboard.png) | ![Room discovery](docs/screenshots/room-discovery.png) |
| **Role-aware home.** The next action, upcoming bookings, status chips, and a scoped notification count. | **Find a room.** URL-backed filters, “Free” availability at a specific time, capacity, facilities, and requirement state. |

| Request form | Booking detail |
| --- | --- |
| ![Request form](docs/screenshots/request-form.png) | ![Booking detail](docs/screenshots/booking-detail.png) |
| **Create a request.** Campus-local time, policy summary, eligibility warnings, and the published allocation rule. | **Requester receipt.** Status, decision reason, eligibility warnings, cancellation, check-out, and lifecycle history. |

| Manager queue | Manager decision |
| --- | --- |
| ![Manager queue](docs/screenshots/manager-queue.png) | ![Manager decision](docs/screenshots/manager-decision.png) |
| **Scoped review queue.** Only assigned rooms; requirements and competition are visible before opening a request. | **Decision workspace.** Requester context, room policy, outstanding requirements, allocation standing, and history. |

| Rooms and rules | Simulated access |
| --- | --- |
| ![Rooms and rules](docs/screenshots/admin-rooms.png) | ![Simulated access check](docs/screenshots/access-check.png) |
| **Room operations.** Institution-wide portfolio with review, waitlist, and booked counts plus room status. | **Check in.** Own credential, active room, exact booking window, and an explicit “no real door” disclaimer. |

### Incident review

![Incident review](docs/screenshots/incident-review.png)

*Reported issues are observations, not automatic findings of fault. A manager records a recommendation; an administrator records the final operational resolution.*

### Where to save screenshots

```text
docs/
└── screenshots/
    ├── homepage.png
    ├── student-dashboard.png
    ├── room-discovery.png
    ├── request-form.png
    ├── booking-detail.png
    ├── manager-queue.png
    ├── manager-decision.png
    ├── admin-rooms.png
    ├── access-check.png
    └── incident-review.png
```

To refresh them, run the app against the seeded demo, sign in with the demo accounts, and replace the files with the same names. Link a new image from the README with:

```markdown
![Short description](docs/screenshots/your-image.png)
```

> [!NOTE]
> `docs/screenshots/` is repository documentation, not an app asset directory. Next.js does not serve these files. If an image needs to appear inside the running app, place it under `public/` instead.

## Architecture

RoomRelay is a server-rendered Next.js application with a small number of route handlers and a server-only Postgres data layer. Most mutations use Server Actions rather than a public REST API.

```text
┌───────────────────────────────────────────────────────────────┐
│ Browser                                                       │
│ Server-rendered pages · client forms · “Ask RoomRelay” panel  │
└───────────────┬───────────────────────────────┬───────────────┘
                │ HTML / Server Actions         │ fetch JSON
                ▼                               ▼
┌───────────────────────────────────────────────────────────────┐
│ Next.js 16 — Node.js runtime                                  │
│  app/app/** protected pages → requireCurrentProfile()         │
│  Server Actions → Zod + fresh actor + domain service          │
│  POST /api/access/check · GET /api/health                     │
└───────────────┬───────────────────────────────────────────────┘
                │
                ▼
┌───────────────────────────────────────────────────────────────┐
│ lib/** domain layer                                           │
│ auth · authorization · bookings · allocation · rooms · access │
│ incidents · admin · notifications · assistant · campus time   │
└───────────────┬───────────────────────────────────────────────┘
                │ parameterized SQL · transactions
                ▼
┌───────────────────────────────────────────────────────────────┐
│ Postgres (Neon)                                               │
│ profiles · rooms · bookings · access · audit · incidents      │
│ indexes · triggers · append-only history                      │
└───────────────────────────────────────────────────────────────┘
```

### Trust boundaries

- **Postgres is server-only.** There is no browser-facing database client or public query API. All reads go through narrow server-side query functions.
- **The client is untrusted.** Role, status, requester, booking status, timestamps, decision fields, and access results are resolved or set on the server.
- **Every protected page and handler re-resolves the actor.** Protected pages use `requireCurrentProfile()`; the access route and Server Actions re-check authentication themselves.
- **Manager scope is per assigned room.** Admin scope is explicitly institution-wide. Room ownership is re-read from the database, not taken from a form.
- **Core booking, access, and incident mutations run in transactions.** The state change, audit event, and related notification commit together.
- **Postgres triggers are defense in depth.** They enforce allowed booking transitions, decision/cancellation metadata, confirmed-booking overlap, blackout approvals, incident transitions, immutability, and append-only history.
- **Access checks fail closed.** The service never grants access when it cannot verify the credential, room, booking, and time window.

### Routes

| Route | Purpose | Access |
| --- | --- | --- |
| `/` | Public landing page | Anonymous |
| `/login` | Demo sign-in | Anonymous |
| `/app` | Role-aware home | Authenticated |
| `/app/rooms` | Room discovery and filters | Authenticated |
| `/app/rooms/[code]` | Room detail and published rules | Authenticated |
| `/app/rooms/[code]/request` | Booking request form | Students |
| `/app/bookings` | Requester’s requests and bookings | Students |
| `/app/bookings/[id]` | Requester receipt, cancellation, check-out, timeline | Requester |
| `/app/manager/queue` | Room-scoped or institution-wide review queue | Managers/admins |
| `/app/manager/requests/[id]` | Request detail and decision workspace | Managers/admins |
| `/app/access` | Simulated access-check page | Authenticated |
| `/app/access/history` | Role-scoped access history | Authenticated |
| `/app/incidents` | Incident queue | Managers/admins |
| `/app/incidents/[id]` | Manager review and admin resolution | Managers/admins |
| `/app/admin/rooms` | Room portfolio and administration entry | Managers/admins |
| `/app/admin/rooms/new` | Add a room | Admins |
| `/app/admin/rooms/[id]` | Room details, hours, closures, rules | Managers/admins |
| `/app/notifications` | In-app inbox | Authenticated |
| `GET /api/health` | Public health/readiness | Anonymous |
| `POST /api/access/check` | Simulated access decision | Session cookie |

### Tech stack

| Layer | Technology | Version | Role |
| --- | --- | --- | --- |
| Application framework | **Next.js** (App Router) | 16.4.3 | Server Components, Server Actions, route handlers, rendering, routing |
| UI | **React** | 19.3.1 | Server and client components |
| Styling | **Tailwind CSS** | 4.3.3 | Custom campus-operations design system via `@theme` tokens |
| Language | **TypeScript** | 5.9.3 | Strict end-to-end typing |
| Validation | **Zod** | 4.6.7 | Server-side form and service input validation |
| Database | **Postgres**, **Neon** | — | Durable relational storage and transactional invariants |
| Database client | **pg** | 8.23.1 | Server-only connection pool and parameterized SQL |
| Authentication | **jose**, Node `crypto.scrypt` | 6.2.13 | HS256 session tokens in an HTTP-only cookie; salted scrypt password hashes |
| Time handling | **@js-temporal/polyfill** | 0.5.1 | Campus-local time, timezone, and DST-safe conversion |
| Testing | **Vitest** | 5.0.5 | Database, service, authorization, time, and UI-helper tests |
| Linting | **ESLint** + `eslint-config-next` | 9 | Static analysis |
| Scripts | **tsx**, **dotenv** | 4.23.15, 18 | Migration, seed, reset, reminder, and end-to-end scripts |
| Neon configuration | **@neon/config** | 1.9.5 | Project service declaration in `neon.ts` |
| CI | **GitHub Actions** with Postgres 17 | — | Lint, type-check, tests, production build, HTTP smoke test |
| Deployment | **Vercel + Neon**, optional **Docker** | — | Hosted demo and portable container deployment |

There is no ORM, Redis, object-storage SDK, email provider, or external AI provider in the running application. SQL is written explicitly and executed through the server-only adapter in `lib/db/client.ts`.

### Project structure

```text
room-relay/
├── app/
│   ├── api/
│   │   ├── access/check/route.ts       # POST simulated access check
│   │   └── health/route.ts             # GET health/readiness
│   ├── app/                            # Protected workspace
│   │   ├── access/                     # Simulator and access history
│   │   ├── admin/rooms/                # Room administration
│   │   ├── bookings/                   # Requester receipts and check-out
│   │   ├── incidents/                  # Manager/admin incident queue
│   │   ├── manager/                    # Review queue and request detail
│   │   ├── notifications/              # In-app inbox
│   │   ├── rooms/                      # Discovery, detail, request form
│   │   ├── assistant/actions.ts        # Assistant Server Action
│   │   ├── actions.ts                  # Sign-out action
│   │   ├── layout.tsx                  # Authenticated shell
│   │   └── page.tsx                    # Role-aware home
│   ├── login/                          # Sign-in page and actions
│   ├── globals.css                     # Tailwind v4 theme and components
│   ├── icon.svg                        # Doorway favicon
│   ├── layout.tsx
│   └── page.tsx                        # Public landing page
├── components/
│   ├── access/                         # Access simulator form
│   ├── admin/                          # Room, hours, policy, closure forms
│   ├── assistant/                      # “Ask RoomRelay” panel
│   ├── bookings/                       # Cancel and check-out forms
│   ├── incidents/                      # Review and resolution forms
│   ├── manager/                        # Decision and staff-cancel panels
│   ├── rooms/                          # Search date/time controls
│   ├── timeline/                       # Lifecycle timeline
│   └── badges.tsx, brand.tsx, workspace-nav.tsx
├── lib/
│   ├── access/                         # Access policy, queries, types
│   ├── admin/                          # Room administration services
│   ├── allocation/ranking.ts           # Single allocation implementation
│   ├── assistant/                      # Query parser and grounded answers
│   ├── auth/                           # Password, token, session, redirects
│   ├── bookings/                       # Requests, decisions, cancellation,
│   │                                   # check-out, waitlist, timeline, queries
│   ├── db/                             # Pool adapter, migrations, seed
│   ├── incidents/                      # Review/resolution services and queries
│   ├── notifications/                  # Inbox and reminder sweep
│   ├── rooms/                          # Availability, policy, queries, search
│   ├── time/                           # Temporal-based campus time
│   ├── workspace/                      # Home projections and navigation
│   ├── audit.ts
│   ├── authorization.ts
│   ├── config.ts
│   ├── demo-accounts.ts
│   ├── domain.ts
│   └── rate-limit.ts
├── db/
│   ├── postgres/001_initial.sql        # Current schema and triggers
│   └── migrations/                     # Legacy SQLite history (not applied)
├── docs/
│   └── screenshots/                    # README screenshots
├── scripts/
│   ├── migrate.ts, seed.ts, setup.ts, reset.ts
│   ├── reminders.ts, load-env.ts
│   ├── e2e-neon.ts                     # Opt-in mutating Neon check
│   └── smoke-test.mjs                  # Production HTTP smoke test
├── tests/                              # Vitest suite and fixtures
├── .github/workflows/ci.yml
├── .env.example
├── Dockerfile
├── docker-compose.yml
├── neon.ts
├── next.config.ts
├── package.json
├── tsconfig.json
└── vitest.config.mts
```

## Data model and invariants

The current schema lives in `db/postgres/001_initial.sql`.

| Table | Purpose |
| --- | --- |
| `profiles` | Display identity, role, account status, and password hash |
| `rooms` | Room code, name, building, location, capacity, facilities, manager, and status |
| `availability_rules` | Weekday opening windows and effective dates |
| `eligibility_requirements` | Visible room requirements such as inductions or briefings |
| `profile_eligibility` | Server-owned verification state for each profile/requirement |
| `room_booking_policies` | Request enablement, slot interval, notice, duration, buffer, quota, allocation rule, and waitlist setting |
| `room_blackouts` | Planned closures with reason and soft-removal metadata |
| `bookings` | Requester, room, purpose, attendance, time window, status, decision, cancellation, eligibility, waitlist, and lifecycle fields |
| `credentials` | Server-side credential reference and active/revoked state |
| `access_events` | Append-only access attempts with actor, room, time, result, reason, source, and correlation ID |
| `audit_events` | Append-only actor/action/entity history with correlation IDs and metadata |
| `condition_reports` | Append-only before/after room condition notes |
| `incidents` | Issue status, manager review, final administrator resolution, and immutability |
| `notifications` | In-app inbox with recipient, kind, link, booking reference, dedupe key, and read state |
| `schema_migrations` | Applied Postgres migration names |

### Booking state machine

| From | Allowed to |
| --- | --- |
| `pending` | `approved`, `rejected`, `cancelled`, `waitlisted` |
| `waitlisted` | `pending`, `rejected`, `cancelled` |
| `approved` | `cancelled`, `checked_in` |
| `checked_in` | `completed`, `incident` |
| `incident` | `completed` |

`draft` and `no_show` exist in the status enum but are not used by the current flows. Every transition is enforced by a Postgres trigger as well as the service layer.

### Allocation rules

| Rule | Label | How requests are ordered |
| --- | --- | --- |
| `first_come` | First come, first served | Earliest request wins. |
| `best_fit` | Best use of space | Largest expected group wins. |
| `fair_share` | Fair share | Fewest confirmed minutes in this room over the last 30 days, including time already booked ahead, wins. |

Under every rule, requests that already meet the room requirements rank first. Ties break on submission time and then a stable booking ID. `lib/allocation/ranking.ts` is the single comparison implementation used by the queue, decision checks, and waitlist positions.

### Validation rules

| Field or action | Rule |
| --- | --- |
| Request purpose | 10–500 characters |
| Group name | Up to 80 characters (optional) |
| Expected attendance | At least 1; must not exceed room capacity at submission |
| Request acknowledgement | Must be checked |
| Idempotency key | UUID, unique per requester |
| Decision reason | At least 10 characters |
| Eligibility override | Current unmet requirement IDs plus a reason of at least 20 characters |
| Allocation exception | At least 20 characters |
| Requester cancellation reason | At least 5 characters |
| Staff cancellation reason | At least 10 characters |
| Check-out condition note | At least 5 characters |
| Issue description | At least 10 characters when an issue is found |
| Incident review / resolution note | At least 10 characters |
| Closure reason | At least 5 characters; a closure cannot start in the past |
| Room name / building / location | At least 2 characters; capacity 1–2,000 |
| Weekly hours | Closing time must be after opening time |
| Policy values | Chosen from configured slot, notice, duration, and buffer options; advance 1–365 days; per-person limit 0–50 (0 = no limit) |

### Access reason codes

| Code | Meaning |
| --- | --- |
| `ACCESS_ALLOWED` | A valid credential, active room, and approved/checked-in booking inside the window |
| `ACCOUNT_INACTIVE` | The signed-in account is not active for access checks |
| `OUTSIDE_BOOKING_WINDOW` | The booking exists but the current time is outside `[start_at, end_at)` |
| `BOOKING_NOT_APPROVED` | The requester only has a pending, waitlisted, or draft request |
| `NO_APPROVED_BOOKING` | The requester has no approved booking for this room |
| `CREDENTIAL_REVOKED` | The credential exists but is no longer active |
| `CREDENTIAL_NOT_OWNED` | The credential belongs to another account |
| `UNKNOWN_CREDENTIAL` | The credential ID does not map to a credential |
| `ROOM_INACTIVE` | The room is not active |
| `ROOM_NOT_FOUND` | The room ID does not exist |
| `RATE_LIMITED` | Too many attempts in the rate-limit window |
| `REPLAYED_ATTEMPT` | The nonce was reused with a different actor or payload |
| `SERVICE_UNAVAILABLE` | The access service failed; no access is granted |
| `WITHIN_APPROVED_WINDOW` | Historical seeded code for an allowed attempt inside the approved window |

### Invariants enforced by Postgres triggers

- One booking per requester submission key.
- Half-open booking intervals and `end_at > start_at`.
- Confirmed `approved`/`checked_in` bookings cannot overlap in the same room, including the changeover buffer.
- A booking cannot be approved inside an active closure.
- Decision and cancellation metadata are validated at the database.
- Only the access service moves a booking from `approved` to `checked_in`.
- A clean checkout requires an after-use condition report.
- An issue checkout requires an open incident.
- An incident booking completes only when every linked incident is resolved.
- Access events, audit events, and condition reports cannot be updated or deleted.
- Resolved incidents and removed closures are immutable.
- A room manager must have the manager role.

## Getting started

> [!TIP]
> **Quick start:** `npm install` → `cp .env.example .env.local` → fill in `DATABASE_URL` and `ROOMRELAY_SESSION_SECRET` → `npm run db:setup` → `npm run dev`.

### Prerequisites

- **Node.js 22.12 or newer.** CI uses Node 24 and the Docker image is based on Node 24.
- **npm** with support for `package-lock.json` lockfile version 3.
- A **Postgres database**. Neon is the documented hosted target; any standard Postgres instance works. The schema uses no Postgres extensions.
- A **separate disposable Postgres database** for tests, or permission to truncate the configured test database.
- Optional: a **Neon account** for the intended deployment path.
- Optional: **Docker** for the container workflow.

### 1. Clone the repository

```bash
git clone https://github.com/anirudhsgh7/room-relay.git
cd room-relay
```

### 2. Install dependencies

```bash
npm install
```

For a reproducible CI-style install, use `npm ci` instead. The project does not use Yarn or pnpm.

### 3. Configure environment variables

```bash
cp .env.example .env.local
```

Edit `.env.local` and provide:

```dotenv
ROOMRELAY_SESSION_SECRET=replace-with-at-least-32-random-characters
DATABASE_URL=postgresql://user:password@host-pooler.region.aws.neon.tech/neondb?sslmode=require
DATABASE_URL_UNPOOLED=postgresql://user:password@host.region.aws.neon.tech/neondb?sslmode=require
ROOMRELAY_CAMPUS_TIMEZONE=Europe/London
```

Generate a session secret with:

```bash
node -e "console.log(require('node:crypto').randomBytes(48).toString('base64url'))"
```

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `ROOMRELAY_SESSION_SECRET` | **Yes** | — | At least 32 characters. Signs HS256 session tokens. Keep it stable and secret. |
| `DATABASE_URL` | **Yes** | — | Pooled Postgres connection used by the application runtime. `getDatabaseUrl()` prefers this value. |
| `DATABASE_URL_UNPOOLED` | **Yes for Neon setup** | — | Direct Postgres connection intended for migrations, seeds, and backups. Used as a fallback when `DATABASE_URL` is absent. |
| `ROOMRELAY_CAMPUS_TIMEZONE` | No | `Europe/London` | IANA timezone used for campus-local parsing and display. Invalid values fail at startup or health check. |
| `PG_POOL_MAX` | No | `1` on Vercel, otherwise `5` | Maximum `pg` pool size. |
| `TEST_DATABASE_URL` | No | `postgresql://roomrelay:roomrelay_test@127.0.0.1:55432/roomrelay_test` | Postgres database used by Vitest. Must be disposable because the suite truncates tables. |
| `ROOMRELAY_ALLOW_DB_RESET` | **Yes for `db:reset`** | unset | Safety guard. `db:reset` refuses to drop the public schema unless this is `1`. |
| `ROOMRELAY_E2E_ALLOW_MUTATION` | **Yes for `scripts/e2e-neon.ts`** | unset | Safety guard for the opt-in mutating Neon end-to-end script. Use only on a disposable branch. |
| `VERCEL` | Platform-set | unset | Read by the pool factory to choose a single connection on Vercel. Do not set manually unless you know why. |

> [!IMPORTANT]
> Some deployment providers preserve surrounding quotes in pasted values. `lib/config.ts` uses `getEnvValue()` to strip paired quotes from `DATABASE_URL`, `DATABASE_URL_UNPOOLED`, `ROOMRELAY_SESSION_SECRET`, and `ROOMRELAY_CAMPUS_TIMEZONE`. Do not read connection/session/timezone values directly from `process.env` in application code.

Use the **pooled** connection string for `DATABASE_URL` (application runtime) and the **direct** connection string for `DATABASE_URL_UNPOOLED` (migrations, seeds, and dumps). If you are using local Postgres without a pooler, both values can point at the same database.

### 4. Provision the database

**Neon (documented target):**

1. Create or link a Neon project.
2. Copy the pooled connection string into `DATABASE_URL`.
3. Copy the direct connection string into `DATABASE_URL_UNPOOLED`.
4. If you use the Neon CLI, `neon env pull` writes the connection strings into `.env.local`. The repository includes `neon.ts` for project/branch configuration; a local `.neon` link file may exist if you have used the CLI, and it is gitignored.

**Any other Postgres:**

Set `DATABASE_URL` and `DATABASE_URL_UNPOOLED` to a reachable Postgres connection string. Use `sslmode=require` when your provider requires TLS. The application creates its schema in the `public` schema.

### 5. Initialize the schema and demo data

```bash
npm run db:setup
```

This command:

1. creates `.env.local` with a local session secret if it does not exist;
2. applies every unapplied SQL file in `db/postgres/` in lexicographic order;
3. seeds the demo profiles, rooms, policies, credentials, bookings, access events, incidents, and audit history.

The seed is idempotent for the demo dataset, but intentionally conservative:

- profiles and credentials are upserted;
- rooms, opening hours, and booking policies are created only for newly seeded rooms, so administrator edits are preserved;
- eligibility requirements are inserted only when missing (`ON CONFLICT DO NOTHING`);
- most seeded bookings and history rows are insert-only.

Use `npm run db:reset` to refresh relative demo dates and the active access window. It drops the public schema, so it requires an explicit guard and must only be used against a disposable database:

```bash
ROOMRELAY_ALLOW_DB_RESET=1 npm run db:reset
```

> [!WARNING]
> `db:reset` is destructive. Never run it against production, staging, or a shared database.

### 6. Run the application

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The `predev` hook runs `npm run db:setup` first.

For a production-style local run:

```bash
npm run build
npm start
```

`npm start` runs `db:setup` again through the `prestart` hook, then starts Next.js in production mode.

### 7. Verify the setup

```bash
curl -s http://localhost:3000/api/health
```

Expected response:

```json
{
  "status": "ok",
  "service": "roomrelay",
  "phase": 6,
  "database": "ok",
  "migrations": 1,
  "checkedAt": "..."
}
```

Then sign in with one of the demo accounts below.

## Demo accounts

All passwords are intentionally public and disposable.

| Role | Name | Email | Password | Scope |
| --- | --- | --- | --- | --- |
| Student / club lead | Amelia Chen | `student@roomrelay.demo` | `demo-student-2026` | Discovery, own requests, cancellation, check-in/out |
| Room manager | Marcus Webb | `manager@roomrelay.demo` | `demo-manager-2026` | Seminar Room 02 and Classroom 14 |
| Room manager | Priya Nair | `manager2@roomrelay.demo` | `demo-manager-2026` | Media Studio 01 and Quiet Study 03 |
| Administrator | Rowan Ellis | `admin@roomrelay.demo` | `demo-admin-2026` | Institution-wide review and oversight |
| Suspended user | Jamie Cole | `inactive@roomrelay.demo` | `demo-inactive-2026` | Intentionally cannot sign in |
| Second student | Noah Williams | `student2@roomrelay.demo` | `demo-student2-2026` | Creates the overlapping pending request in Priya’s queue |

Noah is not listed on the login page. The suspended account is also not listed.

## Usage

### Student / club lead workflow

1. Open **Find a room** (`/app/rooms`).
2. Filter by date and time, minimum capacity, building, or facilities. Availability is labelled as free, booked, closed, outside hours, invalid for the room’s rules, or not requestable.
3. Open a room to review its hours, facilities, requirements, published allocation rule, and planned closures.
4. Submit a request with a purpose, group name, expected attendance, and the acknowledgement that a pending request is not permission to enter.
5. Follow the request in **My bookings** (`/app/bookings`). A pending request can be cancelled; a waitlisted request shows its position.
6. When a request is approved and its window starts, open **Check in** (`/app/access`), choose your own credential and the room, and run the simulated tap.
7. After the session, open the booking and **Check out**. Record the room condition as **Left as found** or **Issue found**. An issue opens an incident for human review.

### Manager workflow

1. Open **Requests to review** (`/app/manager/queue`). The queue is scoped to rooms assigned to you; administrators see every room.
2. Filter by status, room, date, eligibility review, or conflict state.
3. Open a request to see the requester’s context, current eligibility, overlapping requests, allocation standing, room policy, and history.
4. Approve or decline with a reason of at least 10 characters. The requester sees the reason.
5. If a required eligibility check is outstanding, use the explicit override and record why. The override applies to that booking only.
6. If another request ranks ahead under the room’s published rule, approve that request instead or record an allocation exception.
7. Approving one request automatically settles conflicting pending requests into the waitlist or declines them, with notifications.
8. Use **My rooms** (`/app/admin/rooms`) to manage hours, closures, and booking rules for assigned rooms.
9. Use the staff cancellation control only when a booking genuinely cannot proceed. The requester is told why, and the freed time is offered to the waitlist.

### Administrator workflow

1. Open **Requests to review** to see the institution-wide queue.
2. Open **Rooms and rules** (`/app/admin/rooms`) to add rooms, assign managers, edit details, open or close rooms, set weekly hours, add closures, and configure booking rules.
3. Review impact previews before destructive changes. Closing a room or adding a closure cancels affected upcoming bookings and notifies each requester; a booking already in use is not interrupted.
4. Open **Reported issues** (`/app/incidents`) to see manager-reviewed and open incidents across campus.
5. Record the final resolution for an incident. When no unresolved incidents remain, the linked booking completes.
6. Use **Access log** (`/app/access/history`) for the institution-wide, append-only access history.

### Assistant workflow

The assistant is available from the bottom-right panel in the authenticated workspace. Example prompts:

- “Find a room for 10 people tomorrow 2–4pm with a projector”
- “Is SEM-02 free on Friday at 3?”
- “How are competing requests ranked?”
- “Show my requests”
- “What needs my attention?” (manager or administrator)
- “Rules for MED-01”
- “What is the waitlist policy?”

The assistant is read-only. It links to the real request, booking, review, or room pages and never approves, cancels, or checks anyone in.

### Reminders

Reminders are delivered in-app. They are generated when workspace pages load, at most once a minute per server process. To run the same sweep from a scheduler:

```bash
npm run reminders
```

The sweep is idempotent: each reminder has a dedupe key, so repeated runs do not duplicate notifications. It covers day-before and hour-before start reminders, a check-out reminder before the end, overdue check-out alerts to the requester and manager, a decision-needed alert, and notices for lapsed requests or waitlists.

## HTTP API

Only two public HTTP endpoints exist. All other mutations are Next.js Server Actions reached through forms in the authenticated workspace.

### `GET /api/health`

| Item | Value |
| --- | --- |
| Authentication | None |
| Cache | `no-store` |
| Success | HTTP 200 with status `ok` |
| Failure | HTTP 503 with status `degraded` |

Success response:

```json
{
  "status": "ok",
  "service": "roomrelay",
  "phase": 6,
  "database": "ok",
  "migrations": 1,
  "checkedAt": "2026-10-29T21:17:06.451Z"
}
```

Degraded response:

```json
{
  "status": "degraded",
  "service": "roomrelay",
  "phase": 6,
  "database": "unavailable",
  "reason": "configuration_or_database_unavailable",
  "checkedAt": "..."
}
```

### `POST /api/access/check`

Runs a simulated access check for the signed-in user. There is no bearer-token endpoint: use the HTTP-only `roomrelay_session` cookie created by the login flow.

**Request body**

| Field | Type | Description |
| --- | --- | --- |
| `credentialId` | string | A credential row belonging to the signed-in user, such as `cred_amelia_active` in the seeded demo |
| `roomId` | string | The room being checked, such as `room_classroom_14` in the seeded demo |
| `eventNonce` | UUID string | A fresh idempotency nonce for this tap. Reusing it with a different payload is rejected. |

```bash
curl -sS -X POST http://localhost:3000/api/access/check \
  -H 'Content-Type: application/json' \
  -H 'Cookie: roomrelay_session=<session-cookie>' \
  -d '{
    "credentialId": "cred_amelia_active",
    "roomId": "room_classroom_14",
    "eventNonce": "8f3a09d8-18ee-4f43-8e6f-d79e83df2051"
  }'
```

The `<session-cookie>` value is a placeholder: sign in through the UI and copy the `roomrelay_session` cookie from the browser. The seeded Classroom 14 demo window is relative to the last `npm run db:reset`; if it has passed, the server correctly returns a denial.

**Decision response**

```json
{
  "decision": "ALLOW",
  "reasonCode": "ACCESS_ALLOWED",
  "message": "Access check allowed for your approved booking.",
  "source": "SIMULATED",
  "replayed": false,
  "eventId": "access_...",
  "occurredAt": "2026-10-29T21:20:00.000Z",
  "bookingId": "booking_demo_active_classroom",
  "bookingStatus": "checked_in"
}
```

A denied decision still returns a normal decision body with `"decision": "DENY"` and a reason code such as `CREDENTIAL_REVOKED`, `BOOKING_NOT_APPROVED`, or `OUTSIDE_BOOKING_WINDOW`.

**Status codes**

| Status | Meaning |
| --- | --- |
| `200` | Decision returned (`ALLOW` or `DENY`) |
| `400` | Invalid JSON, missing fields, or an invalid nonce |
| `401` | No active session |
| `403` | Cross-origin request or inactive account |
| `409` | Nonce reused with a different actor or payload |
| `429` | Rate limited; the body is a denied decision with `RATE_LIMITED` |
| `503` | Access service unavailable; no access is granted |

Origin checking is applied when the browser supplies both `Origin` and `Host` headers. The route runs on the Node.js runtime and never sets a browser-readable session cookie.

## Testing

### Command reference

| Command | What it does |
| --- | --- |
| `npm run dev` | Runs `db:setup`, then starts the development server |
| `npm run build` | Creates an optimized production build |
| `npm start` | Runs `db:setup`, then starts the production server |
| `npm run lint` | Runs ESLint |
| `npm run typecheck` | Runs TypeScript with `tsc --noEmit` |
| `npm test` | Runs the full Vitest suite once |
| `npm run test:watch` | Runs Vitest in watch mode |
| `npm run test:smoke` | Starts the production build on port `3107` and checks health, auth redirects, role scoping, and key flows over HTTP |
| `npm run db:migrate` | Applies pending SQL files from `db/postgres/` |
| `npm run db:seed` | Applies migrations and upserts the demo dataset |
| `npm run db:setup` | Creates `.env.local` if needed, migrates, and seeds |
| `npm run db:reset` | Drops the public schema and recreates it; requires `ROOMRELAY_ALLOW_DB_RESET=1` |
| `npm run reminders` | Runs one reminder sweep against the configured database |
| `npm run check` | Runs lint → typecheck → tests → production build → HTTP smoke test |

The current suite is **23 Vitest files and 205 tests**.

> [!NOTE]
> The commands and screenshots in this README were checked against a disposable local Postgres 17 database: lint, typecheck, all 205 tests, the production build, and the HTTP smoke test completed successfully.

### Focused tests

```bash
npx vitest run tests/access.test.ts
npx vitest run -t "allows a valid"
```

### Database test setup

The suite requires a real Postgres database. The default is:

```text
postgresql://roomrelay:roomrelay_test@127.0.0.1:55432/roomrelay_test
```

Override it with `TEST_DATABASE_URL`. CI starts its own Postgres service and sets that variable.

Important constraints:

- The database tests share one Postgres database and truncate tables between test files.
- `fileParallelism` is disabled in `vitest.config.mts`; do not add tests that assume parallel database isolation.
- `tsconfig.json` excludes `tests`, so `npm run typecheck` does not type-check test files. Vitest still transpiles and runs them.
- `npm run test:smoke` requires a current `npm run build` and an initialized, seeded database.
- `scripts/e2e-neon.ts` mutates data. It requires `ROOMRELAY_E2E_ALLOW_MUTATION=1` and a disposable Neon branch.

### End-to-end check against Neon

```bash
ROOMRELAY_E2E_ALLOW_MUTATION=1 npx tsx scripts/e2e-neon.ts
```

This script exercises a live booking request, manager approval, simulated access, check-out, and incident resolution. Use it only on a disposable branch.

## Deployment

### Vercel + Neon (documented target)

The repository is configured and documented for **Vercel** hosting with **Neon Postgres**. The public demo is reachable at [room-relay.vercel.app](https://room-relay.vercel.app); its health endpoint returned HTTP 200 with `database: "ok"` and `migrations: 1` when this README was refreshed in December 2026.

1. Create a Neon project and database.
2. Import this repository into Vercel.
3. Configure the environment variables from the [environment variables table](#3-configure-environment-variables):
   - `ROOMRELAY_SESSION_SECRET`
   - `DATABASE_URL` (pooled)
   - `DATABASE_URL_UNPOOLED` (direct)
   - `ROOMRELAY_CAMPUS_TIMEZONE` (optional)
4. Apply migrations as a controlled step. **Vercel builds do not run migrations.** Use the direct connection for the migration command:

   ```bash
   DATABASE_URL="postgresql://user:password@direct-host/db?sslmode=require" npm run db:migrate
   ```

5. Seed the demo data only for a demo environment:

   ```bash
   DATABASE_URL="postgresql://user:password@direct-host/db?sslmode=require" npm run db:seed
   ```

6. Deploy the Next.js project. The build produces the application; no database schema changes are performed by `next build`.
7. Verify the deployment:

   ```bash
   curl -s https://<your-deployment>/api/health
   ```

   It should report `"status": "ok"`, `"database": "ok"`, and `"migrations": 1`.

### Docker

Docker is optional. The supplied image uses Node 24 and runs `npm run db:setup` before starting Next.js, so the target database must be reachable from the container.

```bash
export ROOMRELAY_SESSION_SECRET="$(node -e "console.log(require('node:crypto').randomBytes(48).toString('base64url'))")"
export DATABASE_URL="postgresql://..."
export DATABASE_URL_UNPOOLED="postgresql://..."
docker compose up --build
```

The application is available at [http://localhost:3000](http://localhost:3000). The compose health check calls `/api/health`.

### CI

`.github/workflows/ci.yml` runs on pushes to `main` and on pull requests. It starts a Postgres 17 service and runs:

```text
npm ci
npm run db:setup
npm run lint
npm run typecheck
npm test
npm run build
npm run test:smoke
```

The workflow validates the application; it does not deploy it.

### Operational notes

- Use the pooled Neon URL for runtime traffic and the direct URL for migrations and dumps.
- Keep the session secret stable across deployments. Rotating it signs everyone out.
- Do not run `db:reset` against a shared, staging, or production database.
- The demo credentials are public. Replace authentication before exposing real user data.
- There is no high-availability or multi-region configuration in this repository.

## Security and limitations

### Security controls

- Passwords are hashed with Node’s `scrypt`, using a random 16-byte salt and a 64-byte derived key per password. Verification uses `timingSafeEqual`.
- Sign-in returns a generic error for unknown accounts, wrong passwords, and suspended accounts. A dummy scrypt comparison is performed for unknown emails to reduce timing-based account enumeration.
- Sessions are signed HS256 JWTs in an HTTP-only cookie, with `SameSite=Lax`, `Secure` in production, an eight-hour expiry, and an issuer/audience check.
- Role and account status are re-read from Postgres on every protected request. A suspended account loses access immediately on its next request.
- Protected pages live under `/app/**`; the access-check route and Server Actions re-check authentication themselves.
- Authorization is server-side and room-scoped. Managers act only on assigned rooms; administrators have explicit institution-wide scope.
- Booking, access, room-admin, and incident mutations validate input with Zod and re-read trusted state inside a transaction. Client-supplied roles, statuses, requester IDs, decision fields, timestamps, and access results are ignored.
- Access checks fail closed. Unknown credentials, revoked credentials, inactive rooms, unapproved bookings, and out-of-window attempts are denied and logged. An unknown room ID is denied before an event row can be written, because the event references a room.
- Access nonces plus a request hash prevent replay; mismatched replays are rejected.
- Access events, audit events, and condition reports are append-only at the database layer. Resolved incidents and removed closures are immutable.
- Database triggers enforce allowed booking transitions, decision and cancellation metadata, confirmed-booking overlap, blackout approval, and incident transitions.
- Security headers are set for content sniffing, framing, referrer policy, and browser feature permissions.

### Known limitations and incomplete functionality

- This is a **prototype**, not a production access-control system. No physical NFC reader, relay, lock, or door is connected, and `ALLOW` never actuates hardware.
- Demo passwords are public by design. There is no institutional SSO, MFA, password reset, email verification, device management, or session revocation list.
- Rate limiting is in memory and per process. It resets on restart and is not shared across instances; a multi-instance deployment needs a shared store such as Redis or a database-backed limiter.
- Notifications are in-app only. There is no email, SMS, push, or calendar-export delivery.
- There is no photo upload, object storage, analytics, payments, or external AI integration.
- There is no automatic no-show classification, penalty, sanction, trust score, or appeal workflow. Incidents are human-reviewed.
- Managers and administrators cannot check out on behalf of a requester.
- Waitlists do not approve automatically. Freed time returns a request to human review.
- There is no administrative UI for credential binding or revocation, and no full user-management console.
- There is no nonce-based Content Security Policy; `script-src` is not yet restricted.
- SQLite is not used at runtime. `db/migrations/` and `data/` are legacy local artifacts.
- The demo runs on a single Neon project. There is no high-availability, multi-region, or long-retention backup configuration in this repository.
- The pinned Next.js 16.4.3 build currently emits a security-upgrade recommendation from the framework. Upgrade deliberately and rerun the suite before deploying beyond the demo.
- No security audit, penetration test, compliance certification, or production readiness review has been performed.

### Hardening notes for contributors

These are accurate observations about the current implementation, not claims about production behavior:

- **Transaction isolation:** `transaction().immediate()` issues `BEGIN`/`COMMIT` at Postgres READ COMMITTED; it is not an exclusive lock. The approval path does not currently take an explicit per-room lock. Concurrent approvals of different overlapping requests, concurrent duplicate submissions, and concurrent policy/closure changes should be load-tested and serialized (for example with a per-room advisory lock) before production use. The confirmed-overlap trigger remains the final guard.
- **Check-in timestamp:** live access checks record the event and change the booking to `checked_in`, but they do not currently populate `bookings.checked_in_at`; the access event remains the authoritative check-in time. Seeded fixtures do populate the column.
- **Discovery vs. submission:** discovery availability checks hours, closures, and confirmed conflicts. Minimum notice, maximum advance days, and per-person quotas are enforced when the request is submitted. A search result can therefore say “Free” for a time that the request service later rejects.
- **Replay races:** idempotency and nonce uniqueness are enforced by database indexes. Under a true concurrent collision, one request can receive a generic failure rather than the original receipt; the duplicate write is still prevented.
- **Lapsed waitlists:** the reminder sweep notifies requesters when a waitlist time passes, and the booking page labels it closed, but the row is not automatically moved out of `waitlisted`. A manager can still decline it from the queue.

### Privacy and demo-data warning

- The seed contains fictitious names, emails, bookings, credentials, and incident descriptions. Do not replace them with real personal or access data in a public deployment.
- Credential references are stored in the database and masked in the UI. Treat them as sensitive even in the demo.
- Access history is role-scoped, but managers and administrators can see operational details for the rooms they oversee.
- Do not use the public demo for confidential meetings, real door access, or regulated data.

## Repository notes

- [`AGENTS.md`](AGENTS.md) contains repository-specific contributor and verification rules. Read it before changing domain code.
- Screenshots used by this README live in [`docs/screenshots/`](docs/screenshots/).
- The phase PRDs and original build plan are not present in this checkout; they remain available in the repository’s git history.
- `db/migrations/` contains the historical SQLite migration set. It is not applied. Only `db/postgres/*.sql` is used.
- The project uses ESLint and TypeScript for static analysis but does not currently configure a standalone formatter such as Prettier.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `DATABASE_URL is required` | `.env.local` missing or not loaded | Copy `.env.example` to `.env.local`, set `DATABASE_URL`, and rerun `npm run db:setup` |
| `ROOMRELAY_SESSION_SECRET is required and must contain at least 32 characters` | Missing or short secret | Generate a 48-byte base64url secret and set it in `.env.local` |
| `/api/health` returns 503 | Database unreachable, schema not migrated, or session secret invalid | Check the connection string, run `npm run db:migrate`, and confirm the secret |
| Tests fail to connect | No Postgres on the default test port | Start a disposable Postgres and set `TEST_DATABASE_URL` |
| Tests fail with locked or truncated tables | Another test run is using the same database | Use a separate disposable test database; do not parallelize database tests |
| `db:reset` refuses to run | Guard variable is unset | Set `ROOMRELAY_ALLOW_DB_RESET=1` only for a disposable database |
| Demo dates or the access window are stale | Seeded fixtures are relative to the last setup | Run `ROOMRELAY_ALLOW_DB_RESET=1 npm run db:reset` |
| `npm run test:smoke` cannot start | No production build or port `3107` is occupied | Run `npm run build`, free the port, and ensure the database is seeded |
| A deployment fails database queries | Migrations were not applied | Run `npm run db:migrate` as a controlled deployment step with the direct URL |
| Environment values seem ignored | Quoted values pasted into a host dashboard | The app strips paired quotes, but verify the value and redeploy; do not read connection values directly from `process.env` in application code |
| The assistant says it cannot find a room | Missing date, time, or group size | Include all three, or let the assistant ask for the missing detail |

## License

No `LICENSE` file is included in this repository. The code and demo data are presented as a prototype; add an explicit license before redistributing or using the project outside its intended demo context.
