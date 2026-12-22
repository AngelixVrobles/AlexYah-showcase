# AlexYah Transportation — Driver Recruiting Platform & ATS

Production web platform for a special-needs student transportation company operating in
California, Missouri, Nevada, Oregon and Washington. It does three jobs: acquire driver
candidates through programmatic local SEO, take their application with up to 15 supporting
documents, and run the hiring and document-compliance process from a private panel.

**Live:** https://www.alexyah.com · **Status:** in production, under monthly maintenance
**Stack:** Node.js · Express 5 · vanilla JS frontend (no framework, no bundler) · JSON-on-disk persistence · SMTP

![Hiring pipeline](screenshots/04-pipeline.png)

> **On the source code.** The application code is private — it processes real applicants'
> government IDs, medical clearances and background-check paperwork. This document is written
> to be verifiable without it: every architectural claim below is observable from the live
> system's HTTP surface, and the screenshots come from the running system, seeded with
> fabricated data.

---

## The problem

Special-needs student transport is a compliance business disguised as a driving business.
Every driver must hold a stack of credentials — license, DOT physical, TB test, drug test,
Live Scan, CPR, pull notice — and several of them **expire**. A lapsed credential on an active
driver is not paperwork; it is a vehicle that legally cannot carry students that morning.

Before this system the company ran recruiting out of a Gmail inbox. Applications arrived as
email attachments. Answering "which of our candidates is missing a TB test?" meant scrolling.
Answering "whose DOT physical expires next month?" meant remembering.

The platform replaces that with three connected pieces:

| Piece | For whom | Job |
|---|---|---|
| Public site + per-city job pages | Candidate drivers | Be findable in local search, convert to an application |
| Application funnel | Candidate drivers | Collect contact details + up to 15 documents in one pass |
| Hiring panel (ATS) | Owner + recruiter | Move candidates through stages, track every document's state and expiry |

---

## End-to-end flow

```mermaid
flowchart TD
    subgraph Public["Public surface (unauthenticated)"]
        SEO["/jobs/{city}-{state}.html<br/>generated from cities.json"]
        Home["Landing page"]
        Form["driver-registration.html<br/>15 file inputs"]
    end

    subgraph Ingest["POST /upload"]
        RL["Rate limit<br/>20 req / 15 min"]
        MV["multer validation<br/>type whitelist · 10 MB/file · known field names"]
        HP["Honeypot field<br/>bots accepted, silently dropped"]
    end

    subgraph Store["Persistence (persistent disk)"]
        Files[("UPLOADS_DIR<br/>random filenames<br/>outside the web root")]
        JSON[("DATA_DIR/applications.json<br/>atomic write: tmp + rename")]
    end

    subgraph Mail["SMTP — failures don't block"]
        M1["Team notification<br/>+ attachments"]
        M2["Applicant confirmation"]
    end

    subgraph Panel["Authenticated panel"]
        Login["POST /api/admin/login<br/>bcrypt · 5 attempts/min"]
        JWT{"JWT<br/>role: admin or recruiter<br/>8h expiry"}
        Admin["/admin — owner<br/>content · messages · stats · activity"]
        Hiring["/hiring — recruiter<br/>pipeline · documents · compliance"]
    end

    subgraph Decide["Hiring loop"]
        Stage["Stage: new → reviewing → interview<br/>→ background → approved or rejected"]
        Docs["Per-document state<br/>idle → requested → overdue → received"]
        Serve["GET .../docs/:key/file<br/>role-gated · path-containment checked"]
        Notify["Stage email to candidate<br/>only when recruiter opts in"]
    end

    Cron["POST /api/cron/expiry-digest<br/>x-cron-secret · idempotent per day"]

    SEO --> Form
    Home --> Form
    Form --> RL --> MV --> HP
    MV --> Files
    HP --> JSON
    HP -.-> M1
    HP -.-> M2

    Login --> JWT
    JWT -->|role is admin| Admin
    JWT -->|role is admin or recruiter| Hiring
    Hiring --> Stage --> Notify
    Hiring --> Docs --> Serve
    Serve --> Files
    Stage --> JSON
    Docs --> JSON

    Cron --> Docs
    Cron -.->|credentials expiring within 30d| M1
```

### Document lifecycle

The part that carries the actual business value. A document is never just present/absent —
it has a state derived at read time, never stored, so it cannot drift out of sync:

```mermaid
stateDiagram-v2
    [*] --> idle: application created
    [*] --> received: attached when applying
    idle --> requested: recruiter sends request
    requested --> overdue: 7 days, still nothing
    requested --> received: candidate replies, recruiter uploads
    overdue --> received: arrives late
    received --> expiring: expiry date within 30 days
    expiring --> received: replacement uploaded
    received --> [*]: file deleted (PII hygiene)

    note right of overdue
        Derived from requestedAt + 7d,
        not persisted — no stale flags.
    end note
    note right of expiring
        Feeds the daily digest email
        for the 8 expirable credentials.
    end note
```

---

## Technical decisions

Written as decisions with their trade-offs, not as a feature list. Where a decision has a
known cost, the cost is stated.

### Authentication and session handling

**Two accounts, no user table.** Credentials come from environment variables as bcrypt hashes
(`ADMIN_PASSWORD_HASH`, `RECRUITER_PASSWORD_HASH`) with a role attached. There is no users
table, no registration, no password reset flow.

*Why:* the system has exactly two human operators — the owner and one recruiter. A users
table, an invitation flow and a reset flow would be three subsystems maintained for a row
count of two. *Cost:* adding a third operator requires an environment-variable change and a
redeploy. That is the right trade at this size and the wrong one at ten operators; the
migration path is a `users` table with the same `role` claim, and nothing else changes.

**Stateless JWT, 8-hour expiry, role in the claim.** Verified per request; the role guard runs
as separate middleware after verification, so a route declares its own requirement
(`requireAdmin` vs `requireHiringAccess`) rather than inspecting the token itself.

*Why stateless:* there is no session store in the architecture, and adding Redis for two users
is not justifiable. *Cost:* no server-side revocation — a stolen token is valid until it
expires. 8 hours is the compromise between "recruiter logs in once per shift" and blast radius.
If revocation becomes necessary, a token version claim checked against a counter is the
cheapest fix that keeps the design.

**`sessionStorage`, not `localStorage`.** The token dies with the tab instead of persisting in
the browser profile. For an internal tool that runs on whatever machine the operator happens to
be at, a shorter-lived footprint is the cheaper default.

*Cost:* both are JavaScript-readable, so this narrows the window, it does not stop XSS. The
correct answer is an `httpOnly` cookie plus CSRF tokens, which the static-frontend architecture
made more expensive than it was worth at build time. It's on the roadmap and I don't pretend
otherwise.

*A rough edge worth naming:* both panels key their token under the same `sessionStorage` entry,
so a recruiter who lands on `/admin` is bounced through the owner's dashboard, rejected by the
role guard, and returned to a login screen — having lost the hiring session in the process. It
is a two-line fix (separate keys per panel) that I found while scripting screenshots, which is
a decent argument for the test suite in the roadmap below.

**Login is rate limited to 5 attempts per minute** and returns a single generic error for both
unknown user and wrong password.

### Document storage and protection

**Uploads live outside the web root.** `UPLOADS_DIR` is not under `public/` and is never
mounted as static. There is no URL that serves an applicant document without a valid JWT and a
role check. Files are stored under generated names (timestamp + random); the original filename
is retained only as display metadata.

**Every file read is path-contained.** The stored filename is joined to `UPLOADS_DIR` and the
resolved path is verified to still be inside it before any read or unlink. Document keys are
validated against a server-side list of the 15 known documents, so `:docKey` is never used to
address the filesystem directly.

**A design that changed in production, and why.** Version 1 emailed the documents and then
deleted them from disk — attractive on paper: no PII at rest. It was wrong. Recruiters needed
to re-open a document weeks later during compliance review, and the only copy was an email
attachment, which meant the workflow being replaced (scrolling Gmail) survived inside the tool
meant to replace it. Version 2 retains files in a document vault reachable only through
authenticated, role-gated routes, and adds an explicit delete endpoint so PII can be removed on
purpose rather than as a side effect.

*Cost:* the system now stores PII at rest and that has to be defended — hence the containment
checks, the role gating, the deliberate deletion path, and single-file documents replacing
(and unlinking) the previous file instead of accumulating copies.

**Upload constraints:** 10 MB per file, content-type whitelist (images + PDF), known field
names only, per-document count limits enforced server-side.

### Admin panel isolation

Two surfaces on one backend. `/admin` is the owner's panel — site content, cities, legal pages,
contact messages, stats, activity log, password-hash generator. `/hiring` is the recruiter's
workspace — pipeline, documents, interviews, compliance matrix.

Isolation is enforced at the route level, not the UI level: recruiter-role tokens are rejected
by every `requireAdmin` route. A recruiter cannot read contact messages, edit the privacy
policy, or generate a new password hash, and hiding those buttons in the frontend is not what
stops them.

`robots.txt` disallows `/admin/` and `/hiring/`. That is an SEO measure to keep the panels out
of the index — it is stated here as such and is not part of the security model.

### Validation

Server-side, always, against explicit whitelists rather than by rejecting known-bad input:

- Stage transitions validated against the `STAGES` list; an unknown stage is a 400, not a write.
- Document keys validated against the 15 known keys before touching disk or state.
- Email format validated before anything is sent to it; the contact form and the panel also reject
  a malformed address before storing it.
- Structural validation on admin content writes (cities must be an object of string arrays).
- A honeypot field on both public forms; bots that fill it get a success response and their
  upload is discarded — a rejection teaches the bot to retry differently.

Outbound email gets two different treatments, because the threat is different in each place.
Values interpolated into the HTML **body** are HTML-escaped — the risk is a candidate injecting
markup that renders in the recruiter's mail client. Values that end up in a **header** (subject,
reply-to name) are stripped of CR, LF and control characters instead, and the reply-to address
is validated before the header is built; escaping HTML does nothing about a newline, and a
newline in a header is how you inject one.

### Error handling

**A mail failure never loses an inbound record.** On both public forms the send runs inside
its own `try`: if SMTP times out, the failure is logged, the application or message is still
written to disk, and the request still succeeds. Losing a candidate because a mail provider
hiccuped is a worse failure than a missing notification, and the notification is recoverable from
the panel. The counter for sent email only increments on an actual send, so the metric doesn't
quietly absorb the failures.

**Writes are atomic.** Applications, messages and site content are written to a temporary file and
renamed over the target, so a crash mid-write cannot leave a truncated data file — a `rename` is
atomic on the same filesystem, a partial `write` is not.

**A central Express error handler** converts thrown errors — including multer's — into
consistent JSON, mapping oversized uploads to 413 rather than a generic 500.

**Known limitation, stated plainly:** reads and writes are read-modify-write on a whole JSON
file with no locking. Two simultaneous writes to the same file can lose one of them. With two
operators this has not occurred and is not the constraint that matters; at higher write
concurrency it is the first thing that breaks, and the fix is a database, not a mutex.

### Deployment

Render web service. Node process, `npm install` / `npm start`, no container. Responses carry
Cloudflare headers — that is Render's own edge, not a CDN I configured; the domain's DNS is not
on Cloudflare.

**Persistent disk is mandatory, not optional.** `DATA_DIR` and `UPLOADS_DIR` point at a mounted
disk; the container filesystem is ephemeral, so without it every deploy would silently destroy
every application record and every uploaded document. On first boot against an empty disk the
server seeds it with the repository's default data files, copying only what is missing, so a
fresh mount comes up working without a manual step.

**SEO is part of the deployment, not a plugin.** City pages, `sitemap.xml` and `robots.txt` are
generated from `cities.json` by a script the server runs on startup, weekly, and every time the
owner saves the city list: a new city gets its page without a deploy, and job posting validity
dates stay fresh for Google for Jobs. The landing reads its states and city count from the same
list. `datePosted` is stable per city — an earlier version regenerated it on every build, which
churned `lastmod` on every deploy and taught crawlers the dates were meaningless.

**Canonical host and clean URLs:** bare domain 301s to `www`, `/index.html` 301s to `/`.

**Scheduled work** runs through an authenticated endpoint (`POST /api/cron/expiry-digest`,
shared-secret header) rather than only an in-process timer, so an external scheduler owns the
trigger. The digest is idempotent per calendar day and that fact is persisted, so a restart
loop cannot send it twice.

**Security headers** via Helmet: HSTS, `nosniff`, `X-Frame-Options`, referrer policy,
cross-origin opener/resource policies. Verifiable with `curl -I https://www.alexyah.com`.

---

## Data model (high level)

Generalized — this is the shape of the model, not the client's schema.

```mermaid
erDiagram
    APPLICATION ||--|{ DOCUMENT : "has 15, one per required credential"
    DOCUMENT ||--o{ FILE : "0..n stored files"
    APPLICATION ||--o{ ACTIVITY : "per-candidate audit trail"

    APPLICATION {
        string id "timestamp plus random suffix"
        string contact "name, email, phone (PII)"
        string location "state, city"
        enum stage "new, reviewing, interview, background, approved, rejected"
        date interview_at "nullable"
        text notes
        date created
    }
    DOCUMENT {
        string key "one of 15 server-defined keys"
        bool received
        date requestedAt "nullable, drives requested and overdue"
        date expiry "nullable, only for the 8 expirable credentials"
    }
    FILE {
        string stored "generated name on disk"
        string originalName "display metadata only"
        int size
        string mime
        date uploadedAt
    }
    ACTIVITY {
        string what
        string who "operator username"
        date when
    }
```

Two design notes worth more than the field list:

**Derived state over stored state.** `requested`, `overdue` and `expiring` are computed when
read, from `requestedAt` and `expiry`. Persisting them would require a job to keep them true
and would guarantee a class of bug where the flag and the date disagree.

**Additive, backward-compatible migration.** The document-lifecycle model was added to a system
already holding live applications. A `migrateApplication` function normalizes older records to
the current shape on read, so v1 records and v2 records coexist without a migration window or a
downtime deploy. Separate side collections hold site content (cities, legal pages), inbound
contact messages, a global activity log capped at 200 entries, and counters with a daily
breakdown.

---

## What I would do differently

Ordered by what I would actually fix first.

1. **SQLite instead of JSON files.** This is the real ceiling. It removes the read-modify-write
   race, gives real queries for the compliance views (currently a full scan and filter in
   JavaScript), and costs almost nothing operationally — it is still one file on the same
   persistent disk. I chose JSON because the initial scope was a marketing site with a contact
   form; the ATS grew into it. The scope changed and the storage decision did not follow, which
   is the honest version of that story.

2. **Split the monolith.** The backend is a single ~1,800-line `server.js`. It is coherent and
   ordered, but it is one file doing routing, auth, mail templating, file handling and
   scheduling. Routers per domain plus a service layer, with mail templates out of the request
   path entirely.

3. **Tests.** There are none. The app is already exported and guarded with a `NO_LISTEN` flag
   specifically so it can be imported by a test runner — the seam was built and never used.
   Supertest against the exported app for the authorization matrix first: every protected route
   × every role × no token. That is the suite whose absence actually scares me.

4. **Content-Security-Policy, then httpOnly cookies.** CSP is currently disabled because the
   frontend leans on inline scripts and CDN assets. That is a real reason, not a good one — the
   fix is moving the inline scripts into external files so a strict policy can go on, after which
   moving the token from `sessionStorage` into an `httpOnly` cookie with CSRF protection is
   worth its cost.

5. **Object storage with short-lived signed URLs** (S3/R2) instead of a persistent disk. It
   decouples documents from the compute instance, makes the service horizontally scalable, and
   gets encryption at rest and lifecycle expiration policies without writing any of it.

6. **Magic-byte file validation.** Type acceptance still trusts the content type declared on the
   multipart part, which is client-controlled. What that can no longer do is change how a file is
   stored or served: the on-disk extension and the response's `Content-Type` are both derived from
   the validated type, and anything outside the whitelist is served as an attachment. Reading the
   actual file signature is the remaining step, and it belongs in the extracted module rather than
   inline in a route.

7. **Structured logging and error tracking.** `console.log` and a stats counter are not
   observability. Pino plus Sentry, with request IDs through the upload path.

---

## What is worth extracting

Three pieces of this system are general enough to live outside it. They are listed here as
design, not as published packages — when one is extracted and tested, it gets linked from here.

- **A document lifecycle state machine.** Dependency-free, no I/O: given a record and a clock,
  derive `idle → requested → overdue → received` and scan for expiring credentials. The whole
  idea is that these states are computed, never stored, so a flag can't contradict its date.
- **A vault for sensitive uploads.** Express middleware for accepting, storing and serving
  files that must never be public: type verified by signature rather than by what the client
  declares, generated filenames, path containment on every read, authenticated retrieval, and
  deliberate deletion as a first-class operation.
- **Role-guarded JWT for small teams.** Not another JWT library — the specific pattern of
  operator accounts configured as environment-provided bcrypt hashes, with verification and
  authorization as separate middleware, for systems with two to five operators and no reason
  to own a users table.

---

## Screens

Every screenshot is the running system with a seeded, fabricated dataset: invented names,
`@example.com` addresses, `555-01xx` phone numbers, and placeholder documents stamped
"SAMPLE — NOT REAL". **No real applicant information appears anywhere.**

### The hiring panel

| Compliance matrix | Candidate record |
|:---:|:---:|
| ![Compliance matrix](screenshots/06-compliance.png) | ![Candidate record](screenshots/08-candidate-record.png) |
| 15 documents × candidate, with per-document on-file percentages and the bottleneck called out | Derived document states — overdue, requested, expiring — and approval blocked on what is missing |

| Board | Interviews |
|:---:|:---:|
| ![Board](screenshots/05-board.png) | ![Interviews](screenshots/07-interviews.png) |

### The public site and the owner's panel

| Landing | City job page | Application documents | Owner dashboard |
|:---:|:---:|:---:|:---:|
| ![Landing](screenshots/01-landing.png) | ![City job page](screenshots/02-job-page.png) | ![Application documents](screenshots/03-application-documents.png) | ![Owner dashboard](screenshots/09-admin-dashboard.png) |

### Authorization, as output rather than assertion

Role separation is the claim most worth checking, so here it is as raw responses. Same route,
three callers:

```console
$ curl -o /dev/null -w '%{http_code}' -H "Authorization: Bearer $RECRUITER" /api/admin/messages
403  {"success":false,"error":"Forbidden: insufficient permissions."}

$ curl -o /dev/null -w '%{http_code}' -H "Authorization: Bearer $ADMIN" /api/admin/messages
200  {"success":true,"messages":[ ... ]}

$ curl -o /dev/null -w '%{http_code}' /api/admin/messages
401  {"success":false,"error":"No token provided."}
```

And the same recruiter token on a route its role *is* allowed to reach:

```console
$ curl -o /dev/null -w '%{http_code}' -H "Authorization: Bearer $RECRUITER" /api/admin/applications
200  {"success":true,"applications":[ ... ]}
```

401 for no token, 403 for the wrong role, 200 for the right one — decided by route middleware,
not by which buttons the frontend renders.

---

## Scope of my work

Sole developer. Architecture, backend, frontend, SEO, deployment and ongoing monthly
maintenance. The system is in production and is actively used to hire drivers.

**Spanish version:** [README.es.md](README.es.md)

**Contact:** Angelix Vásquez R. · [GitHub](https://github.com/AngelixVrobles)
