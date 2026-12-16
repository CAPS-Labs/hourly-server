# Hourly — Volunteer Time-Tracking API

Hourly is a volunteer time-tracking product: a mobile app for volunteers and the
server it talks to. **This repository is the server/API only** — the routes, the
business rules and the database. It is not the entirety of the Hourly system.

The only mobile client compatible with this server is the official app, also
named **Hourly**. Where the design doc says "the mobile app" or "the client", it
means that app; no other client is supported or designed for in the MVP.

A volunteer submits entries from the phone; a coordinator or administrator
reviews them according to the organisation's policy.

> **Note:** this README was written by the Codebuff coding agent, from
> `DESIGN_DOC.md`. A human-written README will replace it soon.

## Status: design phase

There is no application code yet — no `src/` directory, no routes, no database
schema in the repo. `DESIGN_DOC.md` (≈12,000 lines) is the project's only source of
truth: a living decision record, not a finished API specification. It holds
decisions D-001–D-092, the outstanding-decisions list maintained at the head of
§16, and a backlog of gaps never yet raised as B1–B20 in §17.

Read the design doc before writing any code. Most of what follows is a summary of
it; where the two disagree, the doc wins.

## Stack

| Concern | Choice |
|---|---|
| Language / runtime | TypeScript, Node.js 22 (`.nvmrc` pins v22.20.0) |
| HTTP framework | Express 5 |
| Modules | ESM (`"type": "module"`), path alias `#*` → `./src/*` |
| Database | PostgreSQL, one database per instance (D-069): add-fill-remove migrations behind a schema-version guard, a boot-time advisory lock, eight performance indexes and seven uniqueness rules; per-table constraints are in §16.37 |
| Tests | Vitest (with `@vitest/coverage-v8`) |
| Lint / format | ESLint 10 + typescript-eslint, Prettier |

```bash
npm install
npm run dev          # tsx --watch src/index.ts
npm run build        # tsc -p tsconfig.build.json
npm run type-check   # tsc --noEmit
npm run lint
npm run test:run     # vitest --run
```

`package.json` still declares `ISC` while `LICENSE` is GPL-3.0; the licence file
is authoritative.

## Deployment model

- **Each organisation runs its own instance and database.** The deployment is the
  tenant: identity is scoped to it and no organisation identifier appears in the
  API (D-050).
- **The only client is the official Hourly mobile app.** Every business route
  uses a bearer token; no cookies, no CORS, no browser session (D-056).
- Routes are versioned with a `/v1` prefix.

## Domain model in one pass

- **`User` and `Membership` are separate.** Membership carries the role: `volunteer`
  or `administrator`. Coordination is not a role — it is a `project_coordinators`
  grant on a specific project, and never an assignment type (D-051, D-070).
- **Project → Activity.** Projects are archived rather than deleted, and archive is
  reversible; volunteer assignments end at the archival instant and are not restored
  (D-041–D-043). An entry stores no `project_id` — its activity is its project claim,
  and `projectId` is derived on read (D-070).
- **Assignments are explicit.** No project time without one, and project-less entries
  are allowed only with a written description. An assignment's interval is two instants
  plus the organisation-zone dates they fell on, written once, and its read shape carries
  `id`, `volunteerId`, `projectId`, `startedAt`, `startsOn`, `endedAt`, `endsOn` and
  `endedBy` (the end fields are null until it ends): a timestamped entry must
  end by the boundary instant (within D-057's five-minute tolerance) and a duration-only
  entry may use the whole boundary date (D-084). A volunteer leaves at once by their
  own act, with no approval mode, and the project's active coordinators are told;
  removing someone is a separate act with its own authority (D-089).
- **Creating a project can need a second signature.** With the organisation's
  `projectCreationRequiresApproval` on, a volunteer creates a project by filing a
  request an administrator approves — the project is written on approval,
  `active`, with the requester as its first coordinator — while an administrator's
  own creation is never queued and carries no grant. The project table has no
  `pending` state, and the pending queue is badged for administrators while the
  setting is on (D-090, D-091).
- **No server-side timer.** The MVP has no timer resource or route; timing is a
  device-side stopwatch whose output is a pre-filled manual entry (D-048).
- **An entry** carries a client-generated UUID, an integer `version`, either
  `startedAt`/`endedAt` (UTC instants, second precision) or a work date plus
  `durationMinutes`, and a stored `durationSeconds`. Between 60 seconds and 24 hours;
  may cross midnight; one organisation time zone interprets local dates (D-046). The
  list order and date filters read a stored `local_anchor`, not a per-read derivation
  (D-069).
- **One status field**, `approvalStatus`: `pending`, `approved`, `rejected` or
  `not_required`, set at submission and changed only by a decision, a resubmission or
  a material edit. Drafts live on the device and never reach the server. Deletion is
  `deletedAt`/`deletedBy`/`deleteReason`, not a fifth status (D-044, D-058, D-063).

## Conventions already settled

- **Errors** use the custom envelope with a machine-readable `code` (§16.4), e.g.
  `409 VERSION_MISMATCH`, `409 DATE_NOT_ELIGIBLE`, `409 INVALID_TRANSITION`,
  `401 UNAUTHENTICATED`, `413 EXPORT_TOO_LARGE` — and the field codes those
  statuses carry, listed with their path in `details.errors[]`, such as
  `400 VALIDATION_FAILED` carrying `DATE_IN_FUTURE`.
- **Lists** all share `{ items, nextCursor, pageSize }` with a fixed keyset order and
  an opaque signed cursor; no `total` in any list body (D-037, D-038, D-040, D-054).
- **Writes** return the changed resource; creates are `201` + `Location`, replays
  `200`, and deletion is the only `204`. No mutation returns counts (D-055).
- **Concurrency**: optimistic on `version`; a stale write gets `409` with `current`
  and `changedFields` and is re-applied by hand (D-049, D-061).
- **Auth**: no password. An administrator issues a single-use enrollment grant — twelve
  Crockford characters or a QR, 48 hours, five attempts — redeemed once per device at
  `POST /v1/auth/enroll`; a join ticket at the room and an administrator-approved rejoin
  are the other ways in (D-078–D-081). The session is a 30-minute access token over a
  single-use rotating refresh token with a 120-second replay grace, 180-day idle /
  400-day absolute limits, and revocation that lands on the next request (D-056, D-078).
- **API versions**: changes inside `/v1` are additive only; a breaking change is a new
  major path served beside it, and `/v1` is retired by a project release no earlier than
  12 months after the app release that speaks its successor, signalled with `Deprecation`
  and `Sunset` and afterwards answering `410 API_VERSION_RETIRED`. Clients ignore unknown
  response members; servers refuse unknown request members as `UNKNOWN_FIELD` (D-083).
- **Load control**: 300 requests/min per user, 60/min per address, 1 MiB body cap,
  server-minted `X-Request-Id` on every response (D-053).
- **Also specified**: an insert-only audit trail (`GET /v1/audit-log`, D-067), in-app
  notifications written in the act's own transaction (D-068), a change feed at
    `GET /v1/sync` keyed by a per-organisation `changeSeq` (D-064), self-service
export at `GET /v1/me/export` (D-052), and caller-scoped badge counts at
  `GET /v1/me/counts` — three integers, plus a fourth for an administrator's
  pending project-creation requests while the setting is on (D-076, D-091).
- **Import**: `POST /v1/imports` takes a CSV of time entries against members,
  projects, activities and assignments that already exist. Administrators only;
  every row is checked by the routes' own rules; the whole file applies or none of
  it does, with a dry run; duplicates are refused by file fingerprint and by content;
  one `import` audit row records the file and none per row (D-075).
- **Erased members** are pseudonymised, not deleted: the user row becomes
  "Former member" at one sentinel address while the work and its history stay intact
  (D-071).
- **Reports** count `approved` and `not_required` entries, summed at read time with
  weeks starting Sunday; the report route takes `format=json|csv`, streaming at most
  100,000 rows and refusing anything larger before the first byte (D-066, D-074).
- **Retention**: sessions are deleted 30 days after they end; notifications a month
  after being read, or at the organisation's mailbox window when unread (1–24 months,
  default 12). The record and the audit trail are never deleted. A daily in-process
  sweep at 03:00 organisation time enforces it (D-072, D-073).

## Still open

- **Contract drafting itself** — §17's backlog is closed, so the drafting work is
  §15.12 item 29: endpoint paths, HTTP methods, DTOs, validation rules and error codes.
- **No Contract gate remains.** The last, policy changes on pending work (24), is settled
  by D-088: the policy at submission governs, a change splits the queue by that instant,
  and nothing pending is auto-approved, rejected or cancelled. Assignment boundaries are
  D-084, departure's effect on pending requests D-085, the removal act D-086, the
  profile — two fields, edited by their owner at `PATCH /v1/me` — D-087, and
  project-creation approval, whose request table replaces the pending project the
  record once described, D-090; the fourth badge, an administrator-only count of
  pending project-creation requests, absent while the setting is off, is D-091;
  and the last coordinator of a project, whose removal is refused by a count
  rather than confirmed by a client, is D-092.
- **Item 31's other half**: the `/v1` compatibility and deprecation policy is decided
  (D-083), but security controls, deployment, backups and monitoring are still open — they
  are flagged `Launch`, so they gate real data rather than the contract.
- **B3 — timer semantics**: deferred, not resolved; it returns only if a server timer
  is added back.

---

Written by Buffy (the Codebuff coding agent) from `DESIGN_DOC.md` at D-092. No code has been reviewed against this summary.
