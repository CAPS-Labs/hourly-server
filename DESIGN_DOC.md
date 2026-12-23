# Hourly — Volunteer Time-Tracking API

## Design Decision Record and Structural Specification

**Document status:** Living design record --- not a finalized API
contract\
**Version:** 0.1\
**Prepared:** 25 October 2026\
**Last updated:** 23 December 2026 (D-093)\
**Audience:** Project owner and contract drafters, then implementers\
**Scope:** Structural decisions made during API-design discussions,
accepted recommendations, provisional proposals, and unresolved
questions.

------------------------------------------------------------------------

## 1. Purpose and status conventions

This document records the decisions made so far for a mobile application
that lets volunteers record time for volunteer organizations. It is
intended both as a durable record of design reasoning and as a practical
reference for future API, database, and client implementation.

**Clarified 28 November 2026 — this record specifies one part of a larger
product.** Hourly is a software solution for volunteer time tracking,
comprising an official mobile app and the server that app talks to. This
document, and the repository that holds it, specify the backend only: the
API, its rules and its database. The backend is not the entirety of the
Hourly system, and it is not a general-purpose service. The only mobile
client compatible with this server is the official app, which is also
named Hourly; wherever this record says "the mobile app" or "the client",
it means that app and nothing else.

It is **not** a complete API specification. Exact routes,
request/response schemas, database migrations, authentication flows,
error formats, and the full synchronization protocol have not yet been
finalized.

### 1.1 Decision-status labels

Each item is marked using these labels:

-   **Confirmed decision** --- explicitly chosen by the project owner.
-   **Accepted recommendation** --- a recommendation was explicitly
    accepted.
-   **Provisional proposal** --- suggested during discussion but not yet
    accepted or fully specified.
-   **Under consideration** --- discussed, but not adopted.
-   **Open question** --- a decision remains to be made.
-   **Deferred** --- intentionally postponed until a later design stage;
    "deferred --- not MVP" means postponed beyond the MVP, not rejected.
-   **Future enhancement** --- a possible later feature that is not part
    of the MVP requirements.

This is the only list of these labels. Sections 15 and 16 apply it rather
than restating it.

A recommendation is not treated as a settled requirement merely because
it appears in this document. Where a rule has a confirmed default but is
intended to be configurable, both facts are recorded.

### 1.2 Important design principle

The API server is authoritative for access control, validation, policy
enforcement, and final synchronization decisions. The mobile app can
validate inputs and record work while offline, but client-side checks do
not replace server-side enforcement.

------------------------------------------------------------------------

## 2. Product scope and architecture

### 2.1 Product purpose

**Confirmed decision:** The product is a time-tracking app for volunteer
organizations. A mobile app records time and synchronizes records with a
central server for the relevant organization.

**Confirmed 24 November 2026 (D-056, §16.23) — the MVP has one client, the native mobile app.** That app is the official Hourly client, and the server described here is its whole backend; neither the app nor this backend is the entirety of the Hourly product (§1). No browser client is planned for the MVP and the API is not designed for one. Every client constraint in this record is therefore a phone's constraint: a device that is carried, that loses signal, that locks and unlocks, and whose storage is the operating system's secure store. The consequences are recorded where they bite — no cookie, no CSRF protection and no CORS headers (§16.23), tokens in the Keychain or Keystore (§16.23), and a sync queue that survives a rejected sign-in (§7.1). A browser client later is an additive decision, not a change to this one.

The MVP supports: - Manual time entries, in both established forms:
exact start and end timestamps, or a work date plus total duration. - A
device-local stopwatch that times work and pre-fills a timestamp entry,
which the volunteer may edit and submit. - Project and activity
categorization. - Project-less time entries under a
description requirement. - Offline recording and later
synchronization. - Volunteer, coordinator, and
organization-administrator roles. **Amended 23 November 2026 (D-051,
§16.18):** the roles are volunteer and administrator only; coordination is
a per-project grant, not a role. - Configurable organization-level
policies for selected workflows.

**Amended 22 November 2026 (D-048, §16.15):** timer-based entries are
out of the MVP. There is no server-side running timer, no timer start or
stop route, and no timer state on the server. The stopwatch runs on the
device and produces a pre-filled manual entry; everything the server
receives is a submitted manual entry.

### 2.2 Server and database per organization

**Confirmed decision:** Each organization has its own server and
database.

Consequences: - An organization's API and database form its own
operational boundary. - A request is made against the relevant
organization's server. - The server validates authorization against that
organization's data and current policies. - Provisioning, deployment,
upgrades, monitoring, backup, and recovery may need to be repeated or
automated per organization. - A central identity provider, if one is
chosen later, would be a separate design decision and would not
eliminate the need for organization-specific authorization checks.

**Confirmed from the client side 23 November 2026 (D-050, §16.17):** the app
ships with no built-in server address. A new installation asks for the
person's email address and the organisation's Hourly web address, and that
address is how the connection is established and maintained.

### 2.3 Multi-organization accounts

**Confirmed decision:** Multi-organization account support is postponed
from the MVP.

**Confirmed structural choice:** Even for the MVP, `User` and
`Membership` are separate concepts. This avoids tying a person's account
identity permanently to one organization's role or approval state and
leaves a path to future multi-organization support.

**Implication:** The MVP can still enforce one organization membership
per person in practice, without collapsing user identity and membership
into one resource.

**Clarified 23 November 2026 (D-050, §16.17):** an account exists on
exactly one instance. The same person at two organisations holds two
unrelated accounts — separate credentials, separate memberships, separate
histories — with no linking, no shared login and no cross-instance lookup
in the MVP.

### 2.4 Client/server boundary

**Established design direction:** The mobile app must not connect
directly to PostgreSQL. It communicates with the organization's API, and
the API performs authorization, validation, business logic, and database
operations. The client on the other side of that boundary is the native
mobile app — the official Hourly client, and only it (§1, §2.1, D-056):
nothing in this record specifies a browser-facing contract.

The exact backend stack for this specific project has not been
reconfirmed as part of this decision record. TypeScript, Express, and
PostgreSQL have been discussed in the user's broader development
context, but the final implementation stack for this app remains **not
explicitly confirmed here**.

------------------------------------------------------------------------

## 3. Authentication, enrollment, and membership

### 3.1 Authentication method

**Resolved 28 November 2026 (D-078, §16.45) — there is no credential.** An
administrator issues a single-use enrollment grant, shown as a QR code or read
aloud as twelve characters. Whoever redeems it on a device receives a session
and never authenticates again until the device changes. Nothing is remembered,
nothing is delivered by email, and no third party is involved.

**Superseded 28 November 2026.** This section previously deferred the choice,
and D-056 then settled the session machinery around it. Both notes are kept for
the reasoning they record: the session layer is unchanged, and what follows is
the history of how the credential question was framed before D-078 answered it.
A password, a one-time code, a sign-in link and an external provider were each
taken up and rejected (§16.45).

**Partly resolved 24 November 2026 (D-056, §16.23):** the *session
machinery* is settled — bearer tokens on every business route, a 30-minute
access token, a single-use rotating refresh token with a 90-day idle and
180-day absolute limit, server-side revocation checked on every request,
and no cookie, CSRF protection or CORS because there is no browser client.
What remains open here is the **credential itself**: password, one-time
code, sign-in link, or an external provider. D-056 is written so that the
answer does not change it, with one exception: its rule 10 ("changing the
credential ends the other sessions") applies to whichever credential is
chosen.

Options discussed: - Email and password. - Passwordless email using a
one-time code or sign-in link. - External identity provider such as
Google or Microsoft. - A managed authentication service versus
self-managed authentication infrastructure.

**Superseded 28 November 2026 (D-078, §16.45).** The owner set four
requirements for whatever replaced this list — nothing to remember, a simple
sign-in, the lowest possible cost, and no third party where avoidable — and
none of the four options survives them: a password is a secret to remember;
passwordless email needs outbound mail the record does not have (§15) and is
the one channel NIST prohibits for authentication; an external provider and a
managed service are third parties. The chosen alternative is an
administrator-issued enrollment grant.

Future comparison should consider: - Implementation complexity and
security responsibility. - Ongoing service and infrastructure costs. -
How authentication is provisioned across separate organization
servers. - Account recovery and email verification. - Mobile secure
storage and token/session lifecycle. - Offline use and what happens when
credentials expire while the device is offline. - Provider dependency
and the effect of outages or pricing changes.

**Answered for the session layer by D-056 (§16.23):** mobile secure
storage, the token and session lifecycle, and what happens when credentials
expire while a device is offline — synchronisation pauses and the queue is
preserved. All of the items above are now answered (§16.45, D-078); the list is kept as the checklist the credential decision was tested against.

**Important:** Authentication answers "who is signing in?" Authorization
answers "what may that person do?" A valid login alone must not grant
access to organization data.

### 3.2 Self-registration exists, and it can reach nothing

**Confirmed 28 November 2026 (D-079, §16.46) — self-registration returns, in one
shape.** A person with no identity at any organisation, shown a join ticket in a
room, may create an account and a `pending` membership in that organisation. The
account is theirs: they type their own display name and address, and the session
the registration mints reaches their own waiting state and nothing else — no
project, no entry, no list, no report — until an administrator approves the
membership. **Amended 28 November 2026 (D-079, §16.46):** the paragraph below,
which says no route creates an account, is superseded a second time, and
deliberately. D-078 removed self-registration to remove the approval queue; the
queue is back, because the alternative is an administrator typing twenty accounts
at a door, and a room code is what makes the queue cheap.

**Confirmed decision, superseded 28 November 2026 (D-078, §16.45).** The
original decision — that users may self-register, after which an organization
administrator approves or rejects their membership — no longer holds. **An
account is created by an administrator, and the person receives a single-use
enrollment grant (§16.45). There is no route by which anyone creates their own
account**, and membership approval and the issue of that grant are one act, so
a pending membership never coexists with a session.

~~Conceptual flow: 1. The person registers against a particular
organization's server. 2. The account/profile is created and any required
email verification is completed. 3. The organization membership remains
pending. 4. An administrator approves or rejects the membership. 5. Approval
activates the person's organization access under an assigned role.~~

**Superseded 28 November 2026 (D-078, §16.45).** Steps 1–4 describe a flow
that did not exist between D-078 and D-079. In its place: the administrator creates the account and
approves the membership, then issues an enrollment grant; the person redeems it
on their device, which mints the session. There is no email verification step,
because the address is never a delivery channel. The precise point at which
the account is created is now fixed — at the administrator's act, before the
person touches the device — and the registration endpoints are the grant
routes in §16.45. **Partly reinstated 28 November 2026 (D-079, §16.46):** steps
1, 3 and 4 above return as written — the person creates the account, the
membership stays pending, an administrator approves or rejects it — with step 2's
email verification struck for good, and with a join ticket in front of step 1 so
that the person must have been in the room when the door was open.

**Security requirement:** A pending membership must not provide access
to protected organization records or time-entry operations merely
because the person can authenticate.

**Enforced 28 November 2026 (D-079, §16.46):** `pending` is now a membership
status, and every authorisation predicate in this record tests
`status = 'active'`, so a pending member's session is refused by the same checks
that refuse a removed one. The requirement is a property of the row rather than a
promise made by each route.

**Resolved 28 November 2026 (§16.44, D-077):** the trusted initial setup is
an installation command run at the instance's own shell before the server
first serves. It writes the organisation row, one user and one active
`administrator` membership in one transaction, refuses once an administrator
exists, and leaves no audit row because an installation has no authenticated
caller. It creates no credential. **Amended 28 November 2026 (D-078, §16.45):** the
credential for the administrator that command creates comes from a second
console command, `hourly enroll grant <email>`, run from the same shell; an
enrollment grant is never created by installation, so a fresh instance holds no
credential until someone who already has shell access asks for one.

### 3.3 User and Membership are separate resources

**Accepted recommendation:** Store account identity separately from the
person's relationship with an organization.

Conceptual responsibilities:

-   `User`: person-level account and profile data.
-   `Membership`: organization relationship, role, membership approval
    status, and related membership lifecycle information.

A membership---not a profile field on `User`---is the appropriate place
for organization role and approval status.

Illustrative relationship:

``` text
User
  |
  | one or more memberships over time / in a future multi-org design
  v
Membership
  |
  +-- organization-specific role
  +-- membership approval status
  +-- membership lifecycle
```

The actual database keys and whether a user record is globally shared or
stored only in an organization's database depend on the eventual
identity architecture. That has not been decided.

### 3.4 Profile fields and names

**Confirmed decision:** First and last names are stored as separate
values. They are concatenated for display and reporting.

Illustrative API representation:

``` json
{
  "firstName": "Alex",
  "lastName": "Morgan",
  "displayName": "Alex Morgan"
}
```

The database should store `firstName` and `lastName`; `displayName` is
derived rather than maintained as an independent source of truth. An API
may return the derived display name for convenience.

**Superseded 29 November 2026 (§16.54, D-087):** there are no `first_name` or
`last_name` columns. The table stores one `display_name`, which is what every
route already reads and writes; a name derived from two parts would be a second
source of truth for one label, and nothing in the record reads a part on its own.

Names should not be validated under an unnecessarily restrictive naming
convention.

**Initial profile-field proposal:** Email address and first/last name
were proposed as required profile information; phone number was proposed
as optional. The final required/optional field list has not been
formally confirmed. Avoid collecting personal data without a product
need.

**Settled 29 November 2026 (§16.54, D-087):** two required fields — a display
name and an address — and nothing else. The phone was not adopted, and no
optional field ships in the MVP.

### 3.5 Profile and membership permissions

**Accepted recommendation:** The default policy is that users may edit
their own first and last names, but cannot change their own role or
membership approval status.

**Settled 29 November 2026 (§16.54, D-087):** a member edits their own display
name and address at `PATCH /v1/me`, and nothing else about themselves; an
administrator edits neither, and no role or status is reachable through a
profile update.

**Accepted recommendation:** Email-address changes should use a separate
verification process.

**Superseded 29 November 2026 (§16.54, D-087):** there is no verification
process, and nothing to build one with — the instance has no outbound channel
and never sends anything to an address (D-078 rule 11; D-079 rules 8 and 13).
An address change is a claim like registration's, refused only when a live
account already holds it.

The project owner specified that the current profile policy should be
the default, with settings administrators can adjust. The following
distinction is important:

-   Ordinary profile-editing permissions can be configurable at
    organization level.
-   A user must not be able to grant themselves a role or approve their
    own membership through a profile update.
-   Email verification remains a recommended security safeguard; the
    exact extent to which an administrator may configure this process is
    not fully specified.

Illustrative policy settings (names are examples, not finalized API
fields):

``` json
{
  "allowSelfServiceNameChanges": true,
  "requireEmailVerificationForEmailChange": true
}
```

------------------------------------------------------------------------

## 4. Roles and authorization

### 4.1 Roles in the MVP

**Confirmed decision:** The MVP has three roles: - `volunteer` -
`coordinator` - `organizationAdministrator`

A person's role is associated with their organization membership, not
simply their global account identity.

### 4.2 Volunteer permissions

A volunteer generally: - Manages their own profile, within organization
policy. - Creates and manages their own time entries, subject to
lifecycle and approval rules. - Requests assignment to active
projects. - Can resolve their own time-entry conflicts by default,
subject to the organization setting. - Cannot change their own role or
approve their own membership.

### 4.3 Coordinator permissions

**Accepted recommendation and confirmed project-scope model:**
Coordinators manage work in projects to which they are assigned. They do
not automatically have organization-wide authority over a volunteer
merely because that volunteer has a coordinator relationship somewhere
else.

The project owner clarified the intended model: - A coordinator is
assigned to a project. - Multiple volunteers may be assigned to that
project. - The coordinator manages those volunteers' work **as it
relates to that project**.

A coordinator's authority therefore depends on the relevant project
assignment and requested action. A role check alone is insufficient.

A coordinator may, within their remit: - Manage projects and
activities. - Review or approve assigned volunteers' entries, subject to
approval rules. - Resolve conflicts for assigned volunteers, subject to
the eventual conflict-resolution permission model. - Manage project
assignments within the permissions ultimately defined.

**Resolved 18 November 2026:** within their remit, a coordinator may archive projects and activities, and an organization administrator may archive anything in the organization. No administrator approval step (§16.6, D-041).

**Confirmed 26 November 2026 (§16.32, D-065):** editing or deleting
another member's entry is coordinator authority only while the organisation's
`coordinatorsMayEditOrDeleteEntries` setting is on, and its scope is the entry's
project rather than the author's current assignment. An organization
administrator may always edit entries in their organization — the setting
does not apply to that role — and a volunteer may always edit their own.

### 4.4 Organization-administrator permissions

Organization administrators have organization-wide authority. The
discussed responsibilities include: - Approving memberships and managing
them. - Assigning and changing roles. - Managing
organization-level settings. - Managing organization-wide projects,
activities, and assignments. - Reviewing entries and resolving conflicts
across the organization.

The exact administrative permission matrix still needs to be formalized.

### 4.5 Authorization must be enforced by the server

The API must check both the user's role and the relevant resource scope.
For project-related work, it must verify the coordinator's project
assignment and the volunteer's assignment to that project.

Example: - Coordinator A is assigned to Project X. - Volunteer B is
assigned to Projects X and Y. - Coordinator A may manage B's work on X
within the applicable permissions. - Coordinator A does not
automatically gain authority over B's work on Y.

A time entry with no project association is not automatically within a
coordinator's authority. Organization administrators retain
organization-wide access.

------------------------------------------------------------------------

## 5. Projects, activities, and assignments

### 5.1 Project/activity hierarchy

**Confirmed decision:** Projects contain multiple activities. Each
activity belongs to one project. A time entry can reference an activity.

Conceptual model:

``` text
Project
  └── Activity (one or more)
        └── TimeEntry references an Activity when categorized
```

**Confirmed decision:** Coordinators and organization administrators can
create and manage projects and activities.

**Confirmed decision:** When a project or activity ends, it is archived,
history is retained, and new entries against the archived item are
prevented.

Archiving is a reversible status change, not a deletion: it ends volunteer
assignments at a dated boundary (§16.9, D-042) and can be undone by the same
authority (§16.10, D-043). The exact status vocabulary remains to be designed.

### 5.2 Explicit project assignments

**Confirmed decision:** Volunteers may log project-based time only for
projects to which they have been explicitly assigned. Assignment is not
inferred from an existing time entry.

**Confirmed decision:** Users should be able to request or make their
own project assignments, subject to an organization-wide approval
setting.

**Accepted recommendation:** For the MVP, any volunteer with an approved
organization membership may request assignment to any active project.
Project-specific eligibility restrictions are deferred.

### 5.3 Assignment approval

An organization-level setting controls whether self-assignment: - Takes
effect immediately; or - Remains pending until approved by a coordinator
or administrator with appropriate authority.

A pending assignment does not grant permission to record valid project
time.

The exact API fields, default setting value, and approval-routing rules
are not yet specified. Do not assume that a pending assignment is
active.

Illustrative setting (field name not finalized):

``` json
{
  "requireProjectAssignmentApproval": true
}
```

### 5.4 Leaving a project

**Confirmed decision (replaced 29 November 2026 — §16.56, D-089):** a
volunteer may leave a project at once, at their own hand: the assignment
ends at the instant of the act, with no approval, no request and no
organisation setting. Removing someone from a project is a different act,
performed by a coordinator or an administrator under §15.3.4.

The two-mode requirement this section used to state — self-service or
coordinator approval, chosen by an organisation setting, with a pending
departure request that "does not end the assignment" — is **withdrawn**,
not deferred. §16.56 records why, and what stands in its place.

A departure is announced to the project's coordinators: one `ASSIGNMENT_ENDED`
row for each active grant on the project, written in the departure's own
transaction with the recipients resolved at that instant (D-068 rules 2 and
4). The volunteer's own act notifies nobody else — D-068 rule 4 excludes the
actor, so a volunteer who also coordinates the project they are leaving is not
told about it. A removal raises `ASSIGNMENT_ENDED` to the person removed.

### 5.5 Historical time after departure

**Confirmed decision:** Leaving a project does not remove the ability to
submit time that was worked before the departure. Time for work after
the effective departure boundary must be prevented.

The project owner accepted recording an effective assignment end
date/time and chose an **inclusive departure date**.

Rules: - **Timestamp-based entries:** Work must end at or before the
assignment's effective end time. - **Duration-only entries:** The work
date may be the departure date or an earlier date. - An entry
synchronized after departure can still be eligible if its work period
falls within the allowed period. - An entry dated after departure must
not be accepted as valid project time. - Corrections must be revalidated
against assignment history. - Historical entries must remain intact.

Example: If an assignment ends effective 25 October at 5:00 PM, a
timestamp-based entry ending at 4:30 PM that day is eligible. An entry
ending at 5:30 PM is not. A duration-only entry dated 25 October is
eligible, subject to other rules.

**Open detail:** The precise meaning of "effective end time" must be
consistent with the assignment's time zone and timestamp model. The
inclusive date rule is clear, but timezone representation and boundary
storage are not yet designed.

**Resolved 29 November 2026 (§16.51, D-084):** the boundary is an instant with
the organisation-zone date it fell on written once beside it. A timestamped
entry must end at that instant or before it, within D-057's five-minute clock
tolerance; a duration-only entry may use the whole of that date, which is the
inclusive rule above with a column behind it. The start is bounded the same
day-level way, because an approval is not a work boundary.

### 5.6 Archival and assignment closure

**Confirmed decision:** Archived projects and activities retain
historical records and do not accept new time entries.

**Resolved 18 November 2026 — authority (§16.6, D-041) and effects (§16.9, D-042):** coordinators may archive projects and activities within their remit, administrators anything in the organization, with no approval step. Archiving then ends volunteer assignments at the archival instant, cancels pending assignment requests, keeps pending time entries reviewable, accepts work dated before the instant, and stops running timers, keeping their elapsed time as a pre-filled draft on the volunteer's device (§16.11, D-044); the timer half is superseded by D-048 (§16.15), the MVP having no server timer. Coordinator assignments survive so the project can be restored.

**Restore resolved 18 November 2026 (§16.10, D-043):** archiving is reversible. Restoring returns the project, and the activities archived with it, to active. Volunteer assignments stay ended and must be re-established. The archived interval stays in the record, so work dated inside it remains ineligible.

### 5.7 Project-less time entries

**Confirmed decision:** Project-less time is permitted, but a written
description of the activity is mandatory.

Implications: - A project-less entry has no project/activity
association. - The server validates that the required description is
present and meaningful according to a validation rule still to be
defined. - The entry remains identifiable as project-less in reports. -
A coordinator does not automatically gain authority over a project-less
entry; organization administrators retain organization-wide access. - Unsubmitted drafts stay on the device (§16.11, D-044), but the server
must not accept an invalid project-less entry as a valid completed
submission. -
The API should return a structured validation error so the user can
correct it.

**Open detail:** It has not been decided whether the mandatory activity
description is a separate field from optional notes or whether one
description field will serve both purposes.

Illustrative representation:

``` json
{
  "projectId": null,
  "activityId": null,
  "activityDescription": "Helped prepare materials for the volunteer orientation",
  "notes": null
}
```

This is illustrative only. The field names are since settled: the entry's free-text field is `notes`, and a project-less entry carries a `description` in place of an activity (§16.37, D-070).

### 5.8 Assignment changes and offline devices

The server must evaluate a submitted entry against the authoritative
assignment history, not merely the client's cached project list or
assignment state.

If an offline device submits an entry against a project whose assignment
is no longer active: - Preserve the submitted record. - Validate its
work date/timestamps against the effective assignment end boundary. -
Allow eligible historical work through normal validation and approval. -
Reject or flag work outside the allowed period using a structured
result. - Do not silently discard local work.

The final conflict/rejection workflow for such entries remains to be designed.

**Answered 25 November 2026 (§16.27, D-060):** the record is preserved on
the device, not on the server. An ineligible work date is refused
`409 DATE_NOT_ELIGIBLE` (§16.24, D-057); the client keeps the submission
in a visible blocked state with the code, message and request id, and the
volunteer corrects and resends it. Nothing is stored for a refused
submission, and nothing is discarded silently.

------------------------------------------------------------------------

## 6. Time-entry model and lifecycle

### 6.1 Entry creation modes

**Confirmed decision:** The MVP supports both timer-based and manual
time entries.

**Superseded in part 22 November 2026 (D-048, §16.15):** the MVP has no
timer-based entries and no server timer. Entry creation is manual only,
in the two forms below, optionally pre-filled by a device-local
stopwatch. "Both" no longer describes the MVP; the two manual forms
stand unchanged.

Manual entry supports two forms: 1. Exact start and end timestamps. 2. A
date plus total duration, without exact timestamps.

The server must not fabricate start/end timestamps for duration-only
entries.

### 6.2 Conceptual time-entry fields

The following is a conceptual field inventory, not a finalized schema:

-   Entry ID.
-   Volunteer/membership reference.
-   Optional activity reference.
-   Start timestamp, when applicable.
-   End timestamp, when applicable.
-   Work date and duration for duration-only entries.
-   Required activity description for project-less entries.
-   Optional notes.
-   Approval status.
-   Conflict status or conflict references.
-   Deletion: `deletedAt`, `deletedBy` and `deleteReason` — a timestamp
    rather than an enum value, set by the delete route (§16.30, D-063).
-   Creation and update timestamps.
-   Audit history or audit-history references.

Exact nullability, identifiers, enum values, and timestamp conventions
remain to be designed.

### 6.3 One running timer per volunteer

**Confirmed decision:** A volunteer may have only one accepted running
timer at a time.

**Superseded 22 November 2026 (D-048, §16.15):** with no server timer in
the MVP there is no running timer to constrain, so nothing here is
implemented — no constraint, no timer row, no route. The rule and its
atomicity requirement are kept for a release that adds server-side
timers. The reconciliation of competing offline timers it describes
belongs with §7.4, which is deferred with it.

The server must enforce this atomically using a database constraint or
transaction-safe equivalent. An application-layer "check then insert"
without concurrency protection is not sufficient.

Because offline devices can independently start timers, the server
cannot guarantee that two devices never create competing local timers.
Instead, it must reconcile the conflict when they sync.

### 6.4 Overlapping entries

**Confirmed decision:** Overlapping time entries are allowed, but they
trigger a warning or review rather than being silently rejected.

The server should repeat overlap validation even if the client has
already warned the user. The exact severity, review workflow, and any
organization settings for overlap handling are not finalized.

For duration-only entries, precise overlap detection is limited because
there are no exact start/end timestamps.

### 6.5 Timing source of truth

-   Timestamp-based entries use start and end timestamps as the source
    of truth; the server calculates duration.
-   Duration-only entries use a date and total duration; the server must
    not invent precise timestamps.
-   A running timer has a start timestamp and no end timestamp until
    stopped.
-   Timezone handling, daylight-saving behaviour, rounding, and duration
    precision need a later explicit decision.

### 6.6 Conceptual lifecycle and approval

The following lifecycle is a **provisional model**, not a finalized
state machine: - Running → completed. - If approval is required:
completed/submitted → pending → approved or rejected. - If approval is
not required: validated entries may become auto-accepted or
`notRequired`. - A rejected entry may be corrected and resubmitted.

Approval status should be separate from entry lifecycle and conflict
status. Resolving a conflict does not automatically approve hours.

**Superseded 24 November 2026 (§16.25, D-058):** the state machine is
settled. `approvalStatus` is `pending`, `approved`, `rejected` or
`not_required` (the provisional `notRequired`), an entry has no lifecycle
axis, and the transitions and their guards are in D-058.

**Confirmed decisions:** - Organization-wide approval configuration
controls the default approval policy. - Entries follow the current
organization policy by default. - Administrators can adjust relevant
settings. - Volunteers can correct rejected entries and resubmit them. -
Prior rejection/approval history should be retained, not overwritten. -
Material changes to approved entries that affect hours or substantive
details should trigger reapproval when the policy requires it; prior approval should remain in audit history. **Implemented 24 November
2026 (§16.26, D-059):** the field list that makes a change material, and
the immediate return to `pending`.

**Open questions:** - ~~Must volunteers explicitly submit completed entries for approval, or are they submitted automatically?~~ Resolved 22 November 2026: submission is explicit — finishing work produces a draft, not a submission (§16.11, D-044). - What precisely counts as a material change? - ~~What happens to pending entries when the organization approval policy changes?~~ Resolved 22 November 2026: the policy in force at submission governs, and a change applies only to later submissions (§16.12, D-045). - Who may approve which categories of entries, and can coordinators approve entries for work that is not associated with their project? **Resolved 23 November 2026 (D-051, §16.18):** no. A coordinator's authority is confined to projects they coordinate, an entry is reviewed by an active coordinator of its project other than its author or by an administrator, nobody approves their own entry, and project-less entries are administrator-only.

------------------------------------------------------------------------

## 7. Offline synchronization

### 7.1 Offline support is a requirement

**Confirmed decision:** The mobile app must be able to record time while
offline and synchronize it later.

The client should use local persistence and a durable sync queue. The
server remains authoritative for accepted state.

The client must also download server-side changes; synchronization is not only uploading local changes. **Answered 25 November 2026 (D-064, §16.31):** the mechanism is a monotonic `changeSeq` and a pull feed of the caller's own entries, deletions included, and nothing a role grants is held on the device.

**Amended 24 November 2026 (D-056, §16.23):** a session that has ended —
expired, revoked or replaced — pauses synchronisation and asks the person to enroll again.
It never clears the outbox. The queue is a local record of work already
done, and losing it to an authentication error would punish the offline
support this section requires.

### 7.2 Stable identifiers and idempotency

**Confirmed decision (D-049, §16.16) — 23 November 2026:** Client-created
records use stable client-generated UUIDs, and the API makes retrying a
sync operation idempotent so that a network retry does not create duplicate
entries.

This is especially important because mobile requests can fail after the
server has committed a change but before the client receives the
response.

The mechanism is fixed in §16.16: the entry's own id is the deduplication
record, and an integer `version` guards concurrent edits. There is no
`Idempotency-Key`, no retention window, and no request contract beyond the
resource body itself.

### 7.3 Sync validation

When the client reconnects, the server revalidates each change against
current authoritative information, including: - Membership status and
authorization. - Current organization settings. - Project/activity
archive status. - Project assignment state and assignment history. -
Time-entry timing and overlap rules. - Approval and conflict-resolution
permissions.

A client-side validation result is not sufficient because the device may
have stale data.

### 7.4 Concurrent offline timers

**Deferred 22 November 2026 (D-048, §16.15):** there are no server
timers in the MVP, so this section does not describe MVP behaviour. What
remains is the duplicate: the same shift timed on two devices and
submitted twice, which is an overlap and is handled as an advisory
conflict (D-047). This section applies again only if server timers
return.

**Confirmed decision:** If two competing timers are created offline, the
first timer accepted by the server wins. The competing timer is
preserved and flagged for resolution.

Important qualification: "first server-accepted" means the order in
which the server accepts/processes the timers; it does not prove which
timer reflects the real-world chronological start. The competing entry
must remain visible and correctable.

The server should not silently discard the losing entry. The exact
ordering rule, transaction strategy, and conflict response schema remain
to be designed.

### 7.5 Conflict resolution permissions

**Confirmed decision:** By default, volunteers can resolve their own
time-entry conflicts, and administrators can resolve conflicts. An
organization administrator can disable volunteer conflict resolution
through an organization-level setting.

**Provisional proposal:** Coordinators may be allowed to resolve
conflicts for volunteers assigned to projects they manage. This was
suggested, but the precise permission model has not been fully
confirmed.

Resolution options discussed: - Correct the entry. - Keep the entry as
valid work, subject to overlap and approval rules. - Mark the entry
erroneous so it is excluded from valid time totals while audit history
is retained.

Conflict resolution should record the actor, time, relevant changes, and
reason where applicable.

An offline resolution can be queued locally, but the server must
authorize it at sync time. If permission is denied, the request and
record should be preserved and the client should be told; it must not
silently delete the request or entry.

**Answered 25 November 2026 (§16.27, D-060):** "preserved" means held on the
device. A permission denial is `403`, a refused-correctable outcome: the
stored record is untouched, the request stays in a visible blocked state
with its `code`, `message` and `X-Request-Id`, and it is resent once the
cause is corrected. The server keeps no copy of a refused request.

### 7.6 Separate business state from synchronization state

**Established design direction:** Business state (such as
running/completed, approval status, and conflict status) should be kept
separate from local synchronization state.

Sync state is primarily client-side---for example, queued, sending, or
synchronized---while the server retains the authoritative business
record and relevant conflict/audit history.

A giant all-purpose `/v1/sync` endpoint has not been selected. Synchronization endpoints and protocol should be designed after the domain resources and operations are clearer.

**Answered 25 November 2026 (D-064, §16.31):** the giant endpoint is still not selected. The download half is one narrow feed ordered by a change counter, scoped to the caller's own entries; the upload half is the ordinary routes replayed. Business state and sync state stay separate.

------------------------------------------------------------------------

## 8. Organization settings and policy enforcement

### 8.1 Organization-level configuration

**Confirmed design direction:** Relevant policies should have an
organization-wide default and administrator-adjustable settings where
specified. The server must enforce the current setting.

Known settings or configurable policy areas include:

  -----------------------------------------------------------------------
  Policy area                         Known rule/status
  ----------------------------------- -----------------------------------
  Profile name changes                Allowed by default; organization
                                      settings may adjust

  Email changes                       Separate verification recommended;
                                      exact configurability not finalized

  Project-assignment approval         Organization-wide setting
                                      determines whether self-assignment
                                      activates immediately or waits for
                                      approval

  Leaving projects                    Organization-wide setting
                                      determines self-service departure
                                      versus coordinator approval

  Time-entry approval                 Organization-wide approval
                                      configuration; entries follow
                                      current policy by default

  Volunteer conflict resolution       Enabled by default; administrator
                                      can disable

  Project-less time                   Permitted; written activity
                                      description is mandatory

  Project eligibility                 Project-specific eligibility
                                      restrictions deferred; volunteers
                                      may request assignment to any
                                      active project

  Overlap handling                    Overlaps allowed with warning or
                                      review; exact configuration not
                                      finalized
  -----------------------------------------------------------------------

Not every policy above has a final setting name, type, or default beyond
what is expressly stated. Do not treat the table as a database schema.

### 8.2 Stale settings and offline clients

The client may be offline or have stale settings. Therefore: - The
server checks the current policy when it receives a request or sync
change. - A client cannot rely on an old cached permission to bypass a
new restriction. - The system should preserve local records that cannot
currently be accepted and provide a clear, structured result.

**Partly resolved 22 November 2026 (§16.12, D-045):** for the approval policy, the rule is prospective — the policy in force when a submission is received governs it, and a later change applies only to submissions made after its effective time. Already-pending and already-approved entries keep the handling they entered. Assignment requests and other pending operations still need a per-policy answer (§15.12 item 24).

------------------------------------------------------------------------

## 9. Conceptual resource inventory

This list describes domain concepts, not a commitment to one table per
resource or a finalized REST design.

  ------------------------------------------------------------------------
  Resource/concept         Purpose                 Key relationships or
                                                   notes
  ------------------------ ----------------------- -----------------------
  `User`                   Account identity and    Stores separate first
                           profile                 and last names

  `Membership`             Relationship to an      Holds role and
                           organization            membership
                                                   approval/lifecycle

  `Project`                Organized unit of work  Has many activities and
                                                   assignments

  `Activity`               Category/task within a  Belongs to one project
                           project                 

  `ProjectAssignment`      Associates a person     Supports coordinator
                           with a project          and volunteer
                                                   assignments, approval,
                                                   departure, and history

  `TimeEntry`              Record of volunteer     May reference an
                           work                    activity; project-less
                                                   entries require a
                                                   description

  `OrganizationSettings`   Organization-wide       Controls specified
                           policy                  configurable workflows

  `AuditHistory`           Records important       Supports traceability
                           actions and decisions   for approval, conflict
                                                   resolution, and
                                                   assignment changes

  Conflict information     Represents competing or Exact resource/table
                           disputed entries        structure is not
                                                   decided
  ------------------------------------------------------------------------

**Open modeling detail:** Whether `ProjectAssignment` uses one general
assignment resource with a role/type or distinct volunteer-assignment
and coordinator-assignment concepts has not been decided. The API must
nevertheless represent both project membership and the scope of
coordinator authority.

------------------------------------------------------------------------

## 10. Illustrative API examples

These examples are explanatory only. They are **not approved endpoint
contracts or final field names**.

### 10.1 A project-based time entry

``` json
{
  "clientEntryId": "8e1dbb5a-3aaf-4a4e-b8fb-5a1cbf42a110",
  "activityId": "activity-uuid-example",
  "startTime": "2026-10-25T15:00:00-07:00",
  "endTime": "2026-10-25T16:30:00-07:00",
  "notes": "Prepared and distributed supplies"
}
```

In a final contract, identifiers and timestamp format must be
consistently defined. The server should derive the associated project
from the activity or otherwise enforce their consistency, rather than
trusting contradictory client-supplied relationships.

### 10.2 A duration-only entry

``` json
{
  "clientEntryId": "c20b99a4-11c5-4ef5-a9a9-1a5c70d86e4c",
  "workDate": "2026-10-25",
  "durationMinutes": 90,
  "activityId": "activity-uuid-example",
  "notes": null
}
```

This example intentionally does not invent start and end timestamps.

> **Refinement (D-046, §16.13):** `durationMinutes` is the request field for a duration-only entry; the stored record carries it as whole seconds. A timestamp entry sends `startTime` and `endTime` only, and the server derives the duration.

### 10.3 A project-less entry

``` json
{
  "clientEntryId": "c9e2c5c8-9f1d-4e42-9f77-54b1f2c8a711",
  "workDate": "2026-10-25",
  "durationMinutes": 45,
  "projectId": null,
  "activityId": null,
  "activityDescription": "Helped prepare materials for volunteer orientation",
  "notes": null
}
```

The separate `activityDescription` field is illustrative and did not survive: the entry's free-text field is `notes`, and a project-less entry carries a `description` where an activity would be (§16.37, D-070).

### 10.4 A pending project assignment

``` json
{
  "projectId": "project-uuid-example",
  "membershipId": "membership-uuid-example",
  "status": "pending",
  "requestedAt": "2026-10-25T10:15:00-07:00"
}
```

`status` and other field names are examples, not final enum definitions.
A pending assignment must not grant permission to record valid project
time.

**Clarified 24 November 2026 (§16.25, D-058):** this `status` is the
assignment request's own lifecycle, not an entry's `approvalStatus` — an
entry has no lifecycle field — and the request's field names remain
§15.12 item 29's.

### 10.5 Illustrative structured validation error

``` json
{
  "error": {
    "code": "DATE_NOT_ELIGIBLE",
    "message": "This work date is outside your assignment to this project.",
    "details": {
      "workDate": "2026-11-19",
      "assignmentEnd": "2026-10-25"
    }
  }
}
```

**Envelope resolved 15 November 2026 (§16.4, D-039).** **Code and handling resolved 25 November 2026 (§16.24, D-057; §16.27, D-060):** an out-of-period submission is not a rejected entry, a conflict or a review item. It is a `409 DATE_NOT_ELIGIBLE` refusal that stores nothing; the submitted work is preserved on the device as a blocked submission carrying this `code`, its `message` and the response's `X-Request-Id`, and the volunteer corrects and resends it. The example illustrates the goal: return a stable machine-readable reason and preserve the user's submitted work rather than silently dropping it.

------------------------------------------------------------------------

## 11. API and implementation principles already established

These are design directions from the API-learning discussion that inform
future implementation. They do not finalize the endpoint catalogue.

-   The API is the contract between the mobile app and the server;
    Express or another framework is an implementation choice, not the
    API itself.
-   The only client is the native mobile app — the official Hourly app,
    whose backend is the server in this repository (§1, D-056, §16.23):
    every route authenticates with a bearer token, except for those listed in §16.23,
    and no response sets a cookie or a CORS header.
-   The mobile app should not access the database directly.
-   Use predictable resource-oriented endpoints and standard HTTP
    semantics where appropriate.
-   Validate external input at runtime; TypeScript types alone do not
    validate untrusted request bodies.
-   Keep controllers/HTTP handling separate from business rules and
    persistence logic.
-   Use stable, machine-readable error codes.
-   Apply authorization and policy checks on the server.
-   Use transactions or equivalent atomic database mechanisms where
    concurrency can violate invariants.
-   Design idempotent create/sync operations for offline retries.
-   Preserve audit history for significant decisions and corrections.
-   Keep API versioning and pagination/synchronization strategy to a
    later contract-design stage.
-   Do not finalize route names or a database schema before the
    remaining lifecycle and permission rules are resolved.

------------------------------------------------------------------------

## 12. Decision register

This is the compact record of major decisions and their current status.

  --------------------------------------------------------------------------
  ID                      Decision                   Status
  ----------------------- -------------------------- -----------------------
  D-001                   Separate server and        Confirmed decision
                          database per organization  

  D-002                   Defer multi-organization   Confirmed decision
                          account support from MVP   

  D-003                   Keep `User` and            Accepted recommendation
                          `Membership` separate      

  D-004                   Open self-registration     Superseded (D-078)
                          followed by administrator  
                          membership approval        

  D-005                   Authentication             Deferred
                          method/provider remains    
                          undecided                  

  D-006                   Store first and last names Confirmed decision
                          separately; derive         
                          display/report name        

  D-007                   Default self-service       Accepted recommendation
                          profile policy, with       
                          administrator-adjustable   
                          settings                   

  D-008                   Three roles: Volunteer,    Confirmed decision
                          Coordinator, Organization  
                          Administrator              

  D-009                   Coordinator authority is   Confirmed design
                          scoped to assigned         direction
                          projects and volunteers'   
                          work on those projects     

  D-010                   Projects contain           Confirmed decision
                          activities; activities     
                          belong to one project      

  D-011                   Archive ended              Confirmed decision
                          projects/activities,       
                          retain history, prevent    
                          new entries                

  D-012                   Support timer and manual   Confirmed decision
                          entries                    

  D-013                   Manual entries support     Confirmed decision
                          timestamps or date plus    
                          duration                   

  D-014                   One accepted running timer Confirmed decision
                          per volunteer              

  D-015                   Overlaps allowed with      Confirmed decision
                          warning/review             

  D-016                   Project-less time allowed  Confirmed decision
                          with mandatory written     
                          activity description       

  D-017                   Project-based time         Confirmed decision
                          requires explicit active   
                          project assignment         

  D-018                   Volunteers can request     Accepted recommendation
                          assignment to any active   
                          project                    

  D-019                   Organization setting       Confirmed decision
                          controls whether           
                          self-assignment requires   
                          approval                   

  D-020                   Organization setting       Confirmed decision
                          controls whether leaving a 
                          project requires           
                          coordinator approval       

  D-021                   Historical work before     Confirmed decision
                          departure remains eligible 
                          for submission             

  D-022                   Departure date is          Confirmed decision
                          inclusive; timestamp work  
                          must end by effective      
                          assignment end time        

  D-023                   Organization-wide approval Confirmed decision
                          policy governs entry       
                          approval defaults          

  D-024                   Volunteers can correct and Confirmed decision
                          resubmit rejected entries  

  D-025                   Preserve                   Confirmed design
                          approval/rejection history direction
                          and reapprove material     
                          edits when policy requires 

  D-026                   Offline recording and      Confirmed decision
                          later synchronization are  
                          required                   

  D-027                   Stable client-generated    Confirmed decision
                          IDs and idempotent retries

  D-028                   First server-accepted      Confirmed decision
                          concurrent timer wins;     
                          competing timer is         
                          preserved and flagged      

  D-029                   Volunteers may resolve own Confirmed decision
                          conflicts by default;      
                          administrator can disable  
                          this                       

  D-030                   Keep sync state separate   Established design
                          from business state        direction

  D-031                   Coordinator                Provisional proposal;
                          conflict-resolution scope  exact model open

  D-032                   Coordinator                Open question
                          project-archival authority 

  D-033                   Exact entry lifecycle,     Open questions
                          submission flow, and       
                          policy-change effects      

  D-034                   Exact database schema,     Deferred until
                          endpoint contracts, and    structural design
                          sync protocol              advances
  --------------------------------------------------------------------------

------------------------------------------------------------------------

> **Register status (22 November 2026):** this table is maintained only through D-034. Decisions taken after it are recorded in §15, which assigns no IDs, and in §16, which continues the sequence. For findability, the identifiers added so far are: **D-035** — time-entry retrieval consistency, live results (§16.1); **D-036** — import/export mechanism, deferred (§16.7), its export half resolved 28 November 2026 by D-074 (§16.41) and its import half still open; **D-037** — cursor encoding, opaque signed tokens (§16.2); **D-038** — entry ordering, one stored local anchor with duration-only entries at the bottom of their date, amended 27 November 2026 by D-069 (§16.3); **D-039** — error envelope, status and code mapping (§16.4); **D-040** — paginated list response body (§16.5); **D-041** — project and activity archive authority (§16.6); **D-042** — effects of archival on assignments, requests, and timers (§16.9); **D-043** — restoring archived projects and activities (§16.10); **D-044** — explicit submission of entries (§16.11); **D-045** — approval policy applies at submission (§16.12); **D-046** — time and duration model, seconds as the canonical unit (§16.13); **D-047** — definition of an overlap, advisory and volunteer-wide (§16.14); **D-048** — stopwatch instead of a server timer (§16.15), which supersedes D-012 and D-014 in part; **D-049** — mutation identity and concurrency, client-generated UUIDs plus an integer `version` (§16.16); **D-050** — identity scoped to the organisation's own instance, onboarding by email address and server address (§16.17); **D-051** — roles limited to volunteer and administrator, coordination held as project grants in `project_coordinators` (§16.18); **D-052** — retention and erasure, the record retained while the person is anonymised (§16.19); **D-053** — request identity and load control, server-minted UUIDv7 request ids with per-user and per-address token buckets and size caps (§16.20); **D-054** — one list contract for every collection, a fixed order per collection and cursors bound to their collection and filters (§16.21); **D-055** — every mutation returns the resource it changed, replays are `200` with `Idempotency-Replay`, and archival's counts are read before the act rather than returned after it (§16.22). **D-056** — the session model: a bearer access token with a single-use rotating refresh token, and no cookie, CSRF or CORS because the MVP has no browser client (§16.23). **D-057** — no maximum age for an entry's date or its submission: eligibility bounds the past, five minutes bounds the future, and an ineligible date is `409 DATE_NOT_ELIGIBLE` (§16.24). **D-058** — the entry's state: one `approvalStatus` axis with four values, a fixed transition table, no lifecycle field, and `409 INVALID_TRANSITION` (§16.25). **D-059** — what a material edit is (the hours and the category; not
`notes`), and that a material edit returns an approved entry to `pending`
while a `not_required` entry keeps its handling (§16.26). **D-060** — a
refused submission has three outcomes and stores nothing: a `400`, `403`,
`404` or `409` is correctable and the client keeps the submission in a
visible blocked state, a `429` or `5xx` is retryable with the same
client-generated id, and overlap is never a refusal (§16.27). **D-061** — a stale write gets
one `409 VERSION_MISMATCH` carrying the current entry and
`details.changedFields`, and the person re-applies it by hand: nothing retries, forces or merges on its own (§16.28). **D-062** — an
overlap is a flag derived on read (`hasConflict` plus a `conflicts` pair
list), filtered as a boolean, never stored and never notified, and never a
gate on approval: the client announces it on the create, the replay and each
bulk-sync result (§16.29). **D-063** — entries are marked deleted with
`deletedAt`, `deletedBy` and a required `deleteReason`, never removed: a
deleted entry leaves the totals, the queues and the conflict set, nothing
restores it, and "void" is retired from the contract (§16.30). **D-064** — catching up on the download half: a per-organisation monotonic `changeSeq` taken in the writing transaction, a `GET /v1/sync` feed of the caller's own entries (deletions included) ordered by it, no cursor meaning from the beginning, the number never exposed, privileged lists live-only and never persisted, and coordination actions requiring connectivity (§16.31). **D-065** — who may change an entry: the author by authorship, an administrator always, and a coordinator holding an active grant on the entry's project while the organisation's `coordinatorsMayEditOrDeleteEntries` setting is on — the switch covering editing and deleting another member's entry; departure ends coordination and never authorship; a date move is checked against the author's assignment history; the capability over *other members'* entries is published per project as `canChangeOthersEntries` (§16.32); and the setting defaults off, so a new instance withholds it until an administrator grants it (D-070, §16.37). **D-066** — reported hours: an entry counts when it is `approved` or `not_required` and not deleted, totals are summed at read time from `workDate` in the organisation's time zone, weeks start on Sunday, and one grouped report route returns `seconds` and `entryCount` per row (§16.33). **D-067** — the audit trail: one
insert-only row per accepted write, written in the write's own
transaction, carrying the actor, the entity, the action, the `requestId`
and the fields that moved with their before and after; actors survive
anonymisation and the erasure is itself a row; read scope mirrors the
entity's; one filtered `GET /v1/audit-log` ordered `at` then `id`; reads,
refusals and replays are not audited (§16.34). **D-068** — notifications: in-app only; one row per recipient written in the act's own transaction, with the recipient set resolved at write time and the actor never notified; thirteen fixed types and an explicit raises-nothing list; exactly once per act by a uniqueness constraint; unread is `readAt`; marking read is one bulk call answering `{"updated": n}` with no rows; deleting is a hard `204` of the caller's own row; no administrator access; reads and deletes are neither audited nor in the change feed; retention settled 28 November 2026 — a month after reading, the organisation's mailbox window when unread (§16.39, D-072). **Amended 30 November 2026 (§16.57, D-090):** thirteen types, `PROJECT_CREATION_APPROVED` and `PROJECT_CREATION_REJECTED` joining for the request an approval turns into a project. **D-069** — schema, migrations and indexes: PostgreSQL, one stored `local_anchor` (the work's local date and time) replacing the read-time derivation and the two-column projection, so the list order, the date filter and the cursor read one value; migrations that only add, fill and later remove, behind a schema-version guard that refuses to start against a newer database, an advisory lock at boot and a rehearsed restore; eight performance indexes, each named to the query that forces it — five when D-069 was recorded, three added since — plus seven uniqueness rules (§16.37 carries the per-table inventory); and an install epoch in every cursor, bumped on a restore, so clients re-sync instead of waiting forever (§16.36). **D-070** — the tables and their constraints: a membership's status is `active`, `inactive` or `removed`, with at most one non-removed membership per person and the role on the membership; a project's name need not be unique; a coordinator is a `project_coordinators` grant and never an assignment type; `time_entries` stores no `project_id`, its activity being its project claim, so `projectId` is derived on read and not accepted on write; the coordinator edit switch defaults off; one person may hold one pending assignment request per project; the entry's field is `notes`; and anonymisation is handed to a review of its own. Its per-table constraints give the engine the ones it can hold — the activity or the project-less description, the two entry shapes, the decision fields agreeing with `approval_status`, the all-or-none deletion triple — plus four uniqueness constraints, and name the rules it cannot (overlap, eligibility, self-approval, the last administrator, notification fan-out, audit immutability by privilege rather than trigger) with the layer that does (§16.37). **D-071** — anonymisation on its own terms: erasure stays as one administrator's act against one person, the user row pseudonymised in place as "Former member" at `erased@invalid`, the work and its attributions intact, the erasure's own row naming the destroyed fields without their values, the mailbox emptied under that row and not audited per notification, the claim corrected from anonymity to pseudonymisation, and the jurisdiction, lawful basis and retention period the record cannot supply written down as the operator's to decide (§16.38). **D-072** — retention: a period is the age at which the instance deletes a row itself, distinct from expiry, soft deletion and erasure; the organisational record and the audit trail are never deleted; a session is deleted 30 days after it ends, with its refresh-token hashes; a notification is deleted a month after it is read and, unread, at the organisation's mailbox window, whichever comes first; an organisation may set that window (1–24 months, default 12) and the window for resolved assignment requests (6 months to never, default never), shortening taking effect at the next sweep after a confirmation; nothing else is configurable; and the mechanism that enforces all of it is left open by name (§16.39), which §16.40 then decides. **D-073** — the retention sweep: an in-process housekeeping run in the API server, once at boot after the schema guard and daily at 03:00 in the organisation's time zone, guarded by a non-blocking advisory lock of its own so one runner deletes at a time; 500 rows per transaction and at most 10,000 per class per run; the organisation's windows and the deployment's session limits read at the start of each run; a failed batch logged and left for the next run rather than blocking startup; one log line per run and no endpoint, audit row or change-feed entry; and two `notifications` indexes admitted by §16.36 rule 10, which now counts seven (§16.40). **D-074** — the report export: `format=json|csv` on the one report route, the grouped JSON unchanged and CSV carrying the detail rows those totals were summed from, both taken from one read-only `REPEATABLE READ` transaction so the file and the report cannot disagree; synchronous and streamed, capped at 100,000 rows and 60 seconds and refused as `413 EXPORT_TOO_LARGE` before the first byte, with no job queue, no stored artifact and nothing to expire; columns `workDate, memberName, memberId, project, activity, startedAt, durationSeconds, hours, approvalStatus` with `hours` rounded once to two decimals half-up, no address and no notes, and an erased member reading "Former member"; administrators only, coordinators keeping the JSON report; one audit row per started export with `action="export"` and the filters in `changes`, written before the stream, which amends §16.34's "a report leaves no audit row" and adds `export` to its vocabulary; and the import, recommended out of the MVP, put back into scope on the same day as a decision still to be taken (§16.41). **D-075** — the import: one `POST /v1/imports` taking a CSV of time entries against members, projects, activities and assignments that already exist, none of which the import creates; administrators only; every row checked by the routes' own rules (60–86,400 seconds, the five-minute future tolerance, assignment eligibility, the activity belonging to the stated project), the whole file applied or none of it, with `?dryRun=true` reporting the same problems and writing nothing; duplicates refused by the file's SHA-256 (`409 IMPORT_ALREADY_APPLIED`) and by member, work date, start and length, never silently skipped; 10,000 rows and 1 MiB within 60 seconds, refused as `413 IMPORT_TOO_LARGE`; the member is the author and the administrator the actor, with only `approved` and `not_required` rows accepted and the importer recorded as having asserted the approval; one `import` audit row per file and none per imported entry, which amends §16.34 rule 1; and no install-epoch bump, because an import only inserts (§16.42). **D-076** — counting for UI elements: one caller-scoped `GET /v1/me/counts` returning three integers — unread notifications, pending approvals in the caller's scope, and pending assignment requests awaiting the caller — each defined by the same predicate as the list it summarises, computed in one statement at read time and never stored or cached; `computedAt` for freshness; a key absent rather than zero when the caller has no such queue; the coordinator's badge as one number across all their projects; no count in any list body, resource or mutation, and a fourth counter a decision of its own; and no new index, the two queue counters running on the scan §16.36 rule 11 already accepts, so the performance inventory stays at seven (§16.43). **Amended 30 November 2026 (§16.58, D-091):** a fourth integer, `pendingProjectCreationRequests`, for an administrator while `projectCreationRequiresApproval` is on and absent when it is off; the count adds no index, so the inventory is eight with §16.51's addition and seven uniqueness rules. **D-077** — the first-administrator bootstrap: one installation command run at the instance's own shell before the server first serves, writing the organisation row, one user and one active `administrator` membership in one transaction; it refuses while any active administrator exists and offers no `--force`; it adopts an existing address but refuses an anonymised one; it runs boot's migrator under boot's lock and leaves the credential to D-078 (§16.45); and it writes no audit row, amending §16.34 rule 1, because an installation has no authenticated caller (§16.44). **D-078** — the credential: there is none; an administrator issues a single-use enrollment grant for a named person, shown as a QR code or read aloud as twelve Crockford base32 characters (60 bits, HMAC-SHA256 at rest, unique on `code_hash`), live for 48 hours by default and configurable from 1 hour to 7 days, void after five attempts; redeemed at an unauthenticated `POST /v1/auth/enroll`, which mints a D-056 session and so keeps the token-minting routes at two; issued by an administrator for an active membership — or, as a rejoin grant, a removed one — by a volunteer for their own additional device, and — for the first administrator that D-077's installation command creates — by a console command rather than by the installation, which is also the way
back for an administrator who has lost their session; no password, no email, no third party and no self-registration; sessions now idle out at 180 days and die absolutely at 400; the audit vocabulary gains `enrollment_issued` and `enrolled`; and the client's storage obligations — Keychain `ThisDeviceOnly`, Keystore, backup exclusion, no deep links — are part of the contract (§16.45). **D-079** — the join ticket: a reusable, count-capped, hour-long door
(`join_tickets`, unique on `code_hash`, 1 hour by default and configurable from
10 minutes to 4 hours, 20 admissions by default and 100 at most) shown as one QR
to a room, redeemed by an unauthenticated `POST /v1/auth/join` that creates the
user, a `pending` membership and the session in one statement; self-registration
returns in that shape and reaches nothing until an administrator approves, which
is how §3.2's requirement becomes a status rather than a route check; the address
is typed by the person and still never a delivery channel; the audit vocabulary
gains `join_ticket_opened`, `join_ticket_revoked` and `self_registered`; a closed
ticket lives a day and an unapproved application thirty days; and the API now has
four unauthenticated routes and four new refusal codes, all registered in the
status table (§16.46). **D-080** — two doors: a ticket carries a `purpose` of
`join` or `sign_in` on the same table, window and headcount, with distinct QR
prefixes so the app routes before it sends; a sign-in ticket authorises a
*request* rather than a session, answered `201` with a request token and a
four-digit match code, approved by an administrator on the roll (`PATCH
/v1/access-requests/{id}`) and collected by the phone that asked (`POST
/v1/auth/access-requests/{id}/session`, `202` while pending, `201` with the
session once approved, `403 SIGN_IN_CLOSED` once denied or closed, the successful
answer replayed for 120 seconds when the reply is lost (§16.47 rule 6)); every address
that cannot sign in answers the same `409 SIGN_IN_UNAVAILABLE`, so the route is
never a membership directory; device transfer through the existing self-serve
grant comes first, and a personal grant stays the administrator's fallback; the
vocabulary gains `sign_in_requested` and `signed_in`, uniqueness reaches seven,
and nothing about session lifetimes changed (§16.47). **D-081** — coming back
after removal: a `removed` membership is no longer grouped with an unknown address,
so a sign-in ticket accepts it as a `rejoin` request (`access_requests.intent`),
approved on the roll with the removal date visible, creating a new active
membership and the session in one transaction; an administrator may also rejoin
from the member record with `POST /v1/memberships`, which refuses an anonymised
identity; the role returns as `volunteer`, coordinator grants and assignments are
not revived, and neither the history nor the audit trail is reattributed (§16.48).
**D-082** — one entry screen: scan, code and address together, where the address
is a request that answers the same `202` whether the person is new, a member or
removed; the kind is visible only on the administrator's roll, and approval hands
over a credential rather than minting a session — an enrollment grant for a device,
a rejoin grant for a returning member, and an authorised registration for a
newcomer who fills the form afterwards and becomes active in one submission. Three
unauthenticated routes are added and `sign_in_requests` becomes `access_requests`
(§16.49). **D-083** — the compatibility policy: inside `/v1` the contract changes
additively only — a new route, an optional request member, a response member, a value
in an open enum, a new code for a new condition — while a removal, rename, type or format change, a
tightened acceptance, a removed enum value, a changed status or code meaning, a changed
ordering or a dropped route is breaking and needs a new major path; clients ignore
response members they do not know and servers refuse request members they do not know,
so a misspelling cannot write a record with a part missing; the successor is served by
the same instance on the same origin and database, need not reproduce every old concept,
and the old path is retired by a project release no earlier than 12 months after the app
release that speaks the successor, announced in `Deprecation` and `Sunset` headers with
`Hourly-API-Version` on every response and before a credential is spent, and afterwards
answering `410 API_VERSION_RETIRED` with the supported versions on every path before
authentication; a client keeps its offline queue across the update, and one code keeps
one meaning across versions (§16.50). **D-093** — role change: `POST /v1/memberships/{id}/role` changes the role of an active membership, administrator only, with `{ "role": "volunteer" | "administrator" }`, and answers `200` with the membership after writing one column; setting the role the membership already holds is a no-op that writes no audit row; a demotion from `administrator` to `volunteer` is refused `409 LAST_ADMINISTRATOR` when the count of active administrators is one, read `FOR UPDATE` in the write's transaction; no session is stamped, coordinator grants, assignments and pending requests are untouched, no notification is written, and one `updated` audit row against `user` holds the role's before and after; no error code, entity type, notification type or audit action is added (§16.60). **D-092** — the last coordinator: ending a coordinator grant is refused with `409 LAST_COORDINATOR` when the project holds no other active grant besides the one being ended — one indexed count over `project_coordinators` with `ended_at IS NULL` and the grant's own id excluded, read `FOR UPDATE` inside the write's transaction so two simultaneous removals cannot both leave, the same for every caller (the grant holder, another coordinator or an administrator), with no confirmation flag and no client's word taken for it; a project without a coordinator remains possible through an administrator's grant-free creation and a membership ending, so §15.3.1's warning stands; and no route, table, column, index, setting, notification type or audit action is added, one error code registering (§16.59). **D-091** — the fourth counter: `GET /v1/me/counts` gains `pendingProjectCreationRequests` for an administrator — every `pending` creation request in the organisation, the same predicate as the list it summarises, present only while `projectCreationRequiresApproval` is on and absent when it is off because the list route itself is `403` — computed in the same single statement, adding no index (the table is D-090's one filtered list) and no route, setting, error code, notification type or audit action; a member never sees it, their own outgoing requests remaining uncounted (§16.58). **D-090** — project creation under approval: `projectCreationRequiresApproval` is act-time on `POST /v1/projects` and a submission policy for the request it forces — with the setting on, a member without the administrator role creates a project only by filing `POST /v1/project-creation-requests`, which an administrator approves at `POST /v1/project-creation-requests/{id}/approval` (the project written then, `active`, with the requester granted first coordinator and `granted_by` the approver, two audit rows under one `requestId`) or rejects at `…/{id}/rejection`, answering `200` with the request either way; the five statuses are assignment requests' five, withdrawal is the requester's own act, a membership ending cancels what it leaves pending, and the queue stays decidable after the setting moves; an administrator's own creation is never queued and carries no grant; `projects` gains no state, and no setting, error code or index is added; `project_creation_request` joins D-067's entity types as the ninth and D-068's types become thirteen, `PROJECT_CREATION_APPROVED` and `PROJECT_CREATION_REJECTED` both going to the requester and neither to an administrator (§16.57). **D-089** — leaving and removal: a volunteer ends their own assignment at once at `POST /v1/assignments/{id}/departure`, with no approval mode, no organisation setting and no departure request — §5.4's two-mode requirement is withdrawn rather than built — while removing someone is a separate act at `POST /v1/assignments/{id}/removal`, by an administrator or a coordinator holding an active grant on the project, raising the existing `ASSIGNMENT_ENDED` to the person removed; both write D-084's `ended_at`, `ends_on` and `ended_by`, the first write wins and a second call answers `200` with the row as it stands, a departure writes one `ASSIGNMENT_ENDED` row per coordinator holding an active grant on the project at the instant of the write, with the actor excluded from their own act's notifications and an administrator without a grant not a recipient, while a removal raises the same type to the person removed; no table, column, index, setting, error code or notification type is added (§16.56). **D-088** — a policy change and the work in flight: a setting is either a submission policy, which governs work by the instant the server accepts it, or an act-time permission, read when someone acts — and a change never converts what is already pending: turning assignment approval off does not auto-approve requests, turning it on neither cancels them nor back-fills requests for existing assignments, a pending entry keeps its handling, and a pending membership or access request stays an administrator's decision; the volunteer's escape from a queue nobody needs is to withdraw and join directly, and act-time switches like the coordinator edit switch apply to the next act only; a settings change is one administrator's audited act, effective on acceptance, with `organisation` joining D-067's entity types as the eighth so the row has an entity to name; no policy is copied onto rows, because `approvalStatus`, a request's existence and a membership's `pending` status already record how each entered (§16.55). **D-087** — the profile: two fields, `displayName` and `email`, and only two — §16.37's single `display_name` supersedes §3.4's first/last proposal, which no table ever carried — edited by their owner at `PATCH /v1/me`, because nothing verifies an address and an administrator able to rewrite one could move another person's sign-in door with no check on either side; an address change is a fresh claim refused as `409 EMAIL_IN_USE` when a live account holds it and released the moment it is replaced, with sessions surviving because a session names the user and never the address; a rename relabels reports because `memberName` is the current name rather than a copy; one `updated` audit row, no notification, no version and last write wins; and a coordinator-facing directory carries `id` and `displayName` without the address (§16.54). **D-086** — the removal act: `POST /v1/memberships/{id}/removal`, administrator only, `200` with the membership rather than a `204` because the row survives, idempotent by outcome so a lost response is not retried for ever, `409 LAST_ADMINISTRATOR` when the act would leave no active administrator (the count rather than the actor, including one performed on oneself), and one transaction that ends the membership, every open coordinator grant, every active assignment with D-084's columns and every pending assignment request with D-085's `cancelled` — assignments being the record the earlier effects had left out, which would otherwise have kept a removed person's dates eligible and revived them on a rejoin; sessions stop through D-056's per-request check rather than a write, no notification is written because the recipient can no longer authenticate, and one `revoked` row against the user is the record (§16.53). **D-085** — the assignment request at a departure: a project departure cancels no request — a pending request is the volunteer's statement of intent, and one left over from a direct assignment is the coordinator's to decide — while a membership ending cancels every pending request the person holds, in the same transaction as the removal or erasure, so a coordinator's queue cannot hold a request from someone who cannot act; `cancelled` becomes the fifth status, with `decided_at` at the act's instant and `decided_by` the actor, because `withdrawn` is the volunteer's own act and a cancellation borrowed into it would attribute an administrator's decision to the person it ended; archival keeps its `ASSIGNMENT_REQUEST_CANCELLED` notification, a membership ending writes none because the recipient can no longer read it, the act updates only rows still `pending` so a concurrent decision is honoured, and no route, code, type or index is added (§16.52). **D-084** — assignment boundaries: an assignment's interval is two instants — `started_at`, and `ended_at` with `ended_by` — plus the organisation-zone dates they fell on, `starts_on` and `ends_on`, written once at write and never recomputed, so a zone change does not move an October boundary; the end instant is whatever the ending act writes, which today is a self-service departure, a coordinator's approval of one, or the archival instant, and an approval that lags the agreed last day leaves the lag eligible; eligibility compares the entry's frozen work date to those dates — date-level at the start, `d <= ends_on` at the end, with the boundary instant binding a timestamped entry's end within D-057's five minutes — while a duration-only entry gets the whole boundary date, an exposure §16.9 now names for archival and approval is the only control; a coordinator grant keeps a bare instant; one index, `volunteer_assignments (volunteer_id, project_id, starts_on)`, is admitted and the inventory becomes eight (§16.51), and the read shape carries all eight fields, including `volunteerId` and `endedBy` (§16.51 rule 10). Gaps not yet raised by any
section are tracked as backlog items B1–B20 in §17; they carry no D-IDs until decided. The **D-032** row above is now answered: see D-041. This register should be reconciled with §§15–16 when the document is next consolidated. **Amended 28 November 2026 (D-078, §16.45):** D-004 is superseded — there is no self-registration — **and amended again 28 November 2026 (D-079, §16.46):** it exists in one shape, behind a join ticket, creating a pending membership and a session that reaches nothing — and D-005's credential is settled as an administrator-issued enrollment grant, so both rows read as history.

## 13. Outstanding decisions and recommended order

The following items were the outstanding ones, listed in the order they were
taken. Every one is now settled except item 18, which is the drafting work
itself; the list is kept as the record of that order and of each answer.

### Priority 1 --- Finish project lifecycle and authority

1.  ~~**Project archival authority:** Can coordinators archive their own
    projects, or does this require administrator approval?~~ **Resolved
    18 November 2026 --- coordinators within their remit, administrators
    organization-wide, with no approval step (§16.6, D-041).**
2.  ~~**Coordinator conflict resolution:** Confirm whether coordinators
    can resolve conflicts for volunteers assigned to their projects, and
    define treatment of project-less entries.~~ **Duplicate of item 14
    below, which carries the resolution:** there is no separate resolve act
    (§16.29, D-062), so resolving is editing or rejecting, which the
    setting in §16.32 (D-065) governs; project-less entries are the
    author's or an administrator's (§16.18, D-070).
3.  ~~**Assignment model:** Decide whether coordinator and volunteer
    assignments use one generalized assignment resource or separate
    concepts.~~ **Resolved 27 November 2026 --- a coordinator is a
    `project_coordinators` grant and never an assignment type (§16.37,
    D-070).**
4.  ~~**Assignment end boundaries:** Define timestamp/timezone storage and
    exact effective-time semantics, preserving the agreed inclusive
    departure date.~~ **Resolved 29 November 2026 — two instants and the
    organisation-zone dates they fell on, with the inclusive departure
    date kept (§16.51, D-084).**

### Priority 2 --- Finalize time-entry lifecycle

5.  ~~Decide whether completed entries are automatically submitted for
    approval or require explicit volunteer submission.~~ **Resolved 22
    November 2026 — explicit submission (§16.11, D-044).**
6.  ~~Define entry lifecycle, approval status, and conflict status as
    separate state models.~~ **Resolved 25 November 2026 — approval status
    and the absence of a lifecycle axis (§16.25, D-058); conflict is not a
    state model at all but a flag derived from the entries on every read
    (§16.29, D-062).**
7.  Define the exact conditions that trigger reapproval after editing an
    approved entry. **Resolved 24 November 2026 — a material edit,
    defined by the fields it changes, returns an approved entry to
    `pending` (§16.26, D-059).**
8.  ~~Define what happens to pending entries and requests when
    organization settings change.~~ **Entries resolved 22 November 2026
    — the policy in force at submission governs (§16.12, D-045). Pending
    assignment requests remain open (§15.12 item 24).**
9.  ~~Define how invalid but preserved submissions are surfaced,
    corrected, reviewed, or excluded from totals.~~ **Resolved 25 November
    2026 --- a refusal stores nothing, the client holds the submission in a
    visible blocked state, and it counts toward nothing until resubmitted
    (§16.27, D-060).**

### Priority 3 --- Resource and policy details

10. ~~Finalize profile required/optional fields and email-change
    verification behaviour.~~ **Resolved 29 November 2026 — two fields, the
    display name and the address, edited by their owner at `PATCH /v1/me`;
    there is no verification because there is no channel (§16.54, D-087).**
11. ~~Decide whether project-less activity description is separate from
    optional notes.~~ **Resolved 27 November 2026 --- the entry's free-text
    field is `notes`, and a project-less entry carries a `description` in
    place of an activity (§16.37, D-070).**
12. ~~Define overlap warning/review behaviour.~~ **Resolved 22 November
    2026 — definition of an overlap (§16.14, D-047).**
13. ~~Define what assignment departure does to pending time entries and
    requests, beyond the already agreed historical-time rule.~~
    **Resolved 29 November 2026 — a departure changes nothing:** a pending
    entry stays pending and reviewable (§16.32, D-065 rule 13), and a
    pending request outlives the assignment, ending only with the
    membership, as `cancelled` (§16.52, D-085).
14. ~~Define how active assignments are handled during archival, and
    whether archived projects can be restored.~~ **Resolved 18 November
    2026 — assignment effects (§16.9, D-042); restore (§16.10, D-043).**

### Priority 4 --- API contract and implementation

15. ~~Choose authentication method/provider and whether authentication is
    managed or self-hosted.~~ **Resolved 28 November 2026 — self-hosted per
    instance (§16.17, D-050), and there is no password and no provider: an
    administrator issues a single-use enrollment grant, redeemed at
    `POST /v1/auth/enroll` (§16.45, D-078).**
16. ~~Design the first-admin bootstrap process.~~ **Resolved 28 November 2026 — an installation command, not a route (§16.44, D-077).**
17. ~~Finalize database schema and constraints.~~ **Resolved 27 November
    2026 — PostgreSQL, the stored anchor, the migrations and the index
    inventory (§16.36, D-069), with the tables and their constraints in
    §16.37 (D-070).**
18. **Still open, and not a gap to close first:** this is the drafting work
    itself — endpoint paths, HTTP methods, request/response DTOs,
    validation rules and error codes. It is carried as §15.12 item 29.
19. ~~Design offline sync operations, cursor/change tracking, retry/idempotency handling, and conflict responses.~~ **Resolved 25 November 2026 — retry and idempotency are the entry id and `version` (§16.16, D-049), conflict responses are `409 VERSION_MISMATCH` with `changedFields` (§16.28, D-061), and change tracking is a per-organisation `changeSeq` with a pull feed of the caller's own entries (§16.31, D-064).**
20. ~~Define API versioning, pagination, security controls, deployment, backups, and monitoring.~~ **Versioning resolved 29 November 2026 (§16.50, D-083)** — inside `/v1` the contract changes additively only, a breaking change is a new major path served beside it, and `/v1` is retired no earlier than 12 months after the app release that speaks its successor, answering `410 API_VERSION_RETIRED` afterwards; **pagination was settled earlier** (§16.2, §16.3, §16.5; D-037, D-038, D-040). **The item stays open for the rest: security controls, deployment, backups and monitoring.**

------------------------------------------------------------------------

## 14. Suggested next step

**Current:** draft the API contract — endpoint paths, HTTP methods,
request/response DTOs, validation rules and error codes (§15.12 item 29). No
Contract-flagged gap stands in front of it: the last one, policy changes on
pending work, is settled by D-088 (§16.55). What is still genuinely open is the
`Launch` half of item 31 — security controls, deployment, backups and
monitoring — which gates real data rather than the contract.

**Superseded 18 November 2026:** the question this section once carried —
whether coordinators may archive projects they manage — was answered in favour
of coordinator archival within the project remit, with organization-wide
administrator authority and no approval step (§16.6, D-041). Archival effects and
restore are decided as well (§16.9, D-042; §16.10, D-043).

**Consolidated 30 November 2026 — the unnumbered supplement that used to follow
this section is now §15.3.** It recorded, before decision IDs existed, the
coordinator model, assignment permissions, the request lifecycle, assignment
history, departure and historical time, in-app notifications, and the
organisation settings it introduced. Every rule it stated survives in §15.3 with
the decision that now governs it: §15.3.1–§15.3.3 for the coordinator model,
§15.3.4–§15.3.5 for assignments and requests, §15.3.6–§15.3.7 for history and
departure, §15.3.8 for notifications, and §15.3.9 for the settings it introduced.
What it deferred to a later stage is settled in §16 — archiving in §16.6–§16.10,
the data model in §16.36–§16.37, notifications in §16.35 and retention in §16.39.
Only the duplicate wording is gone.

# 15. Supplementary Decision Record — Updates Since 25 October 2026

**Update date:** 28 October 2026; annotated through 29 November 2026  
**Purpose:** Record decisions, accepted recommendations, deferred features, and unresolved questions from subsequent design discussions. This section supplements the existing design decision record; it does not replace earlier sections.

## 15.1 Status conventions

The labels are §1.1's, applied unchanged: **confirmed decision**, **accepted
recommendation**, **provisional proposal**, **under consideration**, **open
question**, **deferred** (including "deferred — not MVP") and **future
enhancement**. None of them changes meaning in this section, and no item is to
be implemented as though it were settled unless it carries the first or second.

Where this section adds detail to an existing decision, the more specific rule should be read alongside the original decision rather than as an independent replacement.

---

## 15.2 Membership suspension and revocation

### 15.2.1 Membership suspension

**Confirmed decision — Deferred from MVP.**

Membership suspension will not be implemented in the MVP. It may be considered for a future update.

**Note 27 November 2026 (§16.37, D-070):** the membership `status` vocabulary includes `inactive`, so a future suspension has a value to use; no suspension route ships in the MVP.

### 15.2.2 Membership revocation

**Status: settled 29 November 2026 — the act is §16.53 (D-086); the proposed behaviour below reads as history.**

**Amended 27 November 2026 (§16.37, D-070):** a revoked membership takes the status `removed`, which retains the row and ends its grants (D-052). **Settled 29 November 2026 (§16.53, D-086):** the act is `POST /v1/memberships/{id}/removal`, administrator only, and it ends the membership, its grants, its assignments and its pending requests in one transaction. The four open questions below are answered there: the timer is moot (D-048), nothing is restored (D-081), an offline write fails authorization when it syncs, and the requests are cancelled (D-085).

The following behavior has been proposed but has not been accepted:

- Revoking a volunteer's organization membership would immediately remove their access to protected organizational resources.
- Historical time entries, assignment records, and other historical records would be retained.
- The revoked membership could no longer be used to create time entries or make project-assignment changes.
- Data recorded offline would remain preserved on the device. The server would recheck authorization when the client subsequently synchronized that data.

The following issues remain open:

1. What happens to a running timer when membership is revoked? (Moot in the MVP: no server timer exists — D-048, §16.15.)
2. Can a revoked membership be restored, or must the user obtain a new membership?
3. How should offline changes created before revocation be handled when the server rejects them after revocation?
4. What happens to pending requests and approvals associated with the revoked membership?

No implementation requirements should be inferred from the proposed revocation rules until they are explicitly accepted.

---

## 15.3 Project assignments, coordinator authority, and notifications

This section records additional decisions about assignment management, request handling, and notifications.

### 15.3.1 Multiple coordinators and projects without coordinators

**Confirmed decisions:**

- A project may have multiple coordinators.
- The MVP does not require a designated lead coordinator.
- An active project may temporarily have no coordinator.
- The interface should warn when an active project has no coordinator — an advisory warning, not a restriction on project activity — and the project and assignment data must let the client tell whether an active project has any coordinators. The precise warning interaction belongs to UI design.
- Removing the last coordinator from an active project is refused: the server counts the project's other active coordinators and answers `409 LAST_COORDINATOR` when there are none. A replacement is granted first, then the old grant is ended (§16.59, D-092).
- A coordinator may remove themselves, subject to the same check. An administrator cannot end the project's last grant either.

**Archival authority resolved 18 November 2026 (§16.6, D-041):** a coordinator assigned to a project may archive that project or an activity within it, and an organization administrator may archive any project or activity in the organization. The same permission governs restore, whose mechanics are fixed in §16.10 (D-043).

**Resolved 30 November 2026 (§16.59, D-092):** the server counts the project's active grants other than the one being ended and refuses with `409 LAST_COORDINATOR` when that count is zero. There is no confirmation flag: the client may warn, but the server's answer comes from the count, and it is the same for every caller — the grant holder, another coordinator or an administrator.

### 15.3.2 Organization administrator authority

**Confirmed decisions:**

- Organization administrators may manage any project within their organization without being explicitly assigned as its coordinator.
- An administrator's organization-wide authority does not automatically create a coordinator assignment or cause the administrator to appear in the project's coordinator list.
- Organization administrators may add or remove coordinator assignments for any project in the organization.
- Restrictions on coordinator assignment-management privileges do not limit administrators.

### 15.3.3 Coordinator assignment-management permissions

**Accepted recommendation:**

An organization-level setting controls whether already-assigned coordinators may add or remove other coordinators from projects.

- The default is enabled.
- The permission applies only to coordinators already assigned to the relevant project.
- Organization administrators retain their organization-wide assignment-management authority.
- Coordinators cannot assign themselves to projects.
- No coordinator self-assignment request workflow is required for the MVP; authorized administrators or coordinators manage coordinator assignments.
- The setting governs coordinator grants only: the volunteer self-assignment setting in §15.3.4 does not apply to them.
- It confers no organization-wide authority. It lets an already-assigned coordinator repeat, on that project, an act an administrator may perform anywhere.

### 15.3.4 Direct volunteer assignment changes

**Confirmed decisions and previously accepted recommendations:**

- Organization administrators may add or remove volunteers on any project.
- Assigned coordinators may add or remove volunteers only on projects they coordinate.
- Direct assignment by an authorized person is distinct from a volunteer's self-assignment request.
- Any approved volunteer may request assignment to any active project. Project-specific eligibility restrictions are deferred from the MVP.
- An organization-wide setting determines whether self-assignment takes effect immediately or requires coordinator/administrator approval.
- If approval is not required, the volunteer joins immediately and no assignment request is created.
- If approval is required, the request remains pending until approved, rejected, or withdrawn.
- A pending assignment request does not authorize project-based time logging.

### 15.3.5 Assignment request lifecycle

**Confirmed decisions:**

- Pending assignment requests do not expire automatically in the MVP.
- A volunteer cannot create duplicate pending requests for the same project.
- A volunteer who already has an active assignment cannot submit another request for that assignment.
- After rejection or withdrawal, the volunteer may submit a new request.
- Retried or repeated requests must not create duplicate records.
- Any coordinator assigned to a project may approve or reject volunteer assignment requests for that project. Organization administrators may do so for any project.
- Rejection reasons are optional. If provided, the reason should be included in the notification to the volunteer.
- A volunteer may withdraw their own pending request at any time before a decision is made.
- Withdrawal preserves the request's history. A withdrawn request may be followed by a new request.
- Approved or rejected requests cannot subsequently be withdrawn.

**Amended 29 November 2026 (§16.52, D-085):** those three outcomes are not the whole list. A pending request also ends — as `cancelled` — when the project is archived (§16.9, D-042) or when the volunteer's membership ends (§16.38, D-052 rule 1), each written by that act in its own transaction and attributed to the person who performed it. There is still no expiry, and a request's presence is still not a decision by the volunteer. §15.3.4's shorter list is read with this one.

### 15.3.6 Assignment history

**Confirmed decisions:**

Assignment records are retained after an assignment ends. Records should preserve, at minimum:

- The person assigned.
- The project.
- The assignment's kind, which in the MVP is one kind: a volunteer assigned to a project. Coordination is a `project_coordinators` grant, not an assignment type (§16.18, D-051; corrected in §16.37, D-070).
- The start time.
- The end time, if applicable.
- The assignment's state, which the record derives rather than stores: `volunteer_assignments` has no status column, the interval is the state, and eligibility is the covering row (§16.51 rule 6, D-084; the columns are §16.37's).

Reassignment after an earlier assignment has ended creates a new assignment record rather than reactivating the old record.

**Deferred consideration:** Recording who created or ended each assignment, and an associated reason, is not required as a finalized MVP requirement. This remains a potential enhancement. **Settled in part 27 November 2026 (§16.37, D-070) and 29 November 2026 (§16.51, D-084):** who ended an assignment is recorded, in `ended_by`, and the end is an instant with the local date it fell on; a reason is still not recorded — the record has no column for one, and this decision adds none.

### 15.3.7 Assignment departure and historical time

The existing rules for work performed before a volunteer leaves a project remain in force:

- Historical work may be submitted after the assignment ends if it falls within the permitted assignment period.
- Timestamp-based entries must end at or before the effective assignment end time.
- Duration-only entries may use the departure date as their work date or an earlier date.
- The departure date is inclusive.
- Entries for work after the effective departure boundary must not be accepted as valid project work.

**Resolved 29 November 2026 (§16.51, D-084):** an assignment's interval is two instants plus the organisation-zone dates they fell on, written once; a timestamped entry must end at the boundary instant or before it, within D-057's five-minute tolerance, and a duration-only entry may use the whole boundary date. The rules above are that decision's arithmetic.

### 15.3.8 Notifications

**Confirmed decisions:**

- Notifications are in-app only for the MVP.
- Notifications are persisted server-side.
- Users may mark their notifications as read or delete them.
- Deleting a notification must not delete the underlying business record.
- Direct volunteer assignment or removal by a coordinator or administrator notifies the affected volunteer, but does not notify other coordinators.
- When approval is required for a volunteer assignment request, all assigned coordinators are notified of the new request and its withdrawal.
- The volunteer is notified when their request is approved or rejected. A supplied rejection reason is included.
- A newly assigned coordinator is notified of their assignment.
- A removed coordinator is notified of their removal.
- Other coordinators are not notified about direct coordinator assignment changes.
- When volunteers join or leave a project without an approval requirement, notifying coordinators may be enabled, but it is not mandatory.

**Open questions:**

- Notification retention policy.
- Whether administrators may manage other users' notifications.
- Exact notification event names, payloads, and delivery guarantees.

### 15.3.9 Settings introduced or clarified here

Every setting this section depends on, with the decision that now governs it.
Two are columns named in §16.37's `organisation` row,
`coordinators_may_edit_or_delete_entries` and
`project_creation_requires_approval`; the others are recorded as settings, and
naming their columns belongs to the contract.

| Setting | What it decides | Status |
|---|---|---|
| Whether already-assigned coordinators may add or remove coordinators | Whether a coordinator may repeat a grant change on their own project; never an administrator's authority | Recorded here; default on (§15.3.3) |
| Whether volunteer self-assignment requires approval | Whether a join is immediate or waits as a pending request; never a coordinator grant | A submission policy (§16.55, D-088) |
| Whether volunteers may leave a project without coordinator approval | Nothing: the two-mode departure it chose between is withdrawn | Withdrawn 29 November 2026 — leaving is immediate, with no setting (§5.4; §16.56, D-089) |
| Whether coordinators may resolve time-entry conflicts | Not a setting of its own: resolving is editing or rejecting, and `coordinators_may_edit_or_delete_entries` decides who may | §16.29 (D-062), §16.32 (D-065); default off (§16.37) |
| Whether coordinators hear about approval-free joins and leaves | Whether a direct self-service change is announced to coordinators | Permitted, not mandatory (§15.3.8) |
| Notification retention — the mailbox window | How long any notification survives: 1–24 months, default 12 | §16.39 (D-072) |
| Retention of resolved assignment requests | 6 months to never, default never | §16.39 (D-072) |
| Whether creating a project needs approval | Whether a member files a creation request instead of writing the project | §16.57 (D-090); default off |

---

## 15.4 Time-entry creation and submission

### 15.4.1 Timer-based entries

**Deferred 22 November 2026 (D-048, §16.15):** the timer described here
is a server-side running timer, which the MVP does not have. The section
is retained for a later release and does not describe MVP behaviour. In
the MVP the stopwatch runs on the device and pre-fills the manual
timestamp form; the hybrid rule below still holds, applied to that form —
finish the work, then choose Log time or Save as draft.

**Confirmed decision — Hybrid submission workflow.**

When a volunteer manually stops a running timer, the application presents an option to log the recorded time.

The form should be quick to complete because relevant fields are pre-filled where possible, including:

- Start time.
- End time.
- Calculated duration.
- Project and activity, where available.

The volunteer can choose either:

1. **Log time:** Submit the entry under the organization's approval policy.
2. **Save as draft:** Keep the entry on the device without sending it anywhere.

Drafts may be submitted later. Until then they exist only on that device (§16.11, D-044).

Stopping a timer and submitting a time entry are separate actions. The recorded time must not be lost merely because the volunteer does not submit the entry immediately.

### 15.4.2 Manual entries

**Confirmed decision:** Manual entries use the same hybrid workflow.

The volunteer completes the manual entry form and chooses either **Log time** or **Save as draft**. Drafts may be submitted later, and live only on the device until submitted (§16.11, D-044).

Manual entries continue to support both established formats:

- Exact start and end timestamps.
- Work date and total duration, without exact timestamps.

### 15.4.3 Submission and approval are separate concepts

The submission workflow does not replace the existing organization-wide approval policy.

- A submitted entry follows the current organizational approval policy.
- If approval is required, the entry enters the applicable approval workflow.
- If approval is not required, the entry is handled under the policy that applies to entries not requiring approval.
- Saving a draft does not constitute submission for approval.

The exact lifecycle state machine and approval transitions remain to be finalized. Submission is explicit rather than automatic (§16.11, D-044), and the approval policy applied to a submission is the one in force when it is received (§16.12, D-045).

---

## 15.5 Time-entry editing permissions and state handling

### 15.5.1 Editing in place

**Confirmed decision — Adopted recommendation.**

Authorized users may edit an existing time entry in place rather than having to create a replacement entry.

The existing record and its audit history must be preserved.

### 15.5.2 Editing permissions

**Accepted recommendation:**

| Actor | Editing authority |
|---|---|
| Volunteer | May edit their own entries — on any project they wrote them for, whether or not their assignment there has ended (§16.32, D-065). |
| Assigned coordinator | May edit any entry on a project they coordinate, whoever wrote it and whether or not that person is still assigned — **only while the organisation's `coordinatorsMayEditOrDeleteEntries` setting is on**; with it off the act is `403 FORBIDDEN` and the coordinator rejects with a reason instead (§16.32, D-065). |
| Organization administrator | May edit any time entry in the organization, always; the setting governs coordinators only (§16.32, D-065). |

These permissions do not automatically grant approval authority or conflict-resolution authority. Those are separate permissions governed by their respective rules.

**Amended 26 November 2026 (§16.32, D-065):** "entries belonging to volunteers assigned to a project they coordinate" became "any entry on a project they coordinate" — a coordinator's scope is the entry's project, not the author's current assignment — and the coordinator row acquired the organisation setting. The table governs the **edit**; deletion by a coordinator answers to the same setting, and reading an entry on the project and deciding it keep the authority D-051, D-058 and D-063 give them.

### 15.5.3 Editing by entry state

**Confirmed decision — Adopted recommendation.**

The editing permissions above apply across every entry state.
**Amended 24 November 2026 (§16.25, D-058):** a draft is not a server
state (D-044), and the remaining three are values of `approvalStatus` —
`pending`, `approved` and `rejected`, with `not_required` for an entry
nobody will review — each with the transitions D-058 fixes.

- **Draft:** Exists only on the volunteer's device (§16.11, D-044) and may be edited freely there. The server-side permissions below begin at submission.
- **Pending approval:** May be edited. The approval workflow must reflect the latest version of the entry.
- **Approved:** May be edited. Material changes may trigger renewed approval under the organization's policy. Previous approvals and changes remain in the audit history.
- **Rejected:** May be corrected and resubmitted. Rejection history is retained.

A coordinator editing a volunteer's pending entry does not require the volunteer to recreate it.

### 15.5.4 Material changes and reapproval

The existing direction remains that material changes to an approved entry may trigger reapproval when required by organizational policy.

**Answered 24 November 2026 (§16.26, D-059):**

- Which fields are material: the hours and the category. `notes` is not
  material (§16.26).
- A material edit to an `approved` entry returns it to `pending`
  immediately; an immaterial edit changes only `version` (§16.26).
- Repeated edits while awaiting reapproval are ordinary edits to a
  `pending` entry, each one a new `version` (§16.26, §16.16).

**Answered 25 November 2026 (§16.28, D-061):** detection is D-049's
version guard, and reconciliation is a `409 VERSION_MISMATCH` carrying the
current entry and the names of the fields that moved, which the person
re-applies by hand. Nothing retries, forces or merges on its own.

---

## 15.6 Time-entry deletion

**Resolved 25 November 2026 (§16.30, D-063).**

"Deleted" in this record means *marked as deleted*, never physically removed:
the row is retained under D-052 and every read that returned it before still
returns it. A submitted entry carries `deletedAt`, `deletedBy` and a required
`deleteReason`; deletion is a timestamped act rather than a status value, it
excludes the entry from reported hours, approval queues and the conflict set,
and nothing in the MVP undoes it.

- ~~Whether drafts may be permanently deleted or must be retained as discarded records.~~ Resolved: unsubmitted drafts are device-local, so discarding one is a device action (§16.11, D-044).
- ~~Whether submitted entries may be marked as void or erroneous.~~ Resolved — they are marked deleted (§16.30, D-063).
- ~~Whether voided approved entries must be excluded from valid reported hours.~~ Resolved — deleted entries, approved or not, are excluded from every total (§16.30, D-063).
- ~~Who may delete, discard, or void entries.~~ Resolved — the author at any approval status, a coordinator holding an active grant on the entry's project, or an administrator; project-less entries are administrator-only (§16.30, D-063).
- ~~What reasons and audit records are required for these operations.~~ Resolved — `deleteReason` is required, 1–500 characters, and every deletion is exactly one audit row (§16.30, D-063).

The previous recommendation against permanent deletion is now a decision:
nothing is removed, only marked.

---

## 15.7 Time-entry retrieval model

### 15.7.1 A common filtered retrieval model

**Confirmed decision — Adopted recommendation.**

The MVP will use a single filtered, paginated time-entry retrieval model rather than separate list endpoints for each role or use case.

The retrieval model will support filters for:

- Volunteer.
- Project.
- Activity.
- Work-date range.
- Initial submission-time range.
- Approval status.
- Conflict status.
- ~~Lifecycle status.~~ **Replaced 25 November 2026 (§16.30, D-063):** an
  entry has no lifecycle field; deletion is the `deleted` filter, inferred
  from `deletedAt`.

The exact endpoint paths, parameter names, request/response DTOs, and error envelope remain to be designed.

### 15.7.2 Default visibility

**Confirmed decision — Adopted recommendation.**

By default, the API returns all time entries the caller is authorized to see, including rejected entries and entries awaiting approval. Unsubmitted drafts are not included, because they never reach the server (§16.11, D-044).

- Volunteers see their own entries across all states.
- Coordinators see entries within their existing project-scoped authority.
- Organization administrators see all entries in their organization.

The client may organize results into tabs, sections, or views, but this is a UI concern rather than a requirement to create separate retrieval endpoints.

### 15.7.3 Explicit `volunteerId` filter

**Clarification to the retrieval model:**

The client will include `volunteerId` when retrieving entries for a volunteer, including when retrieving the active user's own entries. In that case, the requested ID matches the volunteer ID associated with the active account.

The server must independently enforce authorization. A client-supplied `volunteerId` is a filter, not proof of identity or permission.

### 15.7.4 Cursor-based pagination

**Confirmed decision — Adopted recommendation.**

The MVP will use cursor-based pagination.

- Default page size: **50 entries**.
- Maximum page size: **100 entries**.
- If the client requests a page size above 100, the server caps it at 100.
- The response includes a cursor when another page is available.
- The cursor format is specified in §16.2, and the list response field names are fixed in §16.5 (D-040).

### 15.7.5 Default ordering

**Confirmed decision:**

Time entries are ordered newest first by default, based on when the work occurred.

- Timestamp-based entries are ordered using their work timestamps.
- Duration-only entries are ordered using their work dates.
- A deterministic tie-breaker, such as entry ID, will be used to make ordering predictable for cursor-based pagination.

**Resolved 15 November 2026 (§16.3, D-038):** ordering is by work date, then effective start time, then entry ID; duration-only entries sort last within their date. **Amended 27 November 2026 (D-069, §16.36):** both are read from one stored local anchor, so the cursor is `[anchor, entry id]`.

### 15.7.6 Cursor and query consistency

**Confirmed decision:**

A cursor is tied to the original query context, including its filters and sort order.

- The client must retain the same filters and sort order when requesting subsequent pages.
- Changing a filter or sort order requires a new query without the previous cursor.
- The API should reject a cursor used with an incompatible query rather than silently applying unexpected pagination behavior.

**Resolved 15 November 2026 (§16.2, D-037):** encoding, integrity protection, expiration, and query-context validation are specified as opaque signed tokens.

### 15.7.7 Results changing during pagination

**Open question — Not yet decided.**

Two approaches were discussed:

- **Live results:** Each page reflects data available when that page is requested. The server attempts to minimize duplicates and omissions but does not guarantee a frozen snapshot.
- **Snapshot results:** The initial request establishes a consistent snapshot used for all subsequent pages.

**Resolved 15 November 2026 (§16.1, D-035):** live results confirmed. The recommendation recorded here was accepted.

---

## 15.8 Time-entry filters and query semantics

### 15.8.1 Work-date filters

**Confirmed decision:**

Both timestamp-based and duration-only entries use the same work-date filter.

- Every entry carries a local anchor, and its work date is the anchor's date.
- The filter is a half-open range over the anchor, built from the requested inclusive dates.

This lets clients retrieve entries for a reporting period without needing different filter semantics for each entry format.

**Amended 27 November 2026 (D-069, §16.36):** the two bullets above replace the earlier pair — a timestamped entry deriving its date in the organisation's zone at request time, and a duration-only entry reading a stored date. There is now one derivation, done once when the entry is written, and no filter branches on entry kind.

### 15.8.2 Inclusive date ranges

**Confirmed decision:**

Start and end dates are inclusive.

For example, requesting entries from `2026-10-01` through `2026-10-31` includes entries on both dates.

The boundaries are the local midnights of the requested dates, compared directly with the stored local anchor.

**Amended 27 November 2026 (D-069, §16.36):** the earlier form translated these boundaries into internal timestamps using the organization's configured time zone. With the anchor stored as a local reading, the boundaries are local midnights and no translation happens at request time.

### 15.8.3 Submission-time filters

**Confirmed decision:**

The MVP will support filtering by submission time independently of work date.

The API must distinguish:

- **Work date/time:** When the work occurred.
- **Initial submission time:** When the entry was first submitted to the server.
- **Last-modified time:** When the entry was most recently changed.

Editing an entry must not overwrite its initial submission timestamp.

This distinction is especially important for offline operation, where work may be recorded well before the entry reaches the server.

### 15.8.4 Project and activity filters

**Confirmed decision — Adopted recommendation.**

Both `projectId` and `activityId` filters are supported.

- A project filter returns entries associated with that project, including entries linked to its activities.
- An activity filter returns entries associated with that activity.
- If both are supplied, an entry must satisfy both filters.
- If the specified activity does not belong to the specified project, the API returns a validation error.
- Project-less entries remain retrievable without a project filter.

### 15.8.5 Volunteer filter

**Confirmed decision — Adopted recommendation.**

The API supports filtering by `volunteerId`.

- Volunteers may query their own entries.
- Coordinators may query entries within their project-scoped authority.
- Organization administrators may query entries for any volunteer in their organization.
- The server enforces authorization regardless of the requested ID.

### 15.8.6 Independent status filters

**Confirmed decision — Adopted recommendation.**

The API exposes independent filters for:

1. **Deletion**, `deleted=true|false`, inferred from `deletedAt` rather than a
   status value (§16.30, D-063). Unsubmitted drafts are not a server state
   (§16.11, D-044).
2. **Approval status**, such as pending, approved, rejected, or not requiring approval.
3. **Conflict**, a boolean `hasConflict` derived from the entries rather
   than a stored status (§16.29, D-062).

These are distinct concepts and must not be collapsed into one combined status field. The exact lifecycle and enum values remain to be finalized.

**Amended 24 November 2026 (§16.25, D-058):** the first filter is
withdrawn for the MVP — every server-side entry is submitted (D-044), so
there is no lifecycle field to filter on. The second carries the four
values D-058 fixes, and the first returns as the `deleted` filter now that
§16.30 has decided deletion (D-063). The rule that these are separate
concepts, never one combined field, stands.

**Amended again 25 November 2026 (§16.29, D-062):** the third filter is
`hasConflict=true|false`, computed from the volunteer's current entries rather
than read from a stored status. There is therefore no third state model to
finalize: a conflict is a property of a pair of entries, not a state in one
entry's row.

### 15.8.7 Combining filters

**Confirmed decision for MVP: AND semantics.**

Every supplied filter must match an entry for that entry to be returned.

For example, a request specifying a project, volunteer, and pending approval status returns only entries satisfying all three conditions.

Project/activity intersection semantics remain as specified above.

**Future enhancement:** Consider a user-selectable AND/OR mode. The future design must define whether OR applies across all filters or only within selected filter groups. OR behavior is not an MVP requirement.

### 15.8.8 Invalid filters

**Confirmed decision:**

Invalid filters and invalid filter combinations are rejected with a structured validation error.

Examples include:

- `startDate` occurring after `endDate`.
- An activity that does not belong to the specified project.
- Invalid parameter values or unsupported filter combinations.

The API must not silently ignore invalid filters and return results based on a broader query than the client intended.

**Response shape resolved 15 November 2026 (§16.4, D-039):** `400 VALIDATION_FAILED` with one `details.errors[]` entry per failing filter, all failures returned together.

### 15.8.9 Unauthorized filter values

**Confirmed decision:**

When a caller requests entries outside their authorization scope, the API returns a consistent, generic authorization error without disclosing protected information.

A valid but unauthorized volunteer ID must not reveal whether that volunteer or their entries exist outside the caller's permissions.

This behavior is distinct from a valid, authorized query that returns no matching entries.

**Resolved 15 November 2026 (§16.4, D-039):** a supplied but out-of-scope filter value returns `403 FORBIDDEN` with the same body as a nonexistent one, so the two cannot be distinguished. A valid authorized query with no matches returns `200` with an empty list.

---

## 15.9 Retrieval features deferred from MVP

### 15.9.1 Filtering by editor

**Confirmed decision — Deferred, with future consideration.**

The MVP will not support filtering time-entry lists by the person who last modified an entry, such as an `updatedBy` filter.

Audit history must still record changes and the actor responsible, according to the audit-history design. Deferring the filter does not mean deferring change tracking.

### 15.9.2 Filtering by time spent in a state

**Confirmed decision — Deferred, with future consideration.**

The MVP will not provide dedicated state-age filters such as:

- Unsubmitted drafts older than 30 days; these are device-local and outside the API's view (§16.11, D-044).
- Entries pending approval for more than 7 days.

The existing status, work-date, and submission-time filters remain available.

Future versions may introduce state-age filters if organizations need stale-draft reminders, approval-backlog reporting, or similar workflows.

---

## 15.10 Summary of newly established retrieval requirements

The following example is illustrative, not a finalized endpoint or parameter contract.

A request conceptually equivalent to:

```text
GET /v1/time-entries
    ?volunteerId={volunteerId}
    &projectId={projectId}
    &activityId={activityId}
    &startDate=2026-10-01
    &endDate=2026-10-31
    &approvalStatus=pending
    &pageSize=50
```

would request entries satisfying all supplied filters, provided that:

- The caller is authorized to access the requested entries.
- The activity belongs to the specified project.
- The date range is valid and inclusive.
- The requested page size is within the permitted limits.

The example does not establish the final route, query parameter names, enum values, cursor representation, or error schema.

---

## 15.11 Resource inventory additions and refinements

The existing conceptual resource inventory should account for the following concepts:

- **AssignmentRequest:** Represents a volunteer's pending, approved, rejected, or withdrawn request for project assignment when approval is required. No request is created for an immediately effective self-assignment.
- **Notification:** Represents a persistent in-app notification. Deleting a notification does not delete the underlying business record.
- **TimeEntry lifecycle:** The submission workflow must be represented separately from approval and conflict state. There is no server-side draft resource: drafts live on the device until submitted (§16.11, D-044).
- **Initial submission time:** Must be preserved independently of last-modified time.
- **Audit history:** Must preserve relevant edits and prior approval/rejection decisions.
- **Assignment history:** Ended assignments remain historical records; reassignment creates a new record.

The exact physical data model was open here and is settled: §16.36 (D-069) fixes the engine, the tables, the indexes and the migrations, and §16.37 (D-070) the constraints — coordinator assignments are `project_coordinators` grants rather than an assignment type, conflict information is computed rather than stored (§16.29), and audit history is an insert-only table (§16.34).

---

## 15.12 Outstanding decisions after this update

The following items are the questions this design stage carried. Each states its
own status, and a struck item names the decision that closed it; no item below
gates the contract any longer.

**Flags (28 November 2026):** every still-open item below carries the flag §17
defines — *Contract*, *Feature*, *Launch* or *Implementation* — so this list
states what blocks drafting rather than leaving it to be inferred from the prose.
A numbered item with no flag is settled, and says by which decision.

**No Contract gate remains (29 November 2026).** The Contract items were the
gates: each fixed a field, a type, an enum or a policy the request and response
shapes depend on. All are now settled — item 31's Contract half by D-083
(§16.50), item 17 by D-084 (§16.51), item 16 by D-085 (§16.52), item 18 by D-086
(§16.53), item 23 by D-087 (§16.54), item 24 by D-088 (§16.55) — so items 16, 17,
18, 23 and 24 are closed whole, and item 31 stays open only for its `Launch`
half, which does not gate drafting. Item 29 carries the flag because it is the
drafting work itself rather than a gap in front of it.

### Priority 1 — Time-entry lifecycle and approval

1. ~~Define the complete lifecycle state machine for drafts, submitted
   entries, pending approval, approved entries, and rejected entries.~~
   **Resolved 24 November 2026 — one approval axis with four values, a
   fixed transition table, and no lifecycle field (§16.25, D-058).**
2. ~~Define the exact behavior of approval when an entry is edited,
   including the meaning of a material change.~~ **Resolved 24 November
   2026 — materiality is a property of the fields changed, and an
   approved entry returns to `pending` when one of them changes
   (§16.26, D-059).**
3. ~~Decide what happens to pending entries when organizational approval settings change.~~ **Resolved 22 November 2026 — the policy in force at submission governs; later changes affect only later submissions (§16.12, D-045).**
4. ~~Define approval authority, including the boundaries of coordinator authority for project-less entries and other entries outside their projects.~~ **Resolved 23 November 2026 (D-051, §16.18):** approval authority is an active coordinator grant on the entry's project, excluding the entry's author, or the administrator role; project-less entries are administrator-only. Which categories of entry require approval at all remains open.
5. ~~Define the handling and reporting of invalid, out-of-period, or
   conflicting submissions that must be preserved rather than silently
   discarded.~~ **Resolved 25 November 2026 — three submission outcomes;
   a refusal stores nothing and the client holds the submission in a
   visible blocked state until it is corrected or deliberately discarded
   (§16.27, D-060).**
6. ~~Decide how edits made concurrently by multiple authorized users are
   detected and reconciled.~~ **Resolved 25 November 2026 — optimistic
   concurrency on an integer `version` with `409 VERSION_MISMATCH` (§16.16,
   D-049), and a collision answered with `current`, `changedFields` and a
   hand re-apply rather than a retry, a force or a merge (§16.28, D-061).**

### Priority 2 — Retrieval and pagination

7. ~~Decide whether pagination uses live results or a consistent snapshot.~~ **Resolved 15 November 2026 — live results confirmed (§16.1, D-035).**
8. ~~Define the stable ordering of mixed timestamp-based and duration-only entries.~~ **Resolved 15 November 2026 — start-time anchor, duration-only entries last within their date (§16.3, D-038).**
9. ~~Specify cursor structure, validation, expiration, and response fields.~~ **Resolved — opaque signed tokens (§16.2, D-037), with the list response body fixed as `items` / `nextCursor` / `pageSize` (§16.5, D-040).**
10. ~~Define the exact validation and authorization error codes, HTTP status codes, and error envelope.~~ **Resolved 15 November 2026 — custom envelope with `code` as the contract, status and disclosure rules fixed (§16.4, D-039).**

### Priority 3 — Project lifecycle and permissions

11. ~~Decide who may archive projects and activities.~~ **Resolved 18 November 2026 — coordinators within their project remit, administrators organization-wide, no approval step (§16.6, D-041).**
12. ~~Decide how archival affects active assignments, pending requests, and historical time entry.~~ **Resolved 18 November 2026 — dated boundary: volunteer assignments end, pending requests cancel, pending entries stay reviewable, pre-archival work stays valid, running timers stop into pre-filled drafts on the volunteer's device (§16.9, D-042; §16.11, D-044).**
13. ~~Decide whether archived projects or activities can be restored.~~ **Resolved 18 November 2026 — reversible by the same authority, without reviving assignments (§16.10, D-043).**
14. ~~Confirm whether coordinators may resolve conflicts for volunteers
    assigned to their projects and how project-less entries are treated.~~
    **Narrowed 25 November 2026 (§16.29, D-062):** there is no separate
    resolve act — resolving is editing or rejecting (D-047) — so what
    remained was who may edit or reject another volunteer's entry.
    **Resolved 26 November 2026 (§16.32, D-065) —** the author by
    authorship, an administrator always, and a coordinator holding an active
    grant on the entry's project while the organisation's
    `coordinatorsMayEditOrDeleteEntries` setting is on; a coordinator's scope is the
    entry's project rather than the author's current assignment; project-less
    entries are the author's or an administrator's.
15. ~~Finalize whether volunteer and coordinator assignments use a generalized resource or separate resources.~~ **Resolved 27 November 2026 — a coordinator is a `project_coordinators` grant and never an assignment type, so there is no generalized assignment resource to design (§16.37, D-070).**
16. ~~**Contract** (for the requests; the entry half is settled).**~~ **Entry half settled 26 November 2026 (§16.32, D-065 rule 13):** departure changes nothing about a time entry — a pending entry stays pending and reviewable by the project's remaining coordinators and its administrators, an approved entry stays approved, and nothing is reassigned, auto-approved or auto-rejected when an assignment ends. **Request half settled 29 November 2026 (§16.52, D-085):** a project departure cancels no request, a membership ending cancels every pending one in the transaction that ends it, and the fifth status `cancelled` names the act's actor, not the volunteer.
17. ~~**Contract.** Finalize timestamp and timezone semantics for assignment boundaries.~~ **Resolved 29 November 2026 (§16.51, D-084):** an assignment's interval is two instants plus the organisation-zone dates they fell on, written once and never recomputed; the end instant is whatever the ending act writes, and eligibility compares the entry's frozen work date to those frozen dates — date-level at the start, and for a timestamped entry its end instant against the boundary within D-057's five-minute tolerance — while a duration-only entry may use the whole boundary date, the inclusive date §5.5's owner chose. §16.37's deferral of the interval's column types is closed with it.
18. ~~**Contract.** Decide the membership-revocation rules and whether revoked memberships may be restored.~~ **Vocabulary settled 27 November 2026 — a membership's status is `active`, `inactive` or `removed` (§16.37, D-070). Restoration answered 28 November 2026 (§16.48, D-081):** nothing is restored — a removed person may rejoin, and the rejoin writes a new membership with the role an administrator gives it, never the old one. **Act resolved 29 November 2026 (§16.53, D-086):** `POST /v1/memberships/{id}/removal`, administrator only, `200` with the membership, idempotent by outcome, `409 LAST_ADMINISTRATOR` when it would leave none, and one transaction that ends the membership, its grants, its assignments and its pending requests. `inactive` still has no route, because suspension is deferred (§15.2.1).

### Priority 4 — Entry deletion and operational details

19. ~~Decide whether drafts may be permanently deleted or must be retained as discarded records.~~ **Resolved 22 November 2026 — drafts never reach the server, so discarding one is a device action (§16.11, D-044).**
20. ~~Define whether submitted entries may be voided and the associated
    permissions, audit requirements, and effect on reported hours.~~
    **Resolved 25 November 2026 — entries are marked deleted with a
    timestamp, a named actor and a required reason; deleted entries leave
    the reports, the queues and the conflict set, and nothing restores them
    (§16.30, D-063).**
21. ~~Finalize overlap warning and review behavior.~~ **Resolved 25
    November 2026 — the flag and its pair list are derived on every read,
    the filter is a boolean, approval warns and proceeds, and no
    notification is stored; the client surfaces it on the create, the
    replay and each bulk-sync result (§16.29, D-062).**
22. ~~Decide whether project-less activity descriptions are stored separately from optional notes.~~ **Resolved 27 November 2026 — the entry's free-text field is `notes`, and a project-less entry's `description` stands in place of an activity (§16.37, D-070; §16.42 gives the import file the same shape).**
23. ~~**Contract** (for the profile fields and address changes; verification is settled).~~ **Verification answered 28 November 2026 — there is none.** The instance has no outbound channel and nothing is ever sent to an address (§16.45 rule 11; §16.46 rules 8 and 13, D-078 and D-079), so an address is a unique claim and never a proof, at registration and at any later change alike. **Resolved 29 November 2026 (§16.54, D-087):** two fields — a display name and an address — edited by their owner at `PATCH /v1/me`; an administrator cannot edit either; a collision is `409 EMAIL_IN_USE`; and a coordinator-facing directory carries no address.
24. ~~**Contract** (for the part still open).**~~ **Entry submissions settled:** an approval-policy change applies only to submissions received after its effective time (§16.12, D-045). **Resolved 29 November 2026 (§16.55, D-088):** the rule is general — the policy at submission governs, a change splits the queue by the submission instant, nothing pending is auto-approved, rejected or cancelled, and a setting that gates an act rather than a submission is read when the act is attempted.
25. ~~Define notification retention and whether administrators can manage other users' notifications.~~ **Administrator access settled 26 November 2026 — they cannot: a mailbox is the caller's own and no route takes another person's id (§16.35, D-068). Retention settled 28 November 2026 (§16.39, D-072): a month after reading capped by the organisation's mailbox window, that window when unread, never beyond 24 months, enforced by the in-process sweep D-073 decides (§16.40).**

### Priority 5 — API contract and implementation

26. ~~**Contract** (for the credential; hosting and sessions are settled). Choose the authentication method/provider and determine whether authentication is managed or self-hosted.~~ **Resolved 28 November 2026 (§16.45, D-078):** there is no credential. An administrator issues a single-use enrollment grant — twelve characters or a QR, 48 hours, five attempts — redeemed once per device at `POST /v1/auth/enroll`, which mints a D-056 session; no password, no email, no third party. Hosting had already resolved to self-hosted per instance (§16.17, D-050), and D-078 amends D-056's session limits to 180 days idle and 400 days absolute. **Amended 28 November 2026 (§16.46, D-079):** self-registration returns behind a join ticket, so §3.2's flow is partly reinstated — the credential itself is unchanged, and no route creates a password.
27. ~~**Launch** — and **Contract** if it turns out to be a route rather than an installation step. Design the first-administrator bootstrap process.~~ **Resolved 28 November 2026 (§16.44, D-077).** It is an installation step and not a route, so the conditional flag resolves to **Launch**: one command run at the instance's own shell, writing the organisation row, one user and one active `administrator` membership in one transaction, refusing once an administrator exists, auditing nothing, and creating no credential. The number of Contract items in this list is unchanged by it.
28. ~~Finalize database schema, constraints, and transaction requirements.~~ **Resolved 27 November 2026 — the engine, the stored anchor, the migrations, the indexes and the transaction boundaries are fixed (§16.36, D-069), and the per-table constraints, the uniqueness rules and the columns each of them fixes are recorded table by table (§16.37, D-070). What no decision has introduced — the assignment interval's types, the profile fields, the anchor's zone column — stays with its own item rather than this one.**
29. **Contract** — this is the drafting work itself, not a gap to close before it. Define endpoint paths, HTTP methods, request/response DTOs, validation rules, and error codes.
30. ~~Design offline synchronization operations, change tracking, retry/idempotency behavior, and conflict responses.~~ **Resolved 25 November 2026 — retry and idempotency are the entry id as the deduplication record with `version` guarding writes (§16.16, D-049), conflict responses are `409 VERSION_MISMATCH` carrying `current` and `changedFields` (§16.28, D-061), and change tracking is a per-organisation `changeSeq` with a pull feed of the caller's own entries, deletions included (§16.31, D-064).**
31. ~~**Contract** for the compatibility policy.~~ **Compatibility policy resolved 29 November 2026 (§16.50, D-083):** inside `/v1` the contract changes additively only; a breaking change becomes a new major path served beside it; `/v1` is retired by a project release no earlier than 12 months after the app release that speaks its successor, announced with `Deprecation` and `Sunset`, and afterwards every `/v1` path answers `410 API_VERSION_RETIRED` before authentication. **URL versioning was settled on 24 November 2026:** every route is prefixed `/v1`, and every path in this record is written that way. **The item remains open, and remains flagged `Launch`, for its other half — security controls, deployment, backups and monitoring — which no decision has taken up.** Deployment is per instance (§16.17, D-050), so API version skew between an installed app and an instance that upgrades on its own schedule is a supported state rather than a hypothetical.

Items outside the Contract flags may be combined or deferred where appropriate. The Contract-flagged items may not: they are settled before drafting, or the contract states them by accident.

---

## 15.13 Recommended next step

Continue resolving the remaining lifecycle and permission questions one at a time.

**Superseded:** the immediate question recorded here — live results versus a consistent snapshot — was resolved on 15 November 2026 in favour of live results (§16.1, D-035). The current next step is recorded in the outstanding-decisions list at the head of §16.

Once the core lifecycle, authorization, and conflict-handling rules are sufficiently clear, begin drafting the API contract rather than attempting to resolve every implementation detail in advance.

The contract should explicitly identify which behaviors are finalized, which are implementation choices, and which remain deferred.

------------------------------------------------------------------------

# 16. Supplementary Decision Record — Updates Since 28 October 2026

**Update date:** 15 November 2026; decisions D-035–D-093 recorded through 23 December 2026  
**Purpose:** Record decisions taken after §15, and register follow-up decisions that were explicitly deferred. Decision IDs continue from the §12 register; decisions recorded in §15 were not assigned IDs and remain unnumbered there.

**Numbering convention (18 November 2026):** the numbered sections here are append-only. A new decision takes the next unused number at the end of §16, so no existing section number, and no reference to one, changes when a decision is recorded. Numbers are never reused: the section numbered 16.8 was the outstanding-decisions list before it became the unnumbered list below, which is why nothing cites that number. That list is the only part of §16 rewritten as decisions land.

## Outstanding decisions (maintained in place)

**Nothing here is still outstanding (30 November 2026).** Retrieval is specified
end to end — live pages (§16.1), a total order (§16.3), an opaque cursor (§16.2),
one response body (§16.5) — and the project lifecycle is closed out: authority
(§16.6), effects (§16.9), restore (§16.10). The five items this list carried:

1. ~~**Import/export mechanism**~~ (§16.7, D-036) — **Resolved 28 November 2026.** Export by §16.41 (D-074) and import by §16.42 (D-075). §16.7's six questions are answered in place, B20 is closed, and the import file's requirements are written there in the language of whoever prepares the spreadsheet.
2. ~~**Counting for UI elements**~~ — **Resolved 28 November 2026 (§16.43, D-076).** One caller-scoped `GET /v1/me/counts` returns three integers — unread notifications, approvals awaiting the caller, and assignment requests awaiting the caller — computed at read time from the same predicates as the lists they summarise, on existing indexes or on §16.36 rule 11's accepted scan, with no new index and no count anywhere else. The coordinator's badge is one number across all their projects. **Amended 30 November 2026 (§16.58, D-091):** the route returns a fourth integer to an administrator while `projectCreationRequiresApproval` is on — `pendingProjectCreationRequests` — so the figure is four for an administrator and two or three for everyone else, counted the same way.
3. ~~**Anonymisation, revisited**~~ — **Resolved 28 November 2026 (§16.38, D-071).** D-052's trade was taken up on its own terms: erasure stays as one administrator act that pseudonymises the user row, the replacement name is "Former member", the address is one sentinel, the mailbox is emptied under the erasure's single row, and what erasure cannot protect is written down instead of promised away.
4. ~~**Retention policy**~~ — **Resolved 28 November 2026 (§16.39, D-072).** The record and the audit trail are never deleted; a session goes 30 days after it ends; a notification goes a month after it is read or at the organisation's mailbox window, never beyond 24 months; and the organisation sets that window and the window for resolved assignment requests, nothing else. §16.38's legal gap is answered for the record by deciding that it has no period, and remains open for the jurisdiction and the basis.
5. ~~**The retention sweep**~~ — **Resolved 28 November 2026 (§16.40, D-073).** An in-process run at boot and daily at 03:00 in the organisation's time zone, one runner at a time under its own advisory lock, 500 rows a transaction and 10,000 a class a run, failures logged rather than fatal, one log line per run and no API surface. Two indexes on `notifications` are the only schema it adds.

**Where the rest is recorded.** The items this list never carried — those
inherited from §15.12 and §13, and the backlog B1–B20 in §17 — are tracked there
rather than repeated here: §15.12's preamble records that no Contract gate
remains, and §17 gives every backlog row its disposition. Only B3 is deferred
rather than decided, because the server timer it describes left the MVP (D-048,
§16.15). This list is rewritten in place if a new item appears, which is why
§16's numbering skips 16.8.

## 16.1 Retrieval consistency: live results

**Confirmed decision (D-035) — 15 November 2026.**

Time-entry retrieval uses **live results**. Each page reflects server state at the time that page is requested. The server does not hold a snapshot, materialise a result set, or freeze membership across a client's scroll session.

**Guarantee the API provides:**

- Keyset ordering is total and deterministic, so entries inserted during a scroll do not cause an entry to appear on two pages.
- An entry may be **repeated or omitted** within a scroll session if its ordering key changes mid-session — for example, an edited work date moving the entry across the cursor frontier.
- An entry may **appear late** on a later page if it synchronises in with a work date older than the cursor frontier. This follows from offline capture (§7.1, §7.3) and is expected behaviour, not a defect.

**Client obligations:**

- Deduplicate displayed or acted-on entries by entry ID.
- Treat a scroll session as a view of current state; refresh rather than assume completeness.

**Considered and rejected:**

- **Consistent snapshot.** Requires per-session server state — materialised ID lists with TTL, cleanup, and a cap on concurrent sessions — and cannot hold a database transaction open across stateless HTTP requests. Freezing contents as well as membership would additionally require historical row versions.
- **Live results with an `asOf` submission-time watermark.** Cheap, and implementable from the initial-submission timestamp already required by §15.8.3, but it dampens only insert churn: in-place edits (§15.5.1) still change rows inside the window. The guarantee would be partial while appearing to be a snapshot.

**Forward compatibility:** cursors remain opaque and query-bound (§15.7.6), so an optional explicit-consistency parameter can be added later without breaking the contract.

**Rationale:** the reporting need that would justify snapshots is distinct from interactive listing, and is addressed by the report export in §16.41 (D-074) rather than by adding snapshot semantics to list pagination.

## 16.2 Cursor encoding: opaque signed tokens

**Confirmed decision (D-037) — 15 November 2026.**

Time-entry cursors are opaque, stateless, signed tokens. A cursor is not stored server-side, has no expiry, and conveys only a position in a result set.

**Format:** `kid.payload.signature` — a key identifier, a base64url-encoded JSON payload, and a base64url HMAC-SHA256 signature over the exact payload bytes. The key identifier is emitted first so the server can select a verification key before parsing anything.

**Payload fields:**

- `v` — format version (integer), so the payload can change without breaking clients holding older cursors.
- `k` — the ordering tuple of the last row returned, fixed in §16.3: `[local anchor, entry ID]` (§16.36, D-069). It is a total-order tuple ending in the entry ID tie-breaker.
- `q` — fingerprint of the normalised filter set and sort order, HMAC-SHA256 truncated to 16 bytes.
- `e` — the installation's cursor epoch: an integer bumped when the database is restored or rebuilt, so a cursor minted before the restore is refused rather than silently honoured (§16.36, D-069). **Added 27 November 2026 (D-069).**

**Rules:**

- The fingerprint covers filters and sort order only. `pageSize` is excluded, so a client may change page size mid-scroll without an error.
- Tokens longer than 1 KiB are rejected before parsing.
- Cursors have no expiry. Because retrieval is live (§16.1) and a cursor is only a keyset position, an old cursor remains valid and resumes from that position after any length of time. A restore is the one exception, and it is detected rather than timed: the epoch in `e` no longer matches, so the cursor fails cleanly instead of resuming into a history that moved (§16.36, D-069).
- Cursors are signed but not encrypted. Their contents — entry ID, sort value, and a fingerprint of filters the caller itself supplied — are not secret.
- Integrity is for diagnosability, not access control. A malformed or tampered token produces a clean error instead of a surprising page. Authorization is re-evaluated on every request (§4.5); a cursor never conveys or widens access.
- Key rotation uses the `kid` prefix: the previous key is accepted during rotation, and cursors minted before rotation fail cleanly as `INVALID_CURSOR`, after which the client restarts pagination. The signing key is a 32-byte secret from configuration, never from source.
- Implementation is a self-contained module — encode, decode, fingerprint — with no database or HTTP dependency, called from the HTTP layer. This follows the layering principle in §11.

**Error behaviour (codes fixed here; envelope deferred to the error-envelope decision):**

- `400 INVALID_CURSOR` — undecodable, bad signature, unknown version, oversize, or an install epoch that no longer matches (§16.36, D-069). Remedy: restart pagination.
- `400 CURSOR_QUERY_MISMATCH` — fingerprint does not match the supplied filters or sort order (§15.7.6). Remedy: a client bug or a filter change without a reset; it must not be silently accepted.

**Considered and rejected:**

- **Transparent parameters** such as `afterId`, `afterSortValue`, and `sort=…`. Readable in transport and trivial to debug, but they expose ordering internals as public contract, prevent query-mismatch detection, and couple existing app versions to current sort semantics.
- **Encrypted cursors.** Hides non-secret contents at the cost of additional key management, with no confidentiality benefit.

**Resolved:** the representation of `k` is fixed by the ordering decision in §16.3.

## 16.3 Entry ordering: mixed timestamp and duration-only

**Confirmed decision (D-038) — 15 November 2026. Amended 27 November 2026 (D-069, §16.36).**

Time-entry lists are ordered newest first by one stored value — the entry's **local anchor**, the local date and time of the work on the organisation's clock — then by entry ID:

```sql
ORDER BY local_anchor DESC,
         id DESC
```

**Why this was amended.** The original form derived the date and the time at read time from the start instant, and said three paragraphs later that the schema would have to index that derivation. Both halves could not hold: an index is a pre-sorted shelf, and a value computed during the query has no shelf to stand on. Ordering by one value written at save time is what makes the ordering indexable, and it is what removes the `COALESCE`, the third cursor element and the branch between the two kinds of entry. §16.36 records the column, the index and the check that keeps it honest.

- `local_anchor` is written by the server when the entry is created or a date-bearing field of it changes — never at read time and never by a client (§16.36 rule 2).
- A timestamped entry is anchored at its **start**, not its end: 10:00–13:00 on 21 November, as the pantry's clock reads it, is anchored at `2026-11-21 10:00:00`, whatever that instant is in UTC.
- A duration-only entry is anchored at its work date, `00:00:00`, because it makes the least precise claim about when the work happened. The server does not invent a time of day (§6.5). Descending, it lands at the bottom of its date group — except against a timed entry beginning at exactly `00:00:00` local, which ties with it and is separated by the entry ID.
- Filtering and ordering read the same column, so they cannot disagree about which date an entry belongs to (§15.8.1).
- The entry ID terminates the ordering, making it total and stable — the property D-035's guarantee depends on.

**Cursor tuple.** D-037's `k` is therefore two parts, not three:

```
k = [ "2026-11-21T10:00:00", "<entry-id>" ]
```

The anchor is always present — a duration-only entry carries the start-of-day value rather than a null — so cursor comparison is a plain row comparison on `(local_anchor, id)` that NULL semantics cannot trip.

**Consequences for schema and indexing (§15.12 item 28):** ordering, the date filter and the cursor all read `local_anchor`, so one index — `(volunteer_id, local_anchor DESC, id DESC)` — answers the list, and the date filter is a half-open range on the same column (§16.36, D-069). No ordering clause carries an expression, no `COALESCE` appears in a query, and no index has to be rebuilt when the organisation's time zone changes.

**Accepted consequences:**

- "Newest first" means newest **started**. A session beginning at 16:00 and ending at 20:00 sorts below a ten-minute entry at 19:00.
- Duration-only entries cluster at the bottom of their date group.
- **The order is fixed when the entry is written.** A later change to the organisation's time zone applies to entries written after it and leaves earlier anchors where they were filed, so an October report does not change because a setting changed in December (§16.36 rule 4).
- **The anchor is a copy, and copies can drift.** It is a second record of a fact the instant already holds. It is accepted because it has one writer, one direction and a check — a job comparing it against `started_at AT TIME ZONE zone` — and because the alternative is an ordering that cannot be indexed at all. **Amended 27 November 2026 (D-069, §16.36):** the original bullet rejected the stored copy as a duplicate of the source of truth and then required it to be indexed; the amendment removes that contradiction in favour of one stored value with one writer.

**Considered and rejected:**

- **End-time anchor.** Requires a special case for running timers ("as if it ended now"), which makes an entry jump position the moment the timer stops — movement across the cursor frontier that D-035 exists to limit.
- **Work date only, with entry ID as the sole tie-break.** Cheapest to index and immune to time-of-day edits, but same-day entries would order arbitrarily, and "what happened today" is the common review case.
- **Submission-time ordering.** Decouples order from work time, so an entry syncing from an offline device a week late appears at the top; contradicts §15.7.5.

**Deferred:** client-selectable sort orders, including approval-age ordering ("oldest pending first"), which belongs with the state-age filters deferred in §15.9.

## 16.4 Error envelope

**Confirmed decision (D-039) — 15 November 2026.**

Errors use the envelope already illustrated in §10.5, now confirmed as the contract shape:

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "One or more filters are invalid.",
    "requestId": "b3f1c0de-…",
    "details": {
      "errors": [
        { "path": "startDate", "code": "DATE_RANGE_INVERTED", "message": "startDate must not be after endDate." }
      ]
    }
  }
}
```

**Envelope rules:**

- `code` is the contract. Clients branch on `code` and never parse `message`; `message` is human-facing and may change without notice.
- `requestId` appears on every error and is echoed in server logs and audit records.
- `details` is optional. For validation failures it carries `errors[]`, one level deep, each entry exactly `{path, code, message}`. Unconstrained `details` that differs per endpoint is rejected.
- Content type is `application/json`.
- `message` never echoes identifiers, internal exception text, or stack traces.

**Status and code mapping:**

| Status | Codes | Trigger |
|---|---|---|
| `400` | `VALIDATION_FAILED` (with field codes), `INVALID_CURSOR`, `CURSOR_QUERY_MISMATCH`, `MALFORMED_REQUEST` | Invalid filters or combinations (§15.8.8), cursor failures (D-037), unparseable body. The field codes inside `details.errors[].code` are open-ended, but the ones this record names — `DATE_IN_FUTURE` (§16.24, D-057) among them — are listed with the status that carries them |
| `401` | `UNAUTHENTICATED` | Missing, malformed or expired credentials, a revoked or ended session, and a reused refresh token — all indistinguishable (§16.23, D-056) |
| `403` | `FORBIDDEN` (with field codes), `MEMBERSHIP_PENDING`, `JOIN_CLOSED`, `SIGN_IN_CLOSED` | Authenticated, but a supplied **filter value** lies outside the caller's scope (§15.8.9); a valid session whose membership is still `pending`, which reaches nothing until an administrator approves it (§16.46, D-079); a join ticket that is closed, expired, revoked, exhausted or unknown (§16.46, D-079); a sign-in request denied, expired or swept with its ticket (§16.47, D-080) |
| `404` | `NOT_FOUND` | Addressed resource absent **or** outside scope — identical status and body either way |
| `409` | `CONFLICT`, `VERSION_MISMATCH`, `DATE_NOT_ELIGIBLE`, `INVALID_TRANSITION`, `LAST_ADMINISTRATOR`, `LAST_COORDINATOR`, `IMPORT_ALREADY_APPLIED`, `SIGN_IN_UNAVAILABLE` | State conflicts, including the in-place edit path of §15.5, an entry date outside the volunteer's eligibility (§16.24, D-057), and an approval decision the entry's state does not allow (§16.25, D-058). `VERSION_MISMATCH` alone carries `details.changedFields`, the names of the fields that moved (§16.28, D-061). A re-uploaded import file carries `IMPORT_ALREADY_APPLIED` (§16.42, D-075). A registration whose address already belongs to a live account carries `EMAIL_IN_USE`, one whose person is already a member here carries `ALREADY_A_MEMBER` (§16.46, D-079), and a sign-in attempt whose address resolves to no member who may sign in carries `SIGN_IN_UNAVAILABLE` (§16.47, D-080), identical for an address that does not exist and one that does; a membership removal or demotion that would leave no active administrator carries `LAST_ADMINISTRATOR` (§16.53, D-086), and ending a coordinator grant that would leave its project with no active coordinator carries `LAST_COORDINATOR` (§16.59, D-092) |
| `410` | `API_VERSION_RETIRED` | Every path under a version this instance no longer serves, refused before authentication, with `details.supportedVersions` naming the ones it does (§16.50, D-083) |
| `413` | `PAYLOAD_TOO_LARGE`, `EXPORT_TOO_LARGE`, `IMPORT_TOO_LARGE` | Body over the 1 MiB cap, refused before it is parsed (D-053, §16.20); a report export over 100,000 rows (§16.41, D-074); an import over 10,000 rows (§16.42, D-075) |
| `429` | `RATE_LIMITED` | Token bucket exhausted; carries `Retry-After` (D-053, §16.20) |
| `500`, `503` | `INTERNAL_ERROR`, `SERVICE_UNAVAILABLE` | No internals, no identifiers |

**Disclosure rules:**

- Identifiers supplied as **filters** return `403 FORBIDDEN` whether the value does not exist or merely lies outside scope. A filter is a scope claim by the caller.
- Identifiers addressed in the **path** return `404 NOT_FOUND` in both cases. Addressing an object already asserts something about it.
- Both collapse existence, as §15.8.9 requires. The real reason goes to the server log and audit record under `requestId`, never into the response.
- A valid authorized query with no matches returns `200` with an empty item list. This is the distinction §15.8.9 insists on.

**Code governance:**

- One `code` has one meaning permanently. Retiring a code means deprecating it, never reusing it. The code inventory therefore depends on the API versioning decision (§15.12 item 31), and the full per-endpoint inventory belongs to contract drafting (§15.12 item 29).
- All failing fields are reported together, not first-failure-only: round trips are expensive for a device that has been offline for a week.
- Validation errors are raised only for fields the caller actually supplied.
- One validation status (`400`). A `400`/`422` split is rejected as a distinction clients routinely get wrong.
- No `retryable` flag yet. It belongs with retry semantics in the sync design (§15.12 item 30), where it can be defined per code. **Answered:** D-049 (§16.16) classifies by status rather than by a per-code flag, and D-053 (§16.20) puts `429` in the retry class while every other `4xx` is terminal for that request.

**Considered and rejected:**

- **RFC 9457 `application/problem+json`.** More conventional, and tooling exists, but its canonical dispatch key is a `type` URI that must be hosted and kept stable forever, it would require rewriting the §10.5 illustration, and sync-conflict detail would land in extension members at the least prescriptive part of the specification. Adopting it later is additive: `type` and `title` can be added alongside `code` without breaking clients.
- **Bare `{ "code": … }`.** Smallest response, but no room for field-level errors or correlation.
- **`403` for out-of-scope addressed resources.** Discloses existence, contradicting §15.8.9.
- **`200` with an empty list for out-of-scope filter values.** Indistinguishable from a legitimate no-match, which §15.8.9 explicitly rejects.

**Open:** the per-endpoint code inventory, and the status representation of an out-of-period submission (§10.5, §15.12 item 29).

## 16.5 Paginated list response body

**Confirmed decision (D-040) — 18 November 2026.**

Every paginated list endpoint returns a flat body with exactly three members:

```json
{
  "items": [ … ],
  "nextCursor": "<opaque token>",
  "pageSize": 50
}
```

**Field rules:**

- `items` — the array of resource representations. An empty array is a valid, successful result (§16.4); the member is never omitted.
- `nextCursor` — always present. `null` on the final page; otherwise the opaque token defined in §16.2, returned unchanged by the client as the `cursor` query parameter. No `hasMore` companion: `nextCursor !== null` means more rows exist, and a second flag could only ever disagree with it.
- `pageSize` — the **effective** page size applied to this page, not the requested one. It can be lower than the request because of the default of 50 or the 100-row cap (§15.7.4), so echoing the applied value tells the client how wide the page actually was.
- Flat shape, no nesting under `pagination`, `meta`, or `data`. These names become part of the contract: renaming them is a breaking change (API versioning, §15.12 item 31).

**Deliberately absent:**

- **No total count.** Counting — unread notifications, pending requests, and other badge figures — is computed in the API business layer and served by the endpoints that ask for it; it is not page metadata. Decided rather than rejected: §16.43 (D-076) gives the badges one caller-scoped route, and no list gains a total.
- **No page number, and therefore no "page 3 of 25".** A page label needs three things the contract does not provide: a total to divide, a page size fixed for the session, and a set that does not change between requests. "Of 25" is only honest under a stable snapshot, which D-035 rules out for interactive listing, so the denominator would drift mid-scroll and pages could overlap. Position is different and free: "rows 101–150" needs no server support, because the client already knows how many rows it has received.
- **No navigation links**, no per-page `requestId` (errors carry one, §16.4), no `meta` object.

**Considered and rejected:**

- **Namespaced `pagination: { nextCursor, pageSize, hasMore }`.** Groups related fields, but adds a level of nesting for three members and invites unrelated metadata to accumulate in a response that should be a page of data.
- **`hasMore` beside `nextCursor`.** Two representations of one fact, which can drift apart.
- **`data` or `results` instead of `items`.** `data` collides with payload naming used elsewhere, and `results` reads as a report or aggregate rather than a page.

**Accepted consequences:**

- One response shape for every paginated list, so a client writes one loop and reuses it.
- "How many pages are there?" is unanswerable from this response by design (§16.1). A UI that must show a denominator brings its own snapshot semantics through the report export (§16.41, D-074).

## 16.6 Project and activity archive authority

**Confirmed decision (D-041) — 18 November 2026.**

Archiving is part of managing a project, not a separate privilege, and it does not require administrator approval.

| Actor | May archive |
|---|---|
| Organization administrator | Any project or activity in the organization |
| Coordinator assigned to the project | That project, and any activity within it |
| Coordinator not assigned to the project | Nothing — the project is outside their scope (D-009) |
| Volunteer | Nothing |

**Rules:**

- Authorization is evaluated against the project assignment, not the role alone (§4.5). It is the same remit that lets a coordinator create and manage a project (§5.1) and remove its last coordinator (§15.3.1).
- Restore uses the same permission; its mechanics are fixed in §16.10 (D-043).
- A project outside the caller's scope returns `404 NOT_FOUND`, indistinguishable from one that does not exist (D-039, §15.8.9).
- Archival is idempotent: archiving an already-archived project leaves it archived rather than raising an error, because an offline client resends a queue the server may already have applied (§15.12 item 30).
- Archival writes an audit event recording actor, project, timestamp, and any reason supplied. A reason is optional in the MVP; the event is not.
- Archiving a project the coordinator is assigned to changes their own access in the same request. Like self-removal (§15.3.1) it is permitted, with a confirmation prompt.
- Administrators can reverse any coordinator's archival, so no coordinator action is final.

**Considered and rejected:**

- **Administrator-only archiving.** Tightest control, but makes administrators a bottleneck at the routine end of every project, leaves ended projects active and still accepting entries while approval waits, and contradicts coordinators managing the projects they run.
- **Coordinator initiates, administrator approves.** Would require a pending-archive state to design, notify, expire, and display, and two people to close one project.
- **An organization-level setting**, like the assignment-approval setting in §5.3. Additive later if an approval step is ever wanted above the default permission; rejected for the MVP as an unnecessary settings surface.

**Accepted consequences:**

- The actions requiring administrator sign-off stay few: roles, memberships, organization settings.
- The interface must confirm before archiving, because restoring does not bring back the assignments that archival ends (§16.10, D-043).
- A project with no coordinator can be archived only by an administrator.

## 16.7 Follow-up: import/export mechanism

**Export: resolved 28 November 2026 (§16.41, D-074). Import: resolved 28 November 2026 (§16.42, D-075).**

A dedicated import/export mechanism was registered here as D-036 and deliberately kept out of MVP retrieval-pagination design. Export has since been taken up as D-074 (§16.41): the report route serialises the same read as JSON or CSV, an administrator may take the file, and the record says what one row of it holds. Import was recommended out of the MVP's scope, put back in on the same day, and decided the same day as D-075 (§16.42): one CSV of time entries, every row checked by the routes' rules, the whole file or none of it, and one audit row naming the file.

The six questions this section listed, answered where they are answered:

- **Export scope and formats.** JSON and CSV on `GET /v1/reports/hours`, selected by `format=json|csv` (§16.41 rule 1). JSON keeps §16.33's grouped body; CSV streams the detail rows those totals were summed from. PDF does not ship. The output is a figure as of its read, not a stable document: a closed period changes when an approval or a deletion lands in it (§16.33), and the read date is what makes a quoted number auditable.
- **Totals and detail rows from one read.** Yes — one read-only transaction at `REPEATABLE READ`, with the grouped sums and the detail rows taken from the same result set (§16.41 rule 2). Snapshot pagination is still not how a list works (§16.1).
- **Large ranges and job-style exports.** No. The export is synchronous and streamed, capped at 100,000 rows and 60 seconds, and refused as `413 EXPORT_TOO_LARGE` before the first byte when the count exceeds the cap (§16.41 rule 3). Nothing is stored, so there is nothing to deliver, retain or expire.
- **Permission model.** Administrators only, across the whole instance (§16.41 rule 5). A coordinator's reporting is the JSON report scoped to their projects, not the bulk file.
- **Whether an import exists in the MVP.** It does, and it is decided: one CSV of time entries against members, projects, activities and assignments that already exist; administrators only; every row validated by the routes' own rules; the whole file applied or none of it; one audit row for the file rather than one per row; and no install-epoch bump, because an import only inserts (§16.42, D-075).
- **Audit recording.** One row per started CSV export, written before the bytes stream, naming the caller and the filters (§16.41 rule 7, amending §16.34 rule 7). The import's row belongs to the import's decision.

Both halves now have decisions, and §16.42 states the import file's requirements in terms an organisation can hand to whoever prepares the spreadsheet.

## 16.9 Effects of archival on assignments, requests, and timers

**Confirmed decision (D-042) — 18 November 2026.**

Archiving is a dated boundary, not a deletion. The project is stamped with an archival instant, and everything in flight is judged against that instant.

| Item | On archival |
|---|---|
| Volunteer assignments | End with an effective end time equal to the archival instant, using the existing assignment-end field (§5.5). Rows are retained, never deleted |
| Coordinator assignments | Not ended. They remain the project's management relationship, which is what lets the coordinator who archived it restore it (§16.6) |
| Pending assignment requests | Cancelled with status `cancelled` and `decided_by` the archiving actor (§16.52, D-085); the requester is notified; the request record is retained |
| Pending time entries | Unchanged, and still reviewable and approvable. Archival blocks new entries, not decisions about existing ones |
| Drafts and offline queues | Accepted when the work falls before the archival instant |
| Running timers | ~~Stopped server-side at the archival instant; the elapsed time is held and offered to the volunteer's device as a pre-filled draft awaiting confirmation (§16.11, D-044)~~ Superseded — there is no server timer in the MVP (D-048, §16.15). A device-local stopwatch is the volunteer's own state, untouched by archival |
| Activities | Archiving an activity blocks entries against that activity only; volunteer assignments belong to the project and are unaffected |

**Superseded in part 22 November 2026 (D-048, §16.15):** everything here about running timers — the row above, the timer count in the confirmation, and the server-held elapsed time offered to a device — describes a server-side timer, which the MVP does not have. The effects on assignments, requests, entries, activities and eligibility are unchanged. A device-local stopwatch is not server state and archival does not touch it; the entry it would produce is refused if its work falls after the archival instant, like any other submission.

**Rules:**

- Eligibility is judged by date, not by current status. An entry whose work time falls before the archival instant remains valid however late it is submitted or synced; work in the archival instant's future is refused (D-011). **Amended 29 November 2026 (§16.51, D-084):** a duration-only entry dated the archival date is the one accepted exception — it carries no instant to compare, so the inclusive date applies — and approval is the only check on it; a timestamped entry is still refused when it ends after the instant, five minutes of clock tolerance aside.
- Archival is one transaction. A half-archived project — assignments ended, timers still running — is worse than either end state.
- The confirmation names what will happen: how many assignments end and how many pending requests will be cancelled. ~~How many running timers will be stopped~~ is dropped from the MVP's confirmation (D-048).
- ~~Stopped timers produce a pre-filled draft on the volunteer's device and a notification, never an auto-submitted entry. The server holds the stopped session's elapsed time until one of that volunteer's clients collects it, because unsubmitted drafts are not server objects (§16.11, D-044). The volunteer decides whether to keep the time.~~ Superseded (D-048, §16.15) — there is no server-held timer session to hand over.
- An entry submitted for work after the archival instant is refused as a validation failure with the submitted data preserved (D-039), not silently discarded.
- Administrators keep their organization-wide access. Archival removes assignment-based access, not administrative authority (§15.3.2).
- Archiving a project whose activities are all already archived is allowed with a warning, not blocked — the same posture as the no-coordinator warning (§15.3.1).

**Considered and rejected:**

- **Soft close** — block new assignments and entries but leave assignments active until their own end dates. Avoids a sudden change, but leaves assignments pointing at a dead project, still requires a project-status check on every entry, and pushes the cleanup onto someone who will forget it.
- **Hard close** — delete the assignments. Simple state, but destroys the eligibility record and contradicts D-011's retention of history.
- **Reject all in-flight work** — refuse pending entries and discard running timers. The cleanest boundary, and the worst outcome for trust: it destroys work volunteers actually did.
- **Auto-submit the stopped timer.** Saves the volunteer a decision, but creates an approval item they never reviewed.

**Accepted consequences:**

- Archival fans out across assignments, requests, timers, and notifications, so it must be implemented as a single transaction rather than a status write.
- Volunteers can be interrupted mid-session; the notification on their next sync is the mitigation and must name the project and the instant.
- Ended assignments stay in history, so "why did my assignment end?" has an answer tied to the audit event from §16.6.

**Open:** the volunteer's window for confirming a stopped timer, and what happens if they never answer. Notification delivery and retention remain with §15.3.8 and §15.12 item 25.

## 16.10 Restoring archived projects and activities

**Confirmed decision (D-043) — 18 November 2026.**

Archiving is reversible. Restoring reverses the project's status only; it does not reverse the passage of time, nor the access decision taken at the archival instant.

| Element | On restore |
|---|---|
| **Authority** | An assigned coordinator, or any administrator — the same rule as archival (§16.6) |
| **Project** | Returns to active; appears in pickers; accepts new entries |
| **Activities archived with the project** | Return to their previous state |
| **Activities archived separately** | Stay archived. Only activities archived as part of the project's archival follow it back |
| **Volunteer assignments** | Stay ended. Volunteers re-request, or a coordinator assigns them, under the normal approval setting (§5.3) |
| **Coordinator assignments** | Already intact, so there is nothing to restore (D-042) |
| **Requests cancelled at archival** | Stay cancelled |
| **Historical entries** | Untouched |
| **The archived interval** | Stays in the record; work dated inside it stays ineligible |

**Rules:**

- Each archive event records its cause — an activity archived by itself, or archived along with its project — because that cause decides what restore brings back. Without it, a cascade cannot be told from a deliberate individual archive.
- Eligibility stays date-based (D-042). A restored project has two active windows with an ineligible gap between them; an entry backdated into the gap is refused, not accepted — `409 DATE_NOT_ELIGIBLE` (§16.24, D-057).
- Restoring an already-active project returns the current state, matching archival's idempotency (D-042).
- Restoring an activity whose parent project is still archived returns `409 CONFLICT`. An active activity under an archived project is a state nobody can act on.
- The confirmation before restore names what returns and what does not: "The project and the activities archived with it will be active again. Volunteer assignments ended in December are not restored; volunteers will need to request access."
- Former assignees are notified once: the project is active again and they may request access.
- The restore is recorded in the audit trail with actor, timestamp, and the archived period it closed.

**Worked example:** Priya archives the Saturday Food Bank in December. The pantry restarts in March and she restores it. The project and the three activities archived with it return; Tom, whose timer was stopped at 14:20 in December, gets one notification and re-requests in a minute, because his assignment history is still visible to him and to Priya. Hours for a February shift — after the archive, before the restore — are still refused if he tries to backdate them, because the project was not running then.

**Considered and rejected:**

- **Archive as a terminal state.** Cleanest model, no restore path to guard, but a mistaken archive or a returning programme forces a duplicate project with a different ID, splitting history and every report that spans the two. Mistakes are certain.
- **Restore with assignment resurrection.** Volunteers are working again with no action, but access is silently re-granted after months, assignments can return for revoked or departed memberships, and a deliberate access decision is reversed by a status change.
- **Restore as a clone** — a new project copying the activities. Separates the two eras cleanly, but splits history across two project IDs, so "the same project" becomes two rows.
- **Restore requires an administrator.** A second pair of eyes on reopening, at the cost of contradicting D-041's same-authority rule and making a coordinator wait on someone else to undo their own mistake.

**Accepted consequences:**

- Archiving is no longer a one-way door, which is the intent: a cheap mistake to fix is a cheap decision to make, so stale projects get closed rather than left active.
- Reopening is not a time machine. The interruption, the cancelled requests and the archived gap all survive it.
- Reports must show the gap rather than presenting the two active windows as continuous. Totals by work date are unaffected, because entries carry their own dates.
- The archive event carries its cause for the lifetime of the record, which is extra state every archive path must populate.

**Deferred:** whether restore records a reason (archival's is optional); ~~how long archived projects are kept and whether anything is ever purged~~ — answered 23 November 2026 (§16.19 rule 4, D-052): never, and nothing purges them; whether a volunteer whose assignment ended by archival may re-request without approval when the organization normally requires it.

## 16.11 Submission is explicit

**Confirmed decision (D-044) — 22 November 2026.**

Finishing work does not submit it. A volunteer completes an entry and submits it; until then it is a draft. Nothing enters an approval queue on the volunteer's behalf.

**Drafts live on the device (clarified 22 November 2026).** An unsubmitted draft is not a server object. It is stored on the volunteer's device, is never transmitted, and cannot be retrieved from the server.

**Rules:**

- Stopping a timer, or saving a manual entry with all its required fields, produces a draft on that device. The entry reaches the server only when the volunteer submits it.
- The server has no draft state, no draft identifier and no draft endpoint. A time entry's first server-side existence is its submission (§15.11).
- Drafts do not travel between a volunteer's devices, and losing the device loses the drafts. This is accepted rather than worked around with server-side draft storage.
- Clients validate drafts locally, because the server cannot reject a draft it never sees. An invalid
  submission is refused as a whole with structured errors (D-039). **A refused submission stays on the
  device too (25 November 2026, §16.27, D-060):** nothing is stored for it, and the client marks it
  blocked rather than discarding it, so what the volunteer typed survives a `400`, `403`, `404` or
  `409` exactly as a draft survives an edit.
- The offline queue carries submissions only (§7.1). Drafts are not queued for transmission.
- Submission is an action taken by the entry's owner. Coordinators and administrators may approve or reject entries, but they do not submit on a volunteer's behalf — that would attest to hours the volunteer has not claimed.
- A draft is invisible to approval queues, approval counts and coordinator workloads; it does not exist at all for those purposes.
- Bulk submission is allowed as a repeated explicit act, not as a background sweep.
- ~~A timer stopped by archival is server-side session state, not a server draft: the elapsed time is held by the server and offered to the volunteer's device as a pre-filled draft on its next sync (D-042).~~ Superseded 22 November 2026 (D-048, §16.15): the MVP has no server timer, and therefore no server-side timer session.
- Submission is a state transition on the entry, not a new record; the submission instant is stored with it (§15.11).

**Considered and rejected:**

- **Automatic submission when work is saved.** Fewer taps, but every mistake becomes an approval item, the volunteer never gets to review what they are claiming, and "submitted" stops meaning anything.
- **Submission implied by the first sync.** Convenient for offline clients, but it submits work the volunteer may still be editing and makes the offline and online paths behave differently.
- **Automatic submission only where approval is not required.** Removes a step in the easy case, at the cost of two different submission rules that users must learn.
- **Server-side drafts.** Syncing drafts so they survive a lost device and appear on every device is the obvious convenience, but it makes the server host hours nobody has claimed, duplicates the lifecycle in two places, and undercuts the rule that nothing is submitted on the volunteer's behalf.

**Accepted consequences:**

- Approval queues contain only entries someone deliberately sent, so a rejection is always a response to a claim.
- Work can sit unsubmitted indefinitely; the mitigation is visibility (device-side draft indicators and ageing), not auto-submission.
- Clients must distinguish "finished" from "submitted" in their UI, including offline, and only the submitted form is ever sent.
- The server never sees a draft, so it cannot support draft recovery, draft analytics, or a coordinator asking about an unsubmitted entry — by design. Device loss, reinstall and device switching all lose drafts.
- Every submitted entry arrives complete enough to validate in one request, because there is no earlier server-side copy to amend.

**Deferred:** how long a device keeps an unsubmitted draft and whether a device-side reminder is shown. Both are client policy; the server has no view of either.

## 16.12 Approval policy applies at submission

**Confirmed decision (D-045) — 22 November 2026.**

An approval-setting change governs submissions received after it takes effect. Anything already submitted keeps the handling it entered, and nothing already decided is reopened.

**Rules:**

- The policy in force when a submission is received decides whether that entry needs approval.
- A pending entry is not auto-approved or auto-rejected when the organization switches approval off or on. It continues under the rules it entered. A rejected entry that is
corrected and resubmitted is that same entry continuing under those
rules, so it returns to `pending` even if approval has since been switched
off (§16.25, D-058).
- An approved entry is not un-approved by a later change.
- A change effective at time T splits the queue by submission instant — not by work date, not by when the volunteer opened the app.
- The instant is when the server accepts the submission. A client that submitted while offline before the change but syncs afterwards is judged by the policy at sync — the server checks current policy on receipt (§8.2).
- This rule covers time entries only. Pending assignment requests and other pending operations still need their own per-policy answer (§15.12 item 24). **Amended 29 November 2026 (§16.55, D-088):** the rule is the general one for every submission policy, not only for entries; the two kinds of setting and what a change does to work already in flight are §16.55's.

**Worked example:** approval is switched off on 1 March. An entry submitted 28 February stays in the approval queue and is decided by a coordinator; entries submitted 2 March are accepted directly. A volunteer who wrote their entry on 27 February but synced on 3 March is judged by the March policy, because that is when the submission arrived.

**Considered and rejected:**

- **Apply changes retroactively to everything pending.** Consistent with "the current policy" read literally, but it empties or floods a queue without anyone acting, and reverses decisions people already made.
- **Freeze the policy at draft creation.** Protects a volunteer's expectation, but lets a draft saved months ago bypass a restriction introduced since — a cached permission doing exactly what §8.2 forbids.
- **Grandfather approvals permanently.** Avoids surprises, but makes the policy history, rather than the current rule, determine today's behaviour.

**Accepted consequences:**

- Each entry stores the policy applied at its submission, so "why was this accepted without review?" is answerable later.
- Two entries with identical work dates can be handled differently; the submission instant, not the work date, is the explanation, and the API should expose it.
- Retiring an approval policy never strands existing items, because their handling is already fixed.

**Deferred:** what happens to a pending entry when the last available approver loses their role. ~~The per-policy answer for assignment requests and other pending operations (§15.12 item 24)~~ — **settled 29 November 2026 (§16.55, D-088).**

## 16.13 Time and duration model

**Confirmed decision (D-046) — 22 November 2026.**

An entry's length is stored as a **whole number of seconds**. A timestamp entry stores two absolute instants and the server derives the duration from them; a duration-only entry stores a work date and a duration, and has no instants at all. Nothing is stored in minutes, and no length is measured in local wall-clock time. **Amended 27 November 2026 (D-069, §16.36):** every entry also carries a local anchor — the work's local date and time — for ordering, filtering and display only. It is never a basis for duration, which stays a function of the instants, or of the stored duration for a duration-only entry.

**Rules:**

- **Instants.** `startedAt` and `endedAt` are absolute instants in UTC at second precision, with no fractional seconds. They are stored as given, never shifted into a zone.
- **Canonical duration.** `durationSeconds`, a positive integer, is the length of every entry. Totals, date filters, overlap checks and any export all measure in it.
- **Derived, not supplied.** A timestamp entry's client sends the two instants only. The server computes `durationSeconds = endedAt − startedAt` in the API business layer, at creation and again whenever either instant changes. The result is persisted, not recomputed on read.
- **Duration-only entries.** The client sends a work date and `durationMinutes`; the server stores the anchor (that date at `00:00:00`, §16.36) and `durationMinutes × 60`. There are no instants to subtract, which is precisely why duration is a stored field rather than a computed one.
- **Consistency invariant.** Where both instants exist, `durationSeconds` must equal their difference. A check flags any row where the two diverge; divergence is a defect, not an accepted state.
- **Limits.** An entry must be at least 60 seconds and at most 86,400 seconds (24 hours). Below the minimum it is not work worth recording; above it, it is a timer left running. Out-of-range entries are rejected at validation, never truncated to fit.
- **Midnight.** An entry may cross midnight. It remains one entry and is attributed in full to the date of its start; it is never split into two.
- **Time zone.** One organisation time zone interprets local times — for work dates, display, the `local_anchor` ordering in D-038, and the date filters in §15.8. Elapsed time never depends on it.
- **Daylight saving.** Because length comes from the instants, a shift across a change is measured correctly. A local time that is ambiguous or does not exist is displayed as such and is not blocked.
- **Validation, not policy.** These are field-level rules. Whether a backdated entry is allowed, whether an edit needs reapproval (§13 item 2), and any daily cap are decided elsewhere.

**Worked examples:**

| Case | Client sends | Stored | Reported |
|---|---|---|---|
| Ordinary shift | `09:00:00`–`13:15:00`, same day | 15,300 s | 4 h 15 m |
| Overnight shift | `22:30`–`01:30`, ending the next morning | 10,800 s; work date is the first day | 3 h |
| Duration-only | work date plus `durationMinutes: 90` | 5,400 s | 1 h 30 m |
| Clock change | `22:00`–`06:00` across a spring-forward night | 25,200 s | 7 h, though the clock advanced 8 h |

**Considered and rejected:**

- **Store local wall-clock times.** Matches how a volunteer describes their day, but makes every duration depend on a zone and a daylight-saving lookup, and leaves ambiguity twice a year that no schema can resolve. (The anchor in §16.36 is the opposite arrangement, not this one: the instants remain the source and the local reading is written from them.)
- **Minutes as the canonical unit.** Rounds on every entry, and rounding each entry before summing is not the same as summing first: small losses accumulate into totals nobody can account for.
- **Accept a client-supplied duration for timestamp entries.** Convenient, but it lets a client claim hours its own instants contradict, and an offline client may compute against a stale clock.
- **A per-project or per-volunteer time zone.** Allows distributed teams, but makes "the hours for this date" depend on which project the time is attributed to, and multiplies the daylight-saving edge cases.
- **Split every entry at midnight.** Simplifies daily totals, but doubles the records, breaks the entry as an object the volunteer recognises, and creates two rows that must stay in step through every edit.
- **A break field in the MVP.** A derived quantity that can disagree with the instants; a volunteer who takes a break records two entries instead.
- **Reject ambiguous or non-existent local times.** Enforces correctness at the cost of refusing an entry that happened. The instants are unambiguous even when the local label is not.

**Accepted consequences:**

- Clients format seconds for display, and any decimal-hour export rounds once, at the boundary (B19, settled by §16.41, D-074: two decimals, half-up).
- A two-hour overnight entry is one row with one work date, so a per-day total is "hours attributed to that date", not "hours worked inside that calendar day".
- Duration is available to every read path without arithmetic, so totals over a range do not recompute subtraction per row.
- The stored duration is what was claimed at submission, so an approval, an audit entry and a dispute all refer to the same number.

**Deferred:** any daily or weekly maximum (B17) and whether a break field is ever added (B18). ~~How exported hours are rounded (B19)~~ was deferred with them and is settled: two decimals, half-up, applied once at the export boundary (§16.41, D-074). **Answered 24 November 2026 (D-057, §16.24):** how far back an entry may be dated or submitted — there is no maximum age; eligibility bounds the past, and the future is bounded at five minutes of clock tolerance.

## 16.14 Definition of an overlap

**Confirmed decision (D-047) — 22 November 2026.**

A conflict is any **positive overlap in absolute time** between two **submitted timestamp entries belonging to the same volunteer**, regardless of project or activity. Touching endpoints do not overlap. A conflict is **advisory**: the entry is accepted, stored and flagged, never rejected.

**Rules:**

- **Scope.** One volunteer, across every project and activity. Time is one person's resource; dividing it between two projects does not create a second hour.
- **Membership.** Only submitted entries participate. Device-local drafts never reach the server (D-044), and rejected entries are out.
- **Definition.** Intervals are half-open: an overlap exists when `a.startedAt < b.endedAt` and `b.startedAt < a.endedAt`. Equality at either end is not an overlap.
- **Tolerance.** None. Any shared instant of one second or more is a conflict.
- **Duration-only entries.** Excluded. They carry a date and a length but no position within the day, so there is nothing to compare.
- **Timing of the check.** At submission, against the entries that exist at that moment (D-045's boundary). An edit that changes either instant re-runs it. The earlier entry is never retroactively re-judged.
- **Across volunteers.** Never.
- **Response.** A conflict is not an error. The submission succeeds with its normal status and carries `conflicts: [{ entryId, startedAt, endedAt }]`, naming the other entry so both can be shown. Duration is not adjusted.
- **Resolution.** A volunteer or coordinator resolves it by editing or discarding one of the two entries. Conflict status stays separate from approval status: resolving a conflict does not approve hours (§15.5.4).

**Amended 25 November 2026 (§16.29, D-062):** the flag and the pair list
are computed on every read from the entries that exist at that moment, not
stored on either entry. An entry carries `hasConflict` and `conflicts` in its
read shape, `version` does not change when a conflict appears or disappears,
and §15.8.6's third filter is that boolean. The definition, membership and
advisory rule above are unchanged.

**Why advisory rather than blocking.** The cases that produce overlaps are the cases where blocking does damage: two devices capture the same shift offline and sync without seeing each other; a timer is left running and the shift is logged again; a shared device is left signed in. A rejection in an offline queue is a dead end — the client cannot resolve it without the volunteer, who may not return — so the entry is lost rather than corrected. Accepting with a flag keeps the record and puts the question where a human already is: D-045's review queue. The decision becomes "which of these two is wrong" instead of "nothing was recorded".

**Worked examples:**

| Case | Result |
|---|---|
| 09:00–12:00 and 10:00–14:00, same project | Conflict |
| 09:00–12:00 community and 10:00–14:00 admin | Conflict — different projects, same person |
| 09:00–12:00 then 12:00–14:00 | No conflict |
| 09:00–12:00 then 12:00:01–14:00 | No conflict |
| Volunteer A 09:00–12:00, volunteer B 09:00–12:00 | No conflict |
| "90 minutes on 25 October" against a 09:00–12:00 shift that day | No conflict detectable — the duration-only entry has no position |

**Considered and rejected:**

- **Per-project scope.** Would allow a volunteer to be in two places at once whenever the projects differ, which is the commonest way hours are double-counted.
- **Blocking rejection (409).** Keeps contradictory time out of the record but strands offline submissions and treats a stuck-timer duplicate as the volunteer's fault to fix.
- **A tolerance window.** Hides genuine short overlaps behind a constant that must be justified; exact comparison is free at second precision. If clock skew ever produces phantom conflicts, B3 settles it there, not silently here.
- **Treating touching endpoints as an overlap.** Flags the ordinary stop-then-start pattern of a timer and teaches reviewers to ignore the flag.
- **Cross-volunteer or team-wide detection.** Constant, meaningless flags; several volunteers legitimately work the same hours.
- **Detecting overlaps from the work date and a total.** Wrong in both directions: two entries on one date with no shared instant are not a conflict, and a shared instant cannot fall on two dates.

**Accepted consequences:**

- Duration-only entries are invisible to detection, so a volunteer who records only totals can never be flagged. The aggregate case belongs to a daily maximum (B17), which does not pretend to know clock times.
- A conflict is a **pair**, so the API must answer "what does this entry conflict with", not merely "is this entry conflicted"; a bare flag cannot be resolved.
- Because the earlier entry is not re-judged, the two sides of a conflict can reach different approval outcomes, each correct on the evidence at its own arrival.
- Conflicts are information, not a gate; nothing waits on resolution unless a later decision makes approval depend on it.

**Deferred:** ~~whether an unresolved conflict should block final approval~~ (answered 25 November 2026, §16.29, D-062: it does not — approval warns and proceeds), whether a resubmission shortly after a timer stop is merged instead of flagged — the duplicate itself no longer needs an answer, since a repeat of one draft replays into one entry (§16.16, D-049) — and whether clock skew needs a grace window (B3).

## 16.15 Stopwatch instead of a server timer

**Confirmed decision (D-048) — 22 November 2026.**

The MVP has **no server-side timer**. Timing happens on the volunteer's
device in a stopwatch, and the stopwatch's only output is a pre-filled
manual timestamp entry. There is no timer resource, no timer state on the
server, and no timer route.

**Rules:**

- **Manual only.** Every entry the server holds is a manual submission:
exact start and end instants, or a work date plus a duration (D-046).
- **The stopwatch is client state.** Starting, running and stopping happen
entirely on the device. Elapsed time is measured against the device's own
clock, and nothing about it is transmitted while it runs.
- **Output is a draft.** Stopping the stopwatch opens the manual timestamp
form with `startedAt`, `endedAt` and the duration pre-filled: `endedAt` is
the instant the volunteer stopped it, and `startedAt` is that instant minus
the elapsed time. The result is a draft on that device (D-044), not a
submission.
- **Submission is unchanged.** The volunteer edits if needed, then chooses
Log time or Save as draft exactly as for a hand-typed entry (§15.4.2).
Nothing is submitted on their behalf.
- **No server surface.** No timer row, no running-timer flag, no start,
stop or current-timer endpoint, no idle timeout, no server-authoritative
start. A client that has never used a stopwatch calls exactly the same API
as one that only types entries.
- **Clock skew is an ordinary entry problem.** The instants are the
device's claim, like any typed range, and are validated as one. A wrong
device clock produces a wrong entry the volunteer can correct; it is not a
timer-specific risk.
- **Long-running stopwatch.** A stopwatch left running past 24 hours
produces a range above the per-entry maximum (D-046). The client warns and
caps the form; the server refuses an over-length submission with the data
preserved, like any other validation failure.
- **Two devices.** Two stopwatches may run for the same volunteer at once.
Nothing detects it, because there is nothing to detect it against; if both
are submitted, they overlap and D-047 flags the pair as advisory. No merge
or deduplication is attempted.
- **Archival does not reach it.** Archival has no timer to stop (§16.9, as
amended). The entry the stopwatch produces is refused if its work falls
after the archival instant, exactly like any other entry about archived
work.

**Why a stopwatch and not simply dropping the timer.** A volunteer who
wants to time work needs a start button; without one they use a phone
stopwatch and type the range from memory. Keeping that convenience inside
the app costs the contract nothing: no new resource, no second entry
lifecycle, no concurrency, no server state to reconcile, and no trust in
a clock beyond what manual entries already concede. The whole feature is
client work against the manual entry the API already has, which is why it
fits a tight MVP deadline.

**Considered and rejected:**

- **Duration-only MVP** (a date and a number of minutes, no instants).
Smallest possible server surface, but it forfeits the overlap model
(D-047), the `local_anchor` ordering (D-038), and any ability to
reconstruct what was recorded when hours are disputed — and instants that
were never captured cannot be recovered later, so the loss is permanent
rather than deferred.
- **A timer resource with start and stop routes.** The design already
written in §§6.3, 7.4 and 15.4.1, at the cost of a second entry lifecycle,
server-held running state, a uniqueness constraint with concurrency
handling, a clock-skew policy, and a stopped-timer handover that only
archival ever uses.
- **A stopwatch that submits on stop.** Removes the confirmation step, and
with it the volunteer's chance to cut off a forgotten stopwatch before it
becomes a claim (D-044).
- **Reusing a manual entry as the running-timer record.** Saves a table,
but writes a server row for work nobody has claimed, which is the
server-side draft D-044 rejects.

**Accepted consequences:**

- Elapsed time is only as good as the device clock, and the server cannot
distinguish a corrected entry from an invented one. Manual entries already
conceded this.
- An unsubmitted stopwatch result lives and dies with the device; it does
not follow the volunteer to another phone.
- No coordinator can see who is working right now. That view was never in
the MVP scope, and it is the first thing a server timer would restore.
- §§6.3, 7.4 and 15.4.1 remain in the record as written, marked deferred:
they are the starting point if the timer returns, not contradictions of
this decision.

**Supersedes:** D-012 (§6.1) in part — entry creation is manual only;
D-014 (§6.3) entirely — no server timer exists to constrain; the
running-timer branch of D-042 (§16.9) and the matching bullet in D-044
(§16.11); §7.4 and §15.4.1, deferred rather than decided. §2.1's MVP scope
is amended.

**Deferred:** B3 is deferred with the feature rather than decided; each
sub-question it lists — one running timer or several, a timer spanning
midnight, server-authoritative start, clock skew, idle timeout, start and
stop payloads — re-opens only if a server timer returns. Whether a
submission shortly after a stopwatch stop is merged rather than flagged
remains open, but only as a merge-UI question: a repeat of the same draft
cannot duplicate anything (§16.16, D-049).

## 16.16 Mutation identity and concurrency

**Confirmed decision (D-049) — 23 November 2026.**

A client-created record is born with an **id the client chooses**, before
its first request, and every time entry carries an **integer `version`**
the server increments. The id prevents a repeated request from creating a
second record; the version prevents a stale request from overwriting a
newer one. There is no `Idempotency-Key` in the MVP.

Two failures are being separated. A request can commit and still fail to
reach the client, so the client retries work the server has already done —
that is **repetition**. A client can hold a copy that another person has
since changed and write over it — that is a **lost update**. One mechanism
cannot answer both, which is why this decision has two parts and no third.

**Identity.**

- **Minted offline, once.** The client generates the `id` when the draft is
  created, persists it with the draft, and reuses it for every attempt,
  including a retry after a restart. An id generated at send time is a new
  id on every attempt and defeats the mechanism completely.
- **Format.** A canonical lowercase hyphenated UUID (RFC 9562), 36
  characters. UUIDv4 is accepted; UUIDv7 is preferred because a
  time-ordered key indexes better. The server validates the shape and
  rejects anything else as `400 VALIDATION_FAILED` with
  `{ "path": "id", "code": "INVALID_ID" }`.
- **Placement.** A top-level `id` in the create body, not in the path.
  Creation is a collection action, and the id is the client's claim about
  the record it is creating, not an address the server resolved.
- **Scope.** Globally unique, client-owned, never sequential and never
  scoped to an organisation. The server does not assign ids to time
  entries at all.
- **The row is the deduplication record.** Creation is
  `INSERT … ON CONFLICT (id) DO NOTHING RETURNING *`. Zero rows returned
  means the id already exists and the request is a replay. There is no key
  table, no request fingerprint, no cleanup job and **no expiry window** —
  the interval in which a late retry could duplicate does not exist, which
  is the property a time-limited key cannot offer.
- **Replay is decided by id alone.** The server never compares bodies to
  decide whether a request is a repeat. Identity is the fact; comparing
  payloads would need a canonical hash and normalisation rules to answer a
  question the primary key already answers.
- **Replay response.**   `201 Created` with `Location: /v1/time-entries/{id}` on
  first application; `200 OK` with `Idempotency-Replay: true` and the
  identical body shape on every later attempt. The status distinguishes
  them in a log without a header; the header names it for clients and
  tests. Either response may be adopted as truth, including its `version`.
- **Ids are never regenerated.** Not on edit, not on resubmission after
  rejection (D-024), not on a new device taken over from a sync. A
  corrected entry is the same entry under optimistic concurrency, so the
  id is what carries its history.

**Create request and first response.**

```http
POST /v1/time-entries
Content-Type: application/json
```

```json
{
  "id": "6f1c9a3e-1b77-4b0e-9a2c-5d0f6c1e8b41",
  "activityId": "…",
  "startedAt": "2026-11-21T14:00:00Z",
  "endedAt": "2026-11-21T17:00:00Z",
  "notes": "Sorting donations"
}
```

```http
HTTP/1.1 201 Created
Location: /v1/time-entries/6f1c9a3e-1b77-4b0e-9a2c-5d0f6c1e8b41
```

```json
{
  "id": "6f1c9a3e-1b77-4b0e-9a2c-5d0f6c1e8b41",
  "version": 1,
  "volunteerId": "…",
  "projectId": "…",
  "activityId": "…",
  "startedAt": "2026-11-21T14:00:00Z",
  "endedAt": "2026-11-21T17:00:00Z",
  "durationSeconds": 10800,
  "approvalStatus": "pending",
  "submittedAt": "2026-11-21T12:00:08Z",
  "conflicts": []
}
```

A repeat of that request answers `200 OK`, `Idempotency-Replay: true`, and
the same body — with `version` at whatever it is now, not necessarily `1`.

**Id reuse.** Two cases, deliberately different:

- **The id exists but the caller cannot see it** returns `404 NOT_FOUND`,
  byte-identical to an entry that does not exist, so a reused or colliding
  id cannot be used to probe for another volunteer's records (§16.4,
  §15.8.9).
- **The id exists and the caller owns it** is a replay by definition,
  whatever the body says: the stored entry is returned and the incoming
  values are not applied. If a client has genuinely reused an id for a
  different draft, the second draft's values are silently dropped.

The second case is accepted rather than detected. Detecting it requires a
stored payload hash and a definition of "the same request" that survives
normalisation, and it protects against none of the failures this decision
exists for — a real repeat sends the same bytes. Clients must treat the id
as an identity, not a request label.

**Version.**

- `version` is a positive integer, `1` at creation, incremented by the
  server on every accepted mutation of the entry: an edit, approval,
  rejection, return, conflict resolution. It is never supplied by the
  client on create.
- Every request that mutates an existing entry sends the `version` it
  read, as a body field beside the changed fields. A header (`If-Match` /
  `ETag`) was considered and rejected below.
- The comparison is inside the write —
  `UPDATE … WHERE id = $1 AND version = $2 RETURNING *` — so there is no
  read-then-write window and no transaction held across requests.
- Zero rows updated sends the server back to the row to distinguish
  `404 NOT_FOUND` (absent, or outside the caller's scope) from
  `409 VERSION_MISMATCH`.
- A `409 VERSION_MISMATCH` carries a fixed `details` object for that code:
  `{ "currentVersion": 2, "updatedAt": "…", "current": { …entry… } }`.
  `details` varies by code, not by endpoint (§16.4), and `current` saves a
  second round trip for a device that has been offline for hours. D-061 adds
  `changedFields` beside these three (§16.28).
- A client must not retry a `409` unchanged. It reapplies the change to
  `currentVersion`, or shows the conflict to the person who is editing.
- The version is entry-wide, not per field. Per-field merging is a
  reconciliation feature; detecting that two writers diverged is the
  contract's job, and this is it.

**State-setting operations are idempotent by outcome.** `approve`,
`reject`, `return`, `archive` and `restore` are idempotent by outcome
rather than by key: if the target state already holds, the call returns
`200` with the current representation, the `version` unchanged, no error
and no second audit event. This is the rule D-042 and D-043 already apply
to archival and restore, extended to the rest of the write surface.
Server-created resources — notifications, audit events — have no
client-chosen id and therefore no replay problem of their own; they rely on
this rule and on never being created implicitly by a retried request.

**Retry classification.**

| Outcome | Client action |
|---|---|
| Network error, timeout, `500`, `503` | Retry with the **same** id and version. A create replays; a repeated transition is a no-op |
| `201`, `200` | Commit locally and adopt the returned `version` |
| `409 VERSION_MISMATCH` | Do not retry. Reapply against `currentVersion`, or surface `details.current` |
| `409 CONFLICT` | Resolve the named state conflict; the same request fails again |
| `400`, `403`, `404` | Do not retry. The queued item is invalid, out of scope, or already invisible |

**Worked example.** Marisol records a food-bank shift with no signal in
the basement, and every attempt to record that one shift follows.

| Event | Server |
|---|---|
| Draft created offline; `id` minted and stored with it | — |
| First submit at 12:00:08 reaches the server and commits as `version: 1`; the response is lost when the connection resets | Row exists; the client believes nothing happened |
| Retry at 12:00:38, same body, same id | `200`, `Idempotency-Replay: true`; nothing new written |
| The app is killed before its "job done" marker is flushed; on relaunch the outbox re-enqueues the draft at 14:02 | `200` replay again; still one row |
| She fixes the note: `PATCH` with `version: 1` | `200`, `version: 2` |
| The pre-restart edit flushes at 18:10 with `version: 1` | `409 VERSION_MISMATCH` carrying `current`; the typo fix is not reverted |

Five requests, one row, no lost correction. Nothing downstream catches
this instead: an overlap is advisory (D-047), so a duplicate submission
does not fail — it lands in the approval queue as two pending entries that
conflict with each other, and if both are approved the hours are counted
twice. D-047 explains a duplicate after the fact; the id is what stops it
from existing.

**Why not `Idempotency-Key`.**

- **It duplicates a durable record the client already keeps.** The key has
  to be minted at enqueue time and persisted with the draft, because a key
  generated at send time differs on every retry. The entry id has that
  requirement anyway.
- **It needs an expiry, and expiry is where it fails.** The retention
  window must outlive the longest offline queue — a phone in a drawer for a
  week — or duplicates return exactly when the queue is oldest. Row
  identity has no window.
- **It cannot answer the second failure.** A key stops a repeated create
  and does nothing about an edit derived from a stale copy. `version` is
  not an optional companion to a key; it answers a different question.
- **Two queued jobs for one draft produce two requests.** With a shared
  stored key they collapse, but the key store is a second durable record
  that can desync from the outbox in the same way the job marker did. The
  id cannot desync, because the row itself is the record.

**Considered and rejected.**

- **`Idempotency-Key` plus `updatedAt` concurrency.** Conventional and
  well understood, but the key needs a table, a retention decision, a
  cleanup job and a documented duplicate window, and a timestamp
  comparison treats two writes in the same second as concurrent when they
  are merely close.
- **Both an id and an idempotency key.** Belt and braces: two mechanisms
  to implement and two to explain, where the id alone covers create, and
  covers it without expiry.
- **Last-write-wins.** Smallest surface, but silently discards a
  coordinator's correction when a volunteer's stale device syncs, and
  nobody ever learns it happened.
- **`PUT /v1/time-entries/{id}` for creation.** Naturally idempotent and
  arguably more honest about the client-chosen identity, but `PUT` implies
  a full replacement of an existing resource, which is not what submission
  is, and it would make partial edits a second verb and a second set of
  rules.
- **`If-Match` / `ETag` instead of a body field.** Splits the contract
  across transport and body, needs strong-versus-weak comparison semantics,
  and reports worse field-level errors than `details` already does. The
  version is in every representation, so an `ETag` mapping is additive
  later.
- **Comparing request bodies to detect a repeated create.** Needs a
  canonical hash, a normalisation rule and a column, and it makes a
  legitimate retry of the same draft with a corrected typo look like a
  different request — which is exactly the case the id handles by returning
  the stored row and letting the client `PATCH`.

**Accepted consequences.**

- Client ids appear in URLs and audit records and are chosen by a client.
  They carry no meaning and grant nothing: authorization is re-evaluated
  per request (§4.5).
- The server never assigns a time-entry id, so it cannot mint entries for a
  volunteer — consistent with D-044, where the server holds no draft.
- An accidental id reuse is silent. The rule that prevents it is a client
  obligation, stated here because the server deliberately does not check.
- Every mutating request carries a version, so a client that has not read
  the entry cannot write to it. That is the intent, and it makes "read,
  then write" the only path — which offline clients already follow.
- A genuine conflict costs one extra response body (`details.current`) in
  exchange for avoiding a second round trip on a bad connection.
- Recording the same work twice on purpose, for two activities, requires
  two ids. The id distinguishes them; no field of the payload does.

**Resolves:** §7.2 and the D-027 register row, which were established
direction and this fixes into a mechanism. §15.12 item 6's detection half
and item 30's retry/idempotency half. Backlog item B4 (§17). It also
constrains B12: a create returns the created representation.

**Deferred, and partly settled since:** ~~the reconciliation interface for a
detected concurrent edit (item 6's other half)~~ — settled 25 November 2026 in
§16.28 (D-061); and whether a submission shortly after a stopwatch
stop is merged rather than flagged — a repeated submission of one draft can
no longer duplicate anything, so that is now a merge-UI question alone.
Also deferred: whether `version` is exposed as `If-Match`, and idempotent
creation for resources whose ids the server assigns.

## 16.17 Identity is scoped to the organisation's own instance

**Confirmed decision (D-050) — 23 November 2026.**

Each organisation runs its own instance of Hourly, on its own server with
its own database (§2.2). Identity is scoped to that instance: Ann's account
*is* her account at the food bank, and it exists nowhere else.

**Onboarding.**

- The app ships with no server address and no directory of servers.
- A new installation asks for two things: the person's email address, and
  the web address of the organisation's Hourly instance.
- **Amended 28 November 2026 (D-078, §16.45):** the address may arrive inside
  the enrollment QR rather than being typed, and it is still shown back to the
  person before anything is sent. The email address is an identifier the
  organisation records; it is never a delivery channel.
- The app contacts that address to establish the connection, and stores the
  address with the account. The address is how the connection is
  established and maintained, for the life of the account.
- Everything afterwards is addressed to that instance: every request, every
  token, every notification. There is no fallback address, no discovery by
  email domain, and no central service in the path.

**Siloing.**

- Instances share no data, no configuration and no trust. One instance
  cannot see, address, or be made to answer for another's records.
- A token minted by one instance is meaningless to another; sessions never
  cross instances.
- The same person at two organisations holds two accounts, two sets of
  credentials and two histories, with no link between them (§2.3).
- Because identity is tied to the instance, no organisation identifier
  appears anywhere in the API. No route, body field or query parameter
  names an organisation: the instance is the organisation, and the caller's
  token already says which one.
- There is consequently no tenancy predicate to forget. One organisation
  row per instance, no `organisation_id` columns on scoped tables, and no
  cross-instance authorization check anywhere.

**What follows for the contract.**

- B5's first question is answered in its strongest form: not "single tenant
  by default" but "the deployment is the tenant".
- The organisation row holds the settings that D-046 and D-045 already
  require — the time zone and the submission approval policy — and nothing
  else needs to carry an organisation reference.
- Errors cannot disclose across instances, because there is no second
  instance to disclose.
- This also settles the "what attaches to the organisation" half of B5: the
  one row carries the settings already decided, plus the display name and
  the membership-approval setting.

**Consequences for the client.**

- The address is a trust anchor, not a preference. The app must show the
  host it is about to contact before any credentials are sent, use HTTPS
  only (with an explicit `http://localhost` exception for development),
  refuse to follow a redirect to a different host on authenticated
  requests, and keep the address in the same protected store as the token.
  Without that, an instance can be swapped underneath a stored session and
  the token goes to a host the person never typed.
- An address that does not answer, or answers but is not Hourly, is an
  onboarding failure, not an authentication failure. "We could not reach
  that address" and "that code cannot be used" are different facts and must
  not be conflated, in the interface or in logs.
- More than one account on a device is possible in principle, and accounts
  must be keyed by address rather than by person. Their offline queues are
  separate (D-049): signing in to a second instance must never strand,
  merge, or discard the first instance's queued submissions.
- The person cannot discover the address from inside the app. The
  organisation communicates it out of band — its website, an invitation, a
  QR code — which makes the address a piece of onboarding copy the
  organisation owns.

**Consequences for the instance.**

- Each instance has its own first administrator, created by its own
  installation step — one command at the instance's shell, decided as §16.44
  (D-077). The bootstrap issue in §3.2 and §15.12 item 27 is a per-instance
  problem, not a single global one.
- Each instance upgrades on its own schedule, while the app updates through
  an app store on another. **Version skew between client and instance is
  therefore normal**, not exceptional: the app must fail cleanly against an
  instance whose API it does not speak, and say so plainly rather than
  surfacing a parse error.
- Backups, monitoring and recovery are per instance (§2.2). An instance's
  disappearance is that organisation's data loss, not a platform incident.

**Considered and rejected.**

- **One hosted, multi-tenant service with the organisation chosen inside
  the app.** The usual way to run software for many organisations from one
  deployment, and it would remove the address field entirely, but it pools
  every organisation's hours in one operator's database and puts the
  tenancy predicate back on every query.
- **Discovery from the email domain** (`ann@foodbank.org` →
  `hourly.foodbank.org`). Saves a field where the domain happens to match,
  and fails for every organisation using a shared mailbox domain, a
  different subdomain, or a hosted address. The address stays explicit.
- **A central directory of instances.** Turns a self-hosted product into a
  federated one, with a registry to operate, a privacy question about who
  is listed, and an availability dependency inside the sign-in path.
- **An organisation picker in an app pointed at one shared server.** Only
  coherent if the servers are not the organisations' own, which is the
  thing being rejected.

**Accepted consequences.**

- Nobody can use Hourly without knowing their organisation's address.
  Losing it means asking the organisation, not resetting an account.
- A person who moves between organisations starts again on the new
  instance: new account, new membership approval, no history carried over.
- There is no cross-instance reporting, no pooled volunteer list, and no
  way for one organisation to learn that a volunteer also records hours
  somewhere else.
- The app carries a first-run flow that the API contract does not
  participate in beyond the address it is handed.
- No part of the API may assume a stable hostname. Every instance is a
  different origin, so any absolute URL the server emits must be built from
  its own configuration, never from a constant.

**Open, to be taken next — not decided here.**

- **The handshake.** Whether the app confirms an address before asking for
  credentials, and what an unauthenticated request to that address returns
  — organisation name, API version, minimum client version — so that a
  typo and an incompatible instance are distinguishable before a code is
  spent.
- **Version negotiation.** What the app does with an instance older or
  newer than it understands, and what an instance does with a client too
  old to serve.
- **Address changes.** How an account follows its instance to a new host
  without losing its queued submissions.
- **Registration scope — resolved 28 November 2026 (D-078, §16.45).** An
  address at that instance may not register itself: the account is created by
  an administrator and reached through an enrollment grant. §3.2's
  self-registration is superseded, so this question has no remaining form.

**Resolves:** backlog item B5 (§17) — single versus multi-tenant, whether
one volunteer belongs to several organisations, and what organisation-level
settings attach to. It confirms §2.2 from the client's side, clarifies
§2.3, and narrows §15.12 items 26, 27 and 31 without closing them; item 27
has since closed (§16.44, D-077), which answers this section's bootstrap half
in place without settling the handshake or the credential.

## 16.18 Roles are membership-level; coordination is a project grant

**Confirmed decision (D-051) — 23 November 2026.**

A membership holds exactly one role: `volunteer` or `administrator`.
Coordination is not a role. It is a grant on a project, held as a row in
`project_coordinators`, and it confers authority over that project and
nothing else. Roles are fixed in code and are not configurable; the only
organisation-wide authority setting remains the one §15.3.3 already defines.

This replaces the shape proposed for B6 — coordinator as a third role with
assignment-scoped powers. That proposal was never recorded, so no
supersession note is needed; the §17 row records the change of shape.

**Roles.**

- `volunteer` — the role of an approved membership by default. Records and
  submits own time; reads own entries, assignments and notifications.
- `administrator` — organisation-wide authority within the instance (§4.4).
  An administrator does not acquire coordinator grants by virtue of the
  role, and does not appear in a project's coordinator list because of it
  (§15.3.2).
- Promotion and demotion are administrator operations. A role change takes
  effect on the next request and never revisits a decision already taken
  under the previous role.
- No role is inferred from work. Coordinating a project is not a promotion,
  and losing a grant is not a demotion.
- The last administrator cannot be demoted or removed by another
  administrator. Without that guard an instance can be left with no one able
  to administer it. **Amended 29 November 2026 (§16.53, D-086):** the guard is the count, not the actor — any act that would leave no active administrator is refused with `409 LAST_ADMINISTRATOR`, including one an administrator performs on themselves.

**Grants.**

```
project_coordinators
  id          uuid        primary key
  project_id  uuid        not null → projects(id)
  user_id     uuid        not null → users(id)
  granted_by  uuid        not null → users(id)
  granted_at  timestamptz not null
  ended_at    timestamptz null      -- null means active
  ended_by    uuid        null
unique (project_id, user_id) where ended_at is null
```

- A grant requires an active membership when it is made, and §15.3.3 still
  forbids a coordinator adding themselves to a project that already exists.
- Ending a grant sets `ended_at` and `ended_by`; the row is never deleted
  (§15.3.6). Re-granting inserts a new row, which the partial unique index
  permits because the old row is no longer active.
- A grant ends at once when the membership itself ends. Reinstatement
  requires a new grant; nothing is restored implicitly.
- `granted_by` is the authenticated caller, never a field the client sends.
- Removing the last active grant from an active project is refused: the
  server counts the project's other active grants and answers
  `409 LAST_COORDINATOR` when there are none (§15.3.1, §16.59, D-092). A
  project may still end up with no coordinator, because an administrator's own
  creation carries no grant (§16.57) and a membership ending ends its grants
  (§16.53).
- A project may hold any number of active grants, and the record requires no
  lead or primary coordinator (§15.3.1).

**Effective permission.**

    capabilities(member, project) = role(member) ∪ active grant on that project

Every project-scoped check uses one predicate, and no endpoint reads a
coordinator field from `projects`:

```sql
SELECT 1 FROM project_coordinators
WHERE project_id = $1 AND user_id = $2 AND ended_at IS NULL
```

The supporting index is `(project_id, user_id) WHERE ended_at IS NULL`.

**Amended 26 November 2026 (§16.32, D-065):** for the acts of editing or
deleting *another member's* entry the formula gains the organisation's setting —

    mayChangeEntry(member, entry) = author(entry)
                                 ∨ administrator
                                 ∨ (active grant on entry.projectId
                                    ∧ coordinatorsMayEditOrDeleteEntries)

Every other act keeps the grant alone: reading, approving, rejecting,
deleting and managing the project do not consult the setting.

**Permission matrix.** "Coordinator" means an active grant on the project in
question, not a status the person holds generally.

| Capability | Volunteer | Coordinator | Administrator |
|---|---|---|---|
| Create, edit and submit own entries | yes | yes | yes |
| Read own entries, assignments and notifications | yes | yes | yes |
| Create a project | yes | yes | yes |
| Read entries on that project, whoever wrote them and whether or not their assignment has since ended | no | yes | yes |
| Edit or delete another member's entry on that project | no | yes, if `coordinatorsMayEditOrDeleteEntries` is on (§16.32) | yes, always (§16.32) |
| Approve, reject or return an entry on that project | no | yes, except their own | yes, including their own (amended 23 November 2026) |
| Edit that project and manage its activities | no | yes | yes |
| Add and remove volunteer assignments on that project | no | yes | yes |
| Add and remove coordinator grants on that project | no | yes, if the §15.3.3 setting is enabled, never for themselves | yes |
| Archive and restore that project and its activities (D-041) | no | yes | yes |
| Read or approve project-less entries | own only | no | yes |
| Manage memberships, roles and organisation settings | no | no | yes |
| Read the audit trail | no | no | yes (B11 may widen) |

**Self-approval.** A coordinator may not approve their own entry: on a
coordinated project the reviewer is another active coordinator of that
project or an administrator. Where neither exists the entry stays pending,
the project's no-coordinator warning (§15.3.1) is the signal, and the remedy
is a second grant or an administrator — not a self-approval flag.

**Amended 23 November 2026:** for the MVP, an administrator *may* approve
their own work. The coordinator rule stands, because a coordinator's own
entries are exactly the case where a second pair of eyes exists cheaply
(another coordinator, or an administrator). An administrator has no reviewer
above them short of another administrator, so forbidding self-approval would
leave a single-administrator organisation with unreviewable hours and no
remedy but staffing. The exception is narrow and explicit: it applies to the
administrator role only, it does not extend to coordinators, and the audit
trail records the reviewer either way, so a self-approved entry is visible as
one.

**Project-less entries.** Administrator only, for reading and for approving;
the author reads their own. A grant is scoped to a project object and these
entries have none, so this is exclusion rather than a separate rule. It
answers §15.12 item 4's question about the boundaries of coordinator
authority over project-less entries, and repeats the answer already given in
§15.3.2's neighbourhood: a coordinator who needs them needs the
administrator role.

**Project creation.** Any member with an active membership may create a
project. In the same transaction the creator is granted as its first
coordinator, unless the creator is an administrator — an administrator's
authority needs no grant, and §15.3.2 keeps them out of the coordinator list
unless granted through the ordinary path. This is not a breach of §15.3.3:
that rule forbids adding oneself to a project that already exists, whereas
this grant is part of creating a new one, recorded with `granted_by` set to
the creator so the audit trail shows it for what it is.

**Project-creation approval.** An organisation-wide setting,
`projectCreationRequiresApproval`, default off. When it is on:

- a member without the administrator role creates a project by filing a
  request, and no project exists until an administrator approves it, so there
  is nothing half-built to assign to, schedule against or report on;
- the request is visible to the person who filed it and to administrators, and
  the requester may withdraw it; withdrawal retains the record rather than
  deleting it;
- an administrator approves it — the project is written then, `active`, with
  the requester as its first coordinator — or rejects it;
- an administrator's own creation is never queued: it is `active` from the
  first write, with no grant, as the paragraph above already says.

**Amended 30 November 2026 (§16.57, D-090):** this paragraph first described a
project created in a `pending` state, which would have been a third state the
table has never carried. The owner has settled a request object instead: the
project is written on approval, the intention is what waits, and `projects`
keeps its four columns. What the paragraph required — a second signature before
a project exists — is unchanged; only the object that holds it has moved.

**Accepted costs.**

- Two sources of authority instead of one, so every project-scoped check
  joins the grant table rather than reading a column.
- Coordinator status is derived. The API never returns "coordinator" as a
  role value, and the client cannot label someone a coordinator without
  asking which projects.
- A one-coordinator project cannot approve that coordinator's own hours
  without an administrator or a second grant; an administrator can, and the
  audit trail shows that they did.
- Administrators may approve their own entries, so an organisation that wants
  independent review of an administrator's hours needs a second administrator.
  The setting is visibility, not prevention: the reviewer field makes a
  self-approved entry obvious after the fact.
- An administrator is not automatically in a coordinator list, so "who runs
  this project?" is answered by grants, never by roles.
- Creation approval adds a request the client must render and a queue an
  administrator has to watch, without adding a project state.

**Rejected alternatives.**

- **Coordinator as a third role** (the withdrawn B6 proposal). It cannot
  express "volunteer everywhere, coordinator on one project" without
  granting instance-wide coordinator affordances, and it invents a
  coordinator who coordinates nothing.
- **A single `coordinator_id` column on `projects`.** One coordinator per
  project contradicts §15.3.1; overwriting the column destroys the history
  §15.3.6 preserves; and the last-coordinator guard in §15.3.1 becomes
  meaningless. A coordinator's own entries would have no reviewer but an
  administrator, permanently.
- **Role sets** (a membership holding several roles). Every check becomes a
  union, the common case needs two roles kept in step, and "may this person
  approve this entry?" stops having one answer.
- **Per-permission grants.** Every permission becomes data to seed,
  migrate and audit; a small organisation administers a permission system
  instead of its projects.
- **Self-approval for coordinators.** It removes review where review is
  cheapest to arrange (another coordinator, or an administrator). The
  administrator case is the only exception, adopted 23 November 2026 and
  limited to that role.

**Resolves:** backlog item B6 (§17), and §15.12 item 4. It supplies the
representation §15.3 describes: §15.3.1–§15.3.3 keep their confirmed
behaviour, now backed by one table rather than a role. It leaves open the
project state machine (item 1), the categories of entry that require
approval at all, and who besides an administrator may read the audit trail
(B11).

## 16.19 Retention and erasure: keep the record, anonymise the person

**Confirmed decision (D-052) — 23 November 2026.**

Deleting hours and honouring an erasure request pull in opposite directions
until the objects are separated. The hours are the organisation's record of
work performed. The identity is the person's. Retaining one and destroying
the other answers both.

**The case this protects.** Marisol volunteered 340 hours across two years,
coordinated the Saturday Pantry for six months and approved 61 entries. She
moves away and asks the organisation to delete everything about her, three
weeks before a funder's audit samples the Saturday Pantry hours. Deleting her
entries would destroy reported hours; deleting her user row would orphan
`createdBy`, `reviewedBy` and `grantedBy` on every one of those records;
doing neither would ignore her request. Anonymising her row settles all
three: the hours still count, the approval trail still points at a stable
principal, and nothing left in the instance says who Marisol was.

**Amended 28 November 2026 (D-071, §16.38):** the last clause overstates what
erasure does. Her name is gone; the `notes` on her entries, any display name a
pre-erasure `changes` pair captured, and the shape of her hours and grants are
not. Erasure is pseudonymisation, and §16.38 corrects the claim rather than
leaving this paragraph to promise anonymity.

**Rules.**

1. **A membership ends; the account persists.** The role closes, every
   `project_coordinators` grant ends at that instant (D-051), and pending
   assignment requests cancel under the existing departure rules — now §16.52
   (D-085): every one of them becomes `cancelled` in the transaction that ends
   the membership, with `decided_by` naming the administrator. Every active
   assignment ends at the same instant as well (§16.53, D-086), with the
   boundary §16.51 (D-084) fixes; leaving them open would keep a removed
   person's dates eligible and revive them on a rejoin. The person
   can no longer authenticate into anything operational. Re-joining creates a
   new membership and needs a new grant.
2. **Erasure pseudonymises the user row in place.** One administrator performs
   it, against one person at a time: `email` is replaced with the constant
   sentinel `erased@invalid`, `displayName` becomes "Former member",
   tokens, sessions, profile fields and any live enrollment grant are destroyed,
   and `anonymisedAt` is set. There is no stored credential to destroy, because
   the credential is a grant redeemed once and spent (§16.45, D-078). The `id` survives, so entries, reviews and grants
   keep a coherent but unidentifiable author. The act's authority, its limits
   and what the record may claim for it are §16.38's business (D-071).

**Amended 28 November 2026 (D-071, §16.38):** the placeholder was written for
an address column that had to stay unique, and the partial index of §16.37
removed that requirement, so one constant now serves every erased row; the name
is "Former member" because the role lives on the membership and an erased
administrator was never a volunteer. The behaviour — identity destroyed,
record kept — is unchanged, but it is pseudonymisation and is now called that.
3. **Entries are never deleted as part of erasure.** The work they record
   belongs to the organisation, not to the person who performed it. This has
   to be said plainly in whatever the organisation tells its volunteers,
   because it is the part people are surprised by.
4. **Archived projects have no expiry.** They are restorable by design
   (D-043), and an audit three years later is exactly when restore matters.
   No automatic purge and no retention timer in the MVP.
5. **Personal export is synchronous and self-service.** `GET /v1/me/export`
   returns the caller's own profile, membership, entries, grants and
   notifications as one document, built from the same scoped queries the
   lists already use. No job queue and no email delivery. Its
   `membership.status` draws on the three    values §16.37 fixes (`active`,
   `inactive`, `removed`), so the export no longer carries a field with no
   defined vocabulary (D-070, §16.38). Its `profile.email` is the caller's own
   address, and an erased person has no session and no grant to sign in with, so an
   export is never assembled from an anonymised row (§16.38, D-071). This is
   the person's own copy of their own data; the separate report export
   (§16.41, D-074) is an administrator's instance-wide CSV, scoped by that
   decision rather than this one, and it writes an audit row where this one
   does not.
6. **There is no organisation-purge endpoint.** With one instance per
   organisation (D-050), decommissioning is an operational act: whoever can
   drop the database already holds the credentials to do it. A button that
   erases every hour the organisation ever recorded is a worse hazard than a
   missing feature. If one is demanded later it needs an export-first step
   and a typed confirmation, never a normal administrator action.
7. **The API never promises deletion of hours.** Nothing in a consent flow,
   an export response or an error message may imply that an erasure request
   removes the organisation's time records.

```json
{
  "exportedAt": "2026-11-23T10:02:11Z",
  "apiVersion": "v1",
  "profile": { "id": "9c21…", "displayName": "Marisol Vega", "email": "m.vega@…" },
  "membership": { "role": "volunteer", "status": "active", "joinedAt": "2024-02-11T09:00:00Z" },
  "entries": [
    { "id": "…", "startedAt": "2026-03-07T14:00:00Z", "durationSeconds": 14400,
      "approvalStatus": "approved", "projectId": "a3f1…" }
  ],
  "coordinatorOf": [
    { "projectId": "a3f1…", "grantedAt": "2025-10-04T08:12:00Z", "endedAt": "2026-04-30T17:00:00Z" }
  ],
  "notifications": [ { "id": "…", "createdAt": "2026-03-08T09:15:00Z", "readAt": null } ]
}
```

| Option | What it does for Marisol | What it costs |
|---|---|---|
| **Retain the record, anonymise the person (recommended)** | Identity gone, hours and approval trail intact | Not a complete erasure: hours remain, attributable to a pseudonymous `id` that still marks one person's work (§16.38) |
| **Hard delete the user and cascade her entries** | Complete removal | Reported hours vanish, the funder's sample no longer reconciles, other people's reviews point at nothing |
| **Hard delete the user, keep entries with `createdBy` nulled** | Complete removal of the person | The record can no longer say who submitted or approved it, which is the guarantee D-041 and §16.16 exist to give |
| **Refuse erasure until a retention period expires** | Nothing | Defensible only with a stated period and a legal basis, and the MVP has neither |

**Accepted costs.**

- Email uniqueness is enforced only among live accounts
  (`WHERE anonymised_at IS NULL`), so a sentinel cannot block a real address
  and no per-row placeholder is needed (§16.36, §16.38).
- The export endpoint must be kept in step with every field the other
  endpoints later gain, or it silently becomes a partial answer to a
  legal-flavoured request.
- The organisation's own terms have to carry a sentence the API cannot
  enforce: hours are retained, identity is not.
- An anonymised person may return with the same address and be treated as new —
  an administrator creates a fresh account, since nobody registers themselves
  (§16.45, D-078) — with no link to the old record. That linkage is a feature, not a
  leak, and it is also an accepted loss of continuity.

**Rejected alternatives.** Hard deletion of the person with their entries
(destroys reported hours and the audit trail), hard deletion with nulled
authors (breaks attribution, which is the point of the audit trail), a
configurable retention period in the MVP (funding audits want records kept,
not purged, and a period nobody sets is machinery nobody maintains), and a
whole-instance purge button (a destructive operation with no undo, offered
to the least supervised administrator).

**Amended 28 November 2026 (D-072, §16.39).** The rejection of a configurable
retention period stands for everything that carries the record, and narrows
for two classes that do not: an organisation sets its mailbox window and the
window for resolved assignment requests, within floors, with shortening
effective at the next sweep after a confirmation. Nothing here is reversed:
the record is still never deleted on erasure, and no class in the catalogue
holds an entry, a project or a person.

**Left open.** Whether the catalogue of organisation-set periods grows beyond
the two classes D-072 allows, which is §16.39's question now; the retention
period the record itself lacks, which is a decision to have none rather than
an omission, and the jurisdiction and lawful basis this record names nowhere
(§16.38, D-071); and the
legal wording the organisation gives its volunteers, which is outside the API.
Whether the audit trail shows that a record was anonymised is no longer open:
it does, and D-067 rule 4 says in what shape (§16.38).

**Resolves:** backlog item B7 (§17); §16.38 (D-071) reviews the trade without
reversing it. It also constrains B11: the audit trail must survive
anonymisation and must record the erasure itself.



## 16.20 Request identity and load control: server ids, token buckets, size caps

**Confirmed decision (D-053) — 23 November 2026.**

Every response already carries a `requestId` (D-039), and nothing said where
that id comes from. Three questions sit in that gap: who names a request, how
fast a caller may repeat one, and how large one request may be. They are
answered together because all three protect the same thing — the instance's
ability to answer the next volunteer correctly.

**The case this protects.** Saturday, 09:05. Twenty volunteers arrive for the
pantry shift and enroll over the pantry's single wi-fi connection. Dee has
fourteen entries queued from a week offline and her phone releases them the
moment it sees the network. One phone, still on an old build, has a retry bug
that fires the same submission every 400 milliseconds. Without a convention
the third event is indistinguishable from the first two: the instance spends
its morning absorbing retries, and when someone reports "it didn't save at
09:05" the only available answer is that it was slow around nine. With one,
each request has a name, the runaway phone is told to wait, and the report is
answered from a log line.

**Rules.**

1. **The server mints the request id.** Every response — success or failure —
   carries `X-Request-Id`: a UUIDv7 generated on arrival, before the body is
   parsed. Version 7 rather than 4 because its leading bytes are a millisecond
   timestamp, so log entries sort and range-query by id with no second index
   and two requests in the same second still order deterministically.
2. **An inbound `X-Request-Id` is never adopted.** If a caller sends one it is
   ignored — not merged, not echoed. Otherwise any client could write
   arbitrary text into the log, reuse another request's identity, or make
   eleven different attempts share one name and destroy its only use.
3. **A client may attach its own reference.** `X-Client-Request-Id` is
   optional, matched against `^[A-Za-z0-9._:-]{1,64}$`, written to the request
   log line and echoed in the response under the same name. A value that does
   not match is dropped silently, never rejected: a tracing nicety must not
   fail a legitimate write. It is a second identifier, never a replacement,
   and it is what the app sends when it wants to recognise its own queue item.
4. **Signed-in traffic is limited per user.** A token bucket of 300 requests
   per minute with a burst of 60, keyed by the authenticated user id. Dee's
   fourteen queued entries are fourteen tokens from a bucket that starts full;
   a runaway loop is eventually stopped; and neither can touch anyone else's
   allowance.
5. **Unauthenticated traffic is limited per address.** 60 per minute, burst
   10, keyed by the address the connection came from. Only enrollment and token
   refresh live here (§16.45): the grant is redeemed unauthenticated, and
   issuing one is an authenticated administrative act. The bucket's purpose is
   to make code guessing slow, not to ration a room: twenty enrollments in a
   minute fit inside 60.
6. **The bucket is a token bucket, not a fixed window.** Tokens refill
   continuously and a caller that idles accumulates up to the burst. A fixed
   window would allow 60 requests at 11:59:59 and another 60 at 12:00:00 —
   exactly the double burst the limit exists to prevent.
7. **Every response reports the bucket state**, on `429` as well as on success:
   `RateLimit-Limit` (the bucket's capacity), `RateLimit-Remaining` (tokens
   left, floored at zero) and `RateLimit-Reset` (seconds until at least one
   token is available again). A client that reads them can slow down before it
   is refused rather than after.
8. **Exhaustion is a `429 RATE_LIMITED`, never a dropped connection and never
   a silent delay.** `Retry-After` carries the wait in seconds, and
   `details.retryAfterSeconds` repeats the same number for clients that read
   only the envelope. Nothing about the request is stored or half-applied.
9. **A request body over 1 MiB is refused with `413 PAYLOAD_TOO_LARGE`**,
   before parsing and without buffering the whole body: a declared
   `Content-Length` over the cap is rejected on the header alone, and a chunked
   body is counted and cut at the limit. Authentication is decided from
   headers, so an unauthenticated oversized body gets `401` and is never read.
   A single entry is a few hundred bytes; 1 MiB is roughly four thousand of
   them. Batch submission is not in the MVP, which is the cost of the cap.
10. **`details.errors` is capped at 100 entries**, in discovery order, with
    `truncated: true` when more were found. Silently returning the first
    hundred would let a client fix everything listed and still fail with no
    explanation; the flag is what makes the cap honest.
11. **Strings are never truncated at write time.** An over-length field is
    rejected with its own field code. Cutting a value to fit stores something
    the person did not write, and nothing downstream can detect it.
12. **A query string over 8 KiB is `400 MALFORMED_REQUEST`**, using the code
    D-039 already assigns to an unparseable request: at that size the request
    is malformed rather than merely large. `pageSize` stays capped at 100
    (D-040); list bodies are server-shaped and need no separate ceiling.

```http
HTTP/1.1 201 Created
Location: /v1/time-entries/0f6a…
X-Request-Id: 0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a20
X-Client-Request-Id: dee-queue-14
RateLimit-Limit: 300
RateLimit-Remaining: 287
RateLimit-Reset: 1
```

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 12
RateLimit-Limit: 300
RateLimit-Remaining: 0
RateLimit-Reset: 12
X-Request-Id: 0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a20
```

```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Too many requests. Retry after 12 seconds.",
    "requestId": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a20",
    "details": { "retryAfterSeconds": 12 }
  }
}
```

```json
{
  "error": {
    "code": "PAYLOAD_TOO_LARGE",
    "message": "Request body exceeds the 1 MiB limit.",
    "requestId": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a21",
    "details": { "limitBytes": 1048576 }
  }
}
```

| Option | What happens on the support call | What it costs |
|---|---|---|
| **Server-minted UUIDv7, with an optional client reference (recommended)** | The reported id resolves to one log line; the client's own reference is there beside it | Two headers to explain, though the second is optional |
| Adopt a client-supplied `X-Request-Id` when present | One id end to end, when clients cooperate | The log becomes caller-controlled: duplicate and invented ids make it untrustworthy exactly when it matters |
| Require the client to send the id | Strong correlation for well-behaved clients | A client that crashes before generating one cannot be traced at all, and the server cannot refuse the request on that basis |
| No id on successful responses | Nothing to explain | A report about a reply that *looked* successful has nothing to search for; D-039's promise becomes half true |

| Bucket key | Effect on the Saturday rush | Cost |
|---|---|---|
| **Per user when signed in, per address when not (recommended)** | Twenty enrollments and one large queue are both accommodated; only the runaway phone is stopped | Two rules and two sets of numbers |
| Per address for every route | One rule | Twenty volunteers on one connection share 60 requests a minute; the twelfth person is locked out by the first eleven and reads it as an outage |
| Per user and per address combined, signed-in included | Tightest | A shared pantry connection throttles people who did nothing wrong, and the bucket that binds is never the one the error message describes |

**Accepted costs.**

- `Retry-After` and `details.retryAfterSeconds` are two renderings of one
  number, so they can disagree. A test asserts equality; the duplication buys
  generic HTTP clients and envelope-only clients each the field they read.
- Buckets live in process memory, so a restart forgives an exhausted caller
  and two processes mean two allowances. Correct for the single-process
  deployment the MVP ships; a shared store is the fix if the instance is ever
  scaled out, and `Remaining` is approximate until then.
- The address bucket treats a household, a pantry and a carrier-grade NAT as
  one caller. Sixty a minute is chosen to sit above a room full of enrollments;
  a room of sixty arriving in the same seconds will see `429`, and the message
  has to be phrased so that reads as "wait a moment" rather than "broken".
- The address is taken from the connection, not from `X-Forwarded-For`. Behind
  a reverse proxy every request shares the proxy's address until the proxy is
  configured, which is an operator step the deployment notes must carry.
- Limits are deployment configuration, not an administrator setting. Whoever
  deploys the instance can change the numbers through environment
  configuration; there is no in-app control, and no supported state in which
  the buckets are switched off — a disabled limit is protection whose absence
  nobody notices. An organisation that needs a different ceiling needs
  whoever deployed the instance.
- Three extra headers on every response, including list responses where they
  are least interesting.

**Rejected alternatives.** A fixed per-minute window (double burst at the
boundary), a per-address limit on authenticated routes (punishes shared
connections), a `429` without `Retry-After` (the client guesses), dropping the
connection instead of answering (indistinguishable from a network fault, and
invisible in the log), truncating over-length strings (stores data the person
did not enter), returning every validation error without a cap (a response
larger than the request), and making `X-Request-Id` client-supplied (a log any
caller can forge).

**Left open.** Whether the three `RateLimit-*` headers should later add the
IETF combined `RateLimit` field — additive, and a client that reads either
keeps working; whether the audit trail stores `X-Client-Request-Id` (it does
not in the MVP: the request log does, which keeps audit rows small); whether
an in-app administrator control over the numbers should ever exist
(deployment configuration is enough for the MVP), the buckets themselves
never being switchable off, for the reason given under accepted costs; and whether `429` timing on enrollment needs to be made uniform with
`401` to avoid revealing whether an address has an account — **answered in
D-056 (§16.23):** the per-address bucket is applied before the grant is
examined, so a blocked address receives `429` with `Retry-After` regardless.
With D-078 (§16.45) the question is moot anyway: an enrollment carries no
address to look up.

**Resolves:** backlog item B13 (§17). It also closes D-039's "no `retryable`
flag yet" note: `429` is the one retryable status, by D-049's classification
(§16.16), and every other `4xx` is terminal for that request.

## 16.21 One list contract for every collection

**Confirmed decision (D-054) — 24 November 2026.**

D-037 and D-040 fixed what a page looks like and how time entries are ordered.
Four other collections exist as soon as the interface does — notifications,
assignment requests, users and the audit log — and each has its own natural
order. Undecided, they diverge, and every client learns the same lesson four
more times.

**The case this protects.** Nadia coordinates the Saturday Pantry. Monday at
08:50 she opens the dashboard: 43 pending assignment requests, 212 unread
notifications, and an auditor asking what happened to eleven entries in
October. Without a shared contract the app carries four pagers, four empty
states and four retry rules; pasting a notifications cursor into the requests
list returns a plausible page of the wrong rows, and nobody notices until a
request goes unanswered. With one contract the app carries one pager, and the
mistake is a refused cursor instead of a silent misreading.

**Rules.**

1. **One envelope, no exceptions.** Every list endpoint returns exactly
   `items`, `nextCursor` and `pageSize` (D-040). `nextCursor` is `null` on the
   last page. Nothing else appears at the top level — no per-collection key,
   no wrapper object, no bare array.
2. **Each collection has one fixed total order**, ended by the row `id` so the
   order is total and two rows sharing a timestamp cannot swap between pages.
   There is no `sort` parameter in the MVP.
3. **Live results, as for entries.** Each page reflects current state (D-035):
   deduplicate by `id`, and refresh rather than assuming a scroll was
   complete. A row whose sort key changes mid-scroll may repeat or be skipped.
4. **A cursor belongs to one collection and one filter set.** D-037's token,
   with one payload field added: `c`, the collection, alongside the existing
   `v`, `k` and `q` (D-037's `v` is the format version, which is exactly how
   its payload is allowed to grow). `q` still fingerprints the normalised
   filter set; `k` becomes each collection's ordering tuple, still ending in
   the row `id`. Presenting a cursor to another collection, or after changing
   a filter, is a `400 CURSOR_QUERY_MISMATCH` rather than a page of the wrong
   rows — the collection is compared before the fingerprint, so the two
   mistakes produce the same code. Changing `pageSize` mid-scroll is
   permitted, because `q` excludes it and the frontier does not move.
5. **Filters narrow; they never reorder.** The filter sets below are the whole
   of the MVP's, and an unknown parameter is a `400 VALIDATION_FAILED` rather
   than being ignored.
6. **No list returns a total.** A count on every page of the audit log is a
   scan of everything the organisation has ever done, and it implies the
   frozen view D-035 rejected. Unread and pending figures come from one dedicated
   counting endpoint, decided in §16.43 (D-076), and never from a list.
7. **The users list is administrator-only and hides what it need not show.**
   `q` matches a display name by prefix and an email address exactly — no
   free-text search in the MVP. The email match runs with
   `anonymised_at IS NULL`, so the sentinel is not a search handle: a query
   for `erased@invalid` returns nothing rather than every erased person. An anonymised person appears under their
   stable `id` with `anonymisedAt` set, the constant name "Former member" and the email withheld — rendered `null`, never the stored sentinel (D-052; §16.38) — so history stays coherent without inventing a status value D-052 did not define; the `status` filter is now the three-value list of §16.37 (D-070). Coordinators reach people through their project's
   assignments; a coordinator-facing directory would be a filter on this same
   route, not a fifth shape.
8. **The audit list's shape is fixed here; its contents and its readers are
   not.** B11 still decides what is recorded and who may read it. B8 fixes only
   that it is a page of immutable rows in the envelope, newest first.

| Collection | Fixed order | Notable filters |
|---|---|---|
| **Notifications** | `createdAt` desc, `id` desc | `unreadOnly`, `since`, `until` |
| **Assignment requests** | pending group first (`requestedAt` asc, `id` asc), then resolved group (`requestedAt` desc, `id` desc) | `status`, `projectId`, `volunteerId` |
| **Users** | `displayName` asc (case-insensitive), `id` asc | `role`, `status`, `projectId`, `q` |
| **Audit log** | `occurredAt` desc, `id` desc | `actorId`, `entityType` + `entityId`, `action`, `from`, `to` |

The assignment-request order needs its reason stated, because it is the one
that is not simply "newest first": the pending group is a queue, so the person
who has waited longest is served first, while resolved rows are history and
read newest-first. It is one total order, not two: `(group, requestedAt, id)`,
where `group` is `0` for pending and `1` otherwise.

```json
{
  "items": [
    { "id": "5b7c…", "type": "ENTRY_APPROVED", "createdAt": "2026-11-22T18:04:00Z",
      "readAt": null, "entryId": "0f6a…", "projectId": "a3f1…",
      "message": "Your entry for 22 Nov was approved." }
  ],
  "nextCursor": "eyJjIjoibm90aWZpY2F0aW9ucyIsImYiOiJ1bnJlYWQiLCJrIjpbIjIwMjYtMTEtMjJUMTg6MDQ6MDBaIiwiNWI3YyJdfQ",
  "pageSize": 50
}
```

```json
{
  "items": [
    { "id": "c19e…", "status": "pending", "requestedAt": "2026-11-20T07:12:00Z",
      "volunteerId": "9c21…", "projectId": "a3f1…", "decidedAt": null,
      "decidedBy": null, "note": "Can cover the early shift." }
  ],
  "nextCursor": null,
  "pageSize": 50
}
```

```json
{
  "items": [
    { "id": "e004…", "occurredAt": "2026-10-04T08:12:00Z", "action": "COORDINATOR_GRANTED",
      "actorId": "77bd…", "entityType": "project", "entityId": "a3f1…",
      "requestId": "0193a0f4-…", "before": null, "after": { "grantedTo": "9c21…" } }
  ],
  "nextCursor": "eyJjIjoiYXVkaXQiLCJrIjpbIjIwMjYtMTAtMDRUMDg6MTI6MDBaIiwiZTAwNCJdfQ",
  "pageSize": 50
}
```

| Option | What Nadia's app gets | What it costs |
|---|---|---|
| **One envelope, fixed order per collection, collection-bound cursors (recommended)** | One pager for five lists; a mismatched cursor fails loudly | Four order rules and four filter sets to document, and no way to ask for "newest pending" |
| One envelope, but `offset`/`limit` for the three small collections | Marginally simpler cursors | Rows shift while scrolling, producing duplicates and silent omissions — the failure D-035 exists to prevent |
| A bespoke body per collection (`{notifications, unreadCount}`, bare arrays) | Each screen fits perfectly | Four shapes, four clients, four ways to break, and a fifth on the next collection |
| One envelope plus `total` on every list | "43 pending" straight from the response | A count on every scroll page of the audit log, and a frozen-view promise the design does not make |

**Accepted costs.**

- Four order rules and four filter sets must be written down and tested, and
  the two-direction assignment-request order needs its one sentence wherever
  client authors look.
- No `total` in any list means the unread badge needs its own small endpoint —
  supplied on 28 November 2026 by §16.43 (D-076) — not something B8 quietly
  settles, and B8 still does not settle it.
- The audit list's shape is fixed before B11 decides what it contains and who
  may read it, so B11 inherits a shape rather than choosing one.
- The users list is administrator-only in the MVP; a coordinator who wants to
  browse people is served by their project's assignments instead. That is a
  smaller MVP surface and a visible gap if coordinators ask for it.
- `q` is a prefix match on names and an exact match on addresses. Anything
  resembling search is deferred, and someone will ask for it.
- Five collections to keep in step as fields are added, where four divergent
  shapes would each drift on their own.

**Rejected alternatives.** Offset pagination for the smaller collections
(unstable under inserts), bespoke bodies per collection (four shapes to keep
in step and four client pagers), `total` in list bodies (cost on every page,
and it implies a snapshot), a `sort`/`order` parameter in the MVP (it
multiplies the cursor's fingerprint means "same list" across every collection
for a preference nobody has asked for yet), ignoring unknown query parameters
(a typo becomes silently unfiltered data), and returning a bare array (no room
for `nextCursor`, so no way to continue).

**Left open.** Whether an `order` parameter ever arrives, and on which
collections; free-text search over users; ~~notification retention, which is B10 and §15.12 item 25~~ — settled 28
November 2026 (§16.39, D-072); ~~the audit list's contents and access, which is
B11~~ — settled 26 November 2026 (§16.34, D-067); ~~the counting endpoints,
already deferred~~ — decided 28 November 2026 (§16.43, D-076); and whether a coordinator-facing
directory is wanted, which would be a filter rather than a new shape.

**Resolves:** backlog item B8 (§17). It constrains B10 (notification filters
now exist, so transport must not invent a second list) and B11 (the audit
list's shape is fixed; its contents, immutability rules and readers are not).

## 16.22 What a write returns: the resource, and the counts that come before it

**Confirmed decision (D-055) — 24 November 2026.**

D-049 fixed the shape of a create and its replay for time entries. D-042 fixed
that an archive confirmation names its impact **before** the act. Every other
mutation — submit, approve, reject, archive, restore, grant, revoke, cancel,
mark read — sat between those two answers with none of its own. This section
generalises the first and keeps the second.

**The case this protects.** Nadia opens the pantry's archive dialog. It says
twelve assignments will end and three pending requests will be cancelled. She
confirms, and three things have to be true at once, without a refresh:

- her screen shows the project archived, because the response is the new state
  rather than a bare acknowledgement;
- Dee's phone, replaying the same approval out of last night's queue, shows no
  error, because the second attempt is recognised as the same act;
- the audit trail later shows what actually happened, not the count Nadia
  approved — a volunteer asked for access while the dialog was open, so four
  requests were cancelled, not three.

**Rules.**

1. **Every successful mutation returns the full current representation of the
   resource it changed**, in the shape its read already uses. Not a
   `{ "success": true }`, not a patch of the changed fields, not an empty body.
2. **Creation is `201 Created`** with `Location: /v1/<collection>/<id>` — paths
   carry the `/v1` prefix settled under §15.12 item 31 — and the new resource as
   its body, including `version: 1` where the resource is versioned.
3. **Everything else is `200 OK`** with the resource in its new state. A
   mutation's answer and a read's answer are the same representation, so a
   client that just wrote something does not have to fetch it back to render it.
4. **A replay is `200 OK` with `Idempotency-Replay: true` and the same body
   shape**, with `version` at whatever it is now rather than at the value the
first attempt returned (D-049, §16.16). A replay carries the entry's derived
`hasConflict` and `conflicts` like any other read, so a client whose first
response was lost still shows the conflict warning (§16.29, D-062). Two sources of identity are used,
   chosen by what the record already guarantees:
   - where the client supplies the `id` (entries, projects, activities), the
     insert-on-conflict rule of D-049 decides;
   - where the business rule already makes the row unique (one active grant per
     project and person; one pending request per project and person), the
     constraint decides, and a retried create returns the **existing row** as a
     replay rather than a `409`. A constraint that already says "this can exist
     once" is the idempotency key; a second mechanism beside it could only
     disagree with it.
5. **State-setting operations are idempotent by outcome, not by header.**
   Archiving an archived project returns `200` with the original `archivedAt`;
   restoring an active project returns its current state (D-042, D-043).
   Nothing about repetition has to be signalled, because the body already says
   the state was already the requested one.
6. **`409 VERSION_MISMATCH` keeps the shape D-049 fixed** —
   `{ "currentVersion", "updatedAt", "current": { …resource… } }` — for every
   versioned resource, not only entries. Entries add `changedFields` to it
   (§16.28, D-061). The `current` copy saves the round
   trip; a client replaces its copy wholesale rather than merging two versions
   field by field, which is how a stale field survives unnoticed.
7. **No mutation returns counts.** What the act affected is named by the
   confirmation read before it, not by the act afterwards. Archival's impact is
   read from `GET /v1/projects/{id}/archival-impact`, which uses the same
   authority as the act itself (D-041):

```json
{
  "assignmentsEnding": 12,
  "pendingRequestsCancelling": 3,
  "activitiesArchiving": 2,
  "computedAt": "2026-11-24T09:08:00Z"
}
```

   The figures are **advisory**: the interval between reading them and acting is
   real, someone may submit in it, and the act must not be refused because its
   consequences moved. A confirmation that says "three" and a trail that says
   "four" is the honest pair; a confirmation and a response that both say three
   while four were cancelled is the dishonest one.

8. **Deletion is the one `204 No Content`.** A user may delete their own
   notification (§15.3.8), and there is no representation left to return. Entries
   are never removed (D-052): the entry delete route marks the row and returns
   it (§16.30, D-063), so this rule still covers exactly the routes that leave
   nothing behind.
9. **A bulk endpoint, if one is ever added, returns `{ "updated": <n> }` and no
   rows**, because the client already holds them. Whether bulk mark-read exists
   is B10's.
10. **The server's own fields come from the server, in every response.**
    `createdAt`, `updatedAt`, `submittedAt`, `approvedAt`, `version` and
    `durationSeconds` are computed on the server; a value the client sent is
    never echoed back as though the server had confirmed it.

**The shapes.** The paths and verbs below are illustrative — item 29 settles
those — but the status codes and bodies are what this decision fixes.

```http
HTTP/1.1 201 Created
Location: /v1/projects/a3f1…/coordinators/c19e…
X-Request-Id: 0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a52
```

```json
{
  "id": "c19e…",
  "projectId": "a3f1…",
  "userId": "9c21…",
  "grantedBy": "77bd…",
  "grantedAt": "2026-11-24T09:02:41Z",
  "endedAt": null
}
```

A second identical grant request, from a coordinator who did not see the first
answer, returns `200 OK`, `Idempotency-Replay: true`, and that same row.

```json
{
  "id": "6f1c9a3e-…",
  "version": 4,
  "approvalStatus": "approved",
  "approvedAt": "2026-11-24T09:12:41Z",
  "reviewedBy": "77bd…",
  "updatedAt": "2026-11-24T09:12:41Z",
  "durationSeconds": 10800
}
```

and when someone else got there first:

```http
HTTP/1.1 409 Conflict
```

```json
{
  "error": {
    "code": "VERSION_MISMATCH",
    "message": "This entry has changed since you loaded it.",
    "requestId": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a53",
    "details": {
      "currentVersion": 7,
      "updatedAt": "2026-11-24T09:12:02Z",
      "current": { "id": "6f1c9a3e-…", "version": 7, "approvalStatus": "approved" }
    }
  }
}
```

| Option | What Nadia's screen does | What it costs |
|---|---|---|
| **Full representation on every mutation, counts only in the confirmation read (recommended)** | Renders the new state from the reply; no refetch, no stale card | Larger responses — a project's forty fields come back on every status change |
| `204 No Content` on every write, client re-fetches | Nothing to design | Two requests per action, a race between them, and an offline client that cannot refresh at all |
| Return only the fields that changed | Smallest responses | Every client merges, and a merge bug looks exactly like a server bug |
| Counts in the archive response as well as before it | Confirms the impact afterwards | Restores the after-the-fact count D-042 removed, and it can disagree with the confirmation the person actually approved |

**Accepted costs.**

- Mutation bodies are larger, and each is a snapshot that can go stale the
  moment someone else writes — which is why `version` travels with it.
- The impact read duplicates arithmetic the mutation performs, so one
  implementation must serve both, and the two must be allowed to differ.
- Constraint-based replay means every create route has to say which rule makes
  its rows unique; a route that cannot name one has no replay protection.
- `current` in a `409` is a whole resource in an error body, which is the
  largest error the API can produce.
- `204` survives as one special case that client libraries each handle their
  own way.
- The confirmation read is a route that exists only to fill a dialog, and it
  must not become a second, richer project view.

**Rejected alternatives.** `204` for all writes (forces a refetch and a race),
changed-fields-only patches (merge logic in every client), `{ "ok": true }`
(tells a client nothing it can render), counts in the archive response
(contradicts D-042's before-only confirmation), `currentVersion`-only `409`
(removes a round trip D-049 deliberately kept), and `Idempotency-Key` headers
(already rejected in D-049: the record's identity is the key).

**Left open.** Whether `updatedAt` is contract or convenience; the exact field
names in the impact payload; whether an `ETag`/`If-Match` pair ever replaces the
body `version` (it would be additive); and bulk shapes, which belong to B10 if a
bulk endpoint ever exists.

**Resolves:** backlog item B12 (§17). It settles the shape every mutation and
every route consumes, and it constrains B10 (a bulk mark-read, if it exists,
returns a count and no rows) and B11 (the audit trail records what the act did,
not what the confirmation predicted).

## 16.23 The session: a bearer token, a rotating refresh token, and no browser

**Confirmed decision (D-056) — 24 November 2026.**

D-050 fixed that each organisation runs its own instance, so authentication is self-hosted and there is no shared identity provider to inherit a token policy from. §3.1 left the credential itself open, and B14 (§17) carried everything about a sign-in that shapes the client: how long it lasts, how it is renewed, how it ends, and what a cookie would have required. The MVP has **one client, and it is the native mobile app** (§2.1) — the official Hourly client, whose backend is the server described here (§1); that single fact removes half of the question and changes one of its numbers.

**The case this protects.** A season at the Saturday Pantry: nine volunteers, one coordinator, and one basement with no signal.

- Dee works four hours in that basement. Four entries are recorded on the phone and sit in the queue.
- Sunday afternoon her phone finds a bar of signal on a bus. The queue starts to drain, the access token has expired, the app refreshes — and the bus enters a tunnel before the answer arrives. Server-side the refresh succeeded and the old token is spent; client-side the app still holds the old one and retries it. A rotation rule without a grace window reads that retry as a stolen token and ends the session. Dee is signed out with two entries still queued, waiting for a code from a coordinator she cannot reach on a moving bus.
- Priya volunteers only in tax season. Her last shift was 12 March; she opens the app on 8 June. A 30-day idle limit died on 11 April. Signing in again is survivable, but the same clock applied to a *device* rather than a person is what keeps a sold phone authenticated for weeks.
- Marcus loses his old phone in October. He signs in on the new one, opens the device list, and ends the old session. It has to stop on its next request, not thirty minutes later.
- A browser tab on the pantry's shared laptop must never be able to act as Nadia just because she once signed in on it. There is no browser client in the MVP (§2.1), so that case is removed rather than defended against.

Each of those is a different failure of the same design, and each is cheap to prevent with a rule here.

**Rules.**

1. **One credential type, one header.** Every route except `POST /v1/auth/enroll`, `POST /v1/auth/refresh`, `POST /v1/auth/join`, `GET /v1/join-tickets/{code}`, `POST /v1/auth/sign-in`, `POST /v1/auth/access-requests`, `GET /v1/auth/access-requests/{id}`, `POST /v1/auth/access-requests/{id}/register` and `POST /v1/auth/access-requests/{id}/session` requires `Authorization: Bearer <access token>`. No route accepts a token in a query parameter, a body field or a cookie. The nine unauthenticated routes are the ones that mint a token, or that carry a request to the point where one may be minted, or that serve the form which mints one: someone with no account cannot present a token in order to be admitted, and the join-ticket read answers with an organisation's name, its host and an expiry, so a registration screen can say where it is registering before an address is typed. That is the whole of the exception, so there is no third case to remember — including the session routes themselves, which are refreshed and then called like any other. **Amended 28 November 2026 (D-078, §16.45):** `POST /v1/auth/sign-in` is replaced by `POST /v1/auth/enroll`; the count stays two. **Amended 28 November 2026 (D-079, §16.46):**
the join-ticket pair joins them and the count is four; the read is the only
unauthenticated route that returns a body which is neither a token nor an error,
and it returns no personal data. **Amended 1 December 2026 (§16.46):** that read is
addressed by the ticket's **code** — `GET /v1/join-tickets/{code}` — because the
code is the only identifier the artifact a stranger holds carries, while the
administrator's revoke keeps the row's `id`. Two callers holding different keys is
the point, not an inconsistency: the person holding a slide can resolve the door
and nothing else, and the authenticated caller who owns the row uses the `id`. **Amended 28 November 2026 (D-080, §16.47):** the
sign-in pair joins them and the count is six — the create route and the one that
collects an approved session. **Amended 28 November 2026 (D-082, §16.49):** the
entry screen adds a third way in and the count is nine. `POST
/v1/auth/access-requests` takes an address, `GET /v1/auth/access-requests/{id}`
polls it, and `POST /v1/auth/access-requests/{id}/register` completes a
registration an administrator approved; the collector above is renamed from
`access-requests` to `access-requests` and changes in nothing else. The poll is
the second unauthenticated route returning a body that is neither a token nor an
error, and it returns nothing about the person.
2. **No cookie, therefore no CSRF, and no CORS.** The MVP has no browser client (§2.1). No response sets `Set-Cookie`, no route reads a cookie, and the API sends no `Access-Control-Allow-*` headers. A browser cannot use this API and is not meant to: without CORS headers, a page's scripted request is refused by the browser itself. A future web client is its own decision — cookie refresh, CSRF protection, an origin allowlist — additive to this one, not a dormant branch of it.
3. **The access token is a signed JWT lasting 30 minutes**, carrying `sub` (user id), `sid` (session id), `iat` and `exp`, and **nothing about permission**: no role, no grant list, no projects. Authorization is re-evaluated per request from the database (§4.5), so a revoked grant or a changed role takes effect on the next call rather than whenever a token happens to expire.
4. **The refresh token is opaque, single-use and rotating.** 32 random bytes, base64url, stored only as a SHA-256 hash. Every successful refresh mints a new access token *and* a new refresh token, and spends the old one. A refresh response is the only place a refresh token is ever issued.
5. **The session is bounded twice.** An **idle limit of 180 days**: 180 consecutive days without a successful refresh ends it. An **absolute limit of 400 days** from creation: no amount of use extends it. (**Amended 28 November 2026, D-078, §16.45** — the original numbers were 90 and 180, chosen while a password was still the working assumption.) Either limit ends the session with `401 UNAUTHENTICATED`. Both are deployment configuration with these defaults; an instance may shorten either, and may not raise either ceiling. **Amended 1 December 2026 — the limits are reported to the client, so the absolute one can be renewed before it arrives.** An enrollment or refresh response carries `idleTimeoutDays` and `absoluteTimeoutDays` beside the expiries, because an instance may shorten either and a hard-coded 400 in the app would warn at the wrong moment. Nothing about the limits themselves changes: they still end the session with `401`, and neither ceiling can be raised. What changes is that the client can offer its own-device grant (§16.45 rule 7) as a renewal thirty days out (CLIENT_REQS 3.4, 5.5), so the one expiry this design admits is "the server's choosing rather than the person's" becomes one the person makes while still signed in.
6. **A spent refresh token is replayed for 120 seconds, not punished.** After a rotation the previous hash and the pair it produced are kept for 120 seconds. A refresh arriving with the previous token inside that window returns **that same pair** — identical tokens, identical expiry — with `200 OK` and `Idempotency-Replay: true` (D-055's signal, reused rather than reinvented). No new rotation, no new session. Outside 120 seconds, presenting a spent token is treated as theft: the session is revoked and every token descended from it dies. The honest client sees one `401` and signs in; the thief's copy is already dead. **Reused 1 December 2026 (§16.45 rule 4):** redeeming a spent enrollment grant gets the same window, the same `200 OK`, the same `Idempotency-Replay: true` and the same session body, because a lost answer is a lost answer whatever was being answered. One term differs, and deliberately: outside the window a spent grant revokes nothing. A refresh token is a secret whose reappearance is evidence of theft; a grant is printed above a name and photographed, so its reappearance is evidence of reading — and revoking on it would let whoever holds the card end the session of the person who redeemed it.
7. **`sid` is checked on every request.** A correctly signed, unexpired access token is not sufficient: the row named by `sid` must exist, must not be revoked, and must be inside both limits. Otherwise `401`. This is what makes Marcus's lost phone stop within one request instead of within 30 minutes, and it is why a short access token does not have to be the only defence.
8. **Every authentication failure looks identical.** A spent, expired or unknown enrollment grant, an expired access token, a revoked session and a reused refresh token all return `401 UNAUTHENTICATED` with the same envelope and no further detail; `WWW-Authenticate: Bearer` is present for standards compliance. **Amended 28 November 2026 (D-078, §16.45):** there is no address to look up and no dummy hash to compare, so the uniform answer is a property of the route rather than a mitigation inside it. This also answers the question §16.20 left open about `429` at enrollment: D-053's per-address bucket is applied *before* the credential is examined, so a blocked address receives `429` with `Retry-After` whether or not the account exists. **Amended 1 December 2026:** a spent enrollment grant inside §16.45 rule 4's 120-second replay is answered `200` from the stored pair rather than `401`; every arrival that is not that replay is one of the failures above and keeps this one answer.
9. **Sessions are a resource the person can see and end.** `GET /v1/auth/sessions` lists them in a D-054 list body (`items`, `nextCursor`, `pageSize`) with `id`, `deviceLabel`, `createdAt`, `lastRefreshedAt` and `current`; `DELETE /v1/auth/sessions/{id}` ends one and returns `204 No Content` under D-055's deletion rule. **Signing out is that same route.**    There is no separate sign-out verb, because a sign-out and a remote
   revocation do exactly the same thing to the same row. An ended session
   stays visible for 30 days and is then deleted with its refresh-token
   hashes (§16.39, D-072): the device list is a recent history, not an archive.
10. **There is no credential to change; revocation is the only control.** **Amended 28 November 2026 (D-078, §16.45):** §3.1 never produced a credential route, and with an enrollment grant none is possible — a grant is redeemed once and spent. A session ends by `DELETE /v1/auth/sessions/{id}` under rule 9, or by the id's own revocation after a reused token. The original rule — a credential change revoking the user's other sessions — has nothing left to act on.
11. **The tokens live in the operating system's secure store.** iOS Keychain with `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`; Android Keystore-backed storage. Not `NSUserDefaults`, not `SharedPreferences`, not a log line, not a crash report, not a URL. **Amended 1 December 2026:** the class is `AfterFirstUnlock` for a reason §16.45 rule 14 contradicted — it said `WhenUnlocked`, which a refresh fired on a background wake cannot read, so rule 12's foreground refresh would be the client's only option and a locked phone could not refresh at all. `ThisDeviceOnly` is the half doing the work and is unchanged: no backup, and no second phone, whatever state the phone is in. A failed keychain read is a retry, never an empty store — an unreadable item is not a `401`, and only rule 8's `401` ends a session. Sign-out deletes the item explicitly: on iOS the Keychain otherwise survives app deletion, and a reinstall would silently resume a session the person believes they ended.
12. **A rejected refresh pauses the queue; it never clears it.** A `401` during sync leaves the outbox intact and asks the person to enroll again (§7.1). The access token is refreshed on app foreground rather than on a timer, and the client keeps at most one refresh in flight: five parallel `401`s must produce one refresh, not five, or the client revokes itself through rule 6. **Amended 1 December 2026:** two client obligations make that hold rather than hope. A refresh that gets no answer is retried with **the same token at once**, bounded by rule 6's 120 seconds — a later retry is not a retry but a reuse, and rule 6 revokes the session — and the rotated pair is written atomically, so a crash between two keystore writes cannot leave half a pair. And **no screen ends a session on a `401`**: the refresh is attempted first, only a refresh the server refuses ends it, and the client contract states that once (CLIENT_REQS 5.6) instead of leaving each screen's error table to decide. A 30-minute access token guarantees that those tables meet this daily.

**The shapes.** Enrollment creates a session, so D-055 makes it `201` with `Location`, and the body carries the two tokens — the only moment either is returned for that session.

```http
POST /v1/auth/enroll HTTP/1.1
Content-Type: application/json

{ "code": "K7M2-QX4B-9RTD", "deviceLabel": "Pixel 8 — Dee" }
```

```http
HTTP/1.1 201 Created
Location: /v1/auth/sessions/8a41c2d7-…
Content-Type: application/json
X-Request-Id: 0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a60
```

```json
{
  "session": {
    "id": "8a41c2d7-…",
    "deviceLabel": "Pixel 8 — Dee",
    "createdAt": "2026-11-24T09:12:00Z",
    "lastRefreshedAt": "2026-11-24T09:12:00Z",
    "current": true
  },
  "accessToken": "eyJhbGciOi…",
  "accessTokenExpiresAt": "2026-11-24T09:42:00Z",
  "refreshToken": "rt_9f2c7a1e5b…",
  "refreshTokenExpiresAt": "2027-05-23T09:12:00Z"
}
```

A refresh, then the same refresh replayed because the first answer was lost forty seconds earlier:

```http
POST /v1/auth/refresh HTTP/1.1
Content-Type: application/json

{ "refreshToken": "rt_9f2c7a1e5b…" }
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "accessToken": "eyJhbGciOi…",
  "accessTokenExpiresAt": "2026-11-24T10:12:00Z",
  "refreshToken": "rt_4b8d0f6a2c…",
  "refreshTokenExpiresAt": "2027-05-23T09:12:00Z"
}
```

```http
HTTP/1.1 200 OK
Idempotency-Replay: true
Content-Type: application/json
```

```json
{
  "accessToken": "eyJhbGciOi…",
  "accessTokenExpiresAt": "2026-11-24T10:12:00Z",
  "refreshToken": "rt_4b8d0f6a2c…",
  "refreshTokenExpiresAt": "2027-05-23T09:12:00Z"
}
```

Ending a session — signing out is the same call:

```http
DELETE /v1/auth/sessions/8a41c2d7-… HTTP/1.1
Authorization: Bearer eyJhbGciOi…

HTTP/1.1 204 No Content
```

The session table (a sketch; the schema is §15.12 item 28):

```sql
sessions (
  id                uuid primary key,
  user_id           uuid not null,
  refresh_hash      bytea not null,   -- sha256 of the current refresh token
  previous_hash     bytea,            -- sha256 of the spent one, grace window only
  previous_issued   jsonb,            -- the pair it produced, returned on replay
  created_at        timestamptz not null,
  last_refreshed_at timestamptz not null,  -- the idle clock
  rotated_at        timestamptz,
  revoked_at        timestamptz,
  device_label      text
)
```

There is no `access_hash`: the access token is a stateless JWT and the `sid` lookup is the check that matters. Revoked rows are tombstoned (`revoked_at`), never deleted, so a presentation of an old token is a recordable event rather than an absent row.

| Option | Dee on the bus | What it costs |
|---|---|---|
| **Bearer access token, rotating refresh, 120-second replay grace, `sid` checked per request (recommended)** | The retry is answered from the stored pair; the queue drains; nobody is signed out by a tunnel | One extra session lookup per request, a stored pair for two minutes, and a client rule about single-flight refreshes |
| A long-lived access token (say 30 days), no refresh at all | Nothing to refresh, so nothing to lose | A stolen token is a 30-day credential nobody can shorten; revocation waits for expiry; roles in the token or a lookup on every call either way |
| A short access token and a non-rotating refresh token | The retry works | A stolen refresh token stays valid for its whole lifetime and theft is invisible — no reuse to detect |
| Cookie session, as a browser would have it | Same as recommended | Needs CSRF tokens, `SameSite` reasoning, an origin allowlist and a CORS contract — for a client that does not exist |
| Access token only, re-enrollment on expiry | No refresh surface at all | A volunteer has to reach a coordinator for a code mid-shift, on a phone, in a basement; the queue stalls until they do |

**Deferred: multi-factor authentication.** No second factor and no recovery codes in the MVP. **Amended 28 November 2026 (D-078, §16.45):** an enrollment grant is the whole credential, and the mitigations that remain are its 48-hour life and attempt cap, D-053's per-address bucket applied at enrollment, rule 8's uniform answer, rule 7's `sid` check on every request, and rule 9's device list. There is no enrollment flow left to defer beyond §16.45's. Passkeys and TOTP are additive later; neither changes the session model above, because both would end in the same session.

**Accepted costs.**

- Every authenticated request costs one indexed session lookup, so authentication is two checks rather than one. Rule 7 is the reason, and it is the price of revocation that lands immediately.
- No in-process cache of session validity in the MVP: a cache would reintroduce exactly the revocation delay rule 7 removes.
- A 30-minute access token means a device that stays open all day refreshes roughly a few dozen times a day, each a small request on a phone radio that is already awake.
- A 90-day idle window leaves an unattended, unlocked phone signed in for months if nobody ends the session, so the device lock is doing real work rather than a decorative one.
- Retention of `previous_hash` and `previous_issued` for 120 seconds means a live refresh token exists in a second column for two minutes, and therefore that the pair is encrypted at rest or the column is treated as a secret.
- Sending no CORS headers means a future web client cannot be bolted on without a decision — and someone will try to bolt it on.
- The absolute limit forces a re-enrollment when it is reached; at 400 days (§16.45) that is close to a phone's working life rather than twice a year, but the moment is still the server's choosing rather than the person's.

**Rejected alternatives.** Cookie sessions with CSRF tokens (no browser client to protect, so the machinery would defend nothing), a non-rotating refresh token (theft is silent and permanent), rotation with no replay grace (a lost response logs the volunteer out, which is the tunnel test above), access-token expiry as the only revocation control (a 30-minute window for a lost phone), roles and grants baked into the access token (authorization would lag a revocation by up to 30 minutes, contradicting §4.5), a separate `POST /v1/auth/sign-out` (a second name for `DELETE` on the same row), and a token in the query string (it lands in logs and browser history).

**Left open.** Whether 30/180/400 are contract or configuration once the contract is drafted (configuration with documented defaults here); whether "sign out everywhere" is a route of its own or a client loop over the list; whether the session list should carry a coarse last-seen address so a person can recognise a device; whether `previous_issued` is encrypted at rest or stored as a hash plus a re-derivation (it cannot be re-derived — it holds a live token for 120 seconds, so encryption is the answer and the key management belongs to deployment); whether refresh should also be attempted on a background sync trigger as well as on foreground; MFA and passkeys; and the credential route itself, which §16.45 decides. **Amended 28 November 2026 (D-078, §16.45):** the credential route is closed, and so is the first clause, now settled at 30/180/400.

**Boundary with §3.1.** Nothing above says whether the credential is a password, a one-time code or an external provider. **Resolved 28 November 2026 (D-078, §16.45):** it is none of them. The credential is an administrator-issued enrollment grant redeemed once per device, so the example below shows an enrollment rather than a sign-in, rules 1–9 and 11–12 are unchanged, and rule 10 has nothing left to act on.

**Resolves:** backlog item B14 (§17). It closes §16.20's open note on `429` versus `401` at enrollment, gives every business route in §16 its authentication requirement, and makes the client's session behaviour — foreground refresh, single-flight, a queue that survives `401` — part of the contract rather than an implementation detail. It constrains the authentication section of the contract draft (§15.12 items 26, 29) and the sync design (§15.12 item 30): a sync that meets an ended session pauses, it does not fail the queued records.

## 16.24 How old an entry may be, and how far ahead

**Confirmed decision (D-057) — 24 November 2026.**

D-046 fixed the shape of an entry's length and deferred the rest of the date question: "how far back an entry may be dated or submitted". D-042 had meanwhile said that eligibility is judged **by date, not by arrival** — an entry whose work falls before an archival instant stays valid "however late it is submitted or synced" — and §§5.5 and 15.3.7 already allow historical work to be submitted after a volunteer's assignment ends. Read together, those statements amount to "no limit", but the record never said so as a decision, so the contract had no answer and every implementer was free to invent a number.

**The case this protects.** One autumn at the Saturday Pantry, three entries:

- Dee worked a shift on **8 March** and wrote it on the kitchen tally sheet. She finds the sheet on **2 August** and enters it: 147 days late, real work, for a project that ran, during her assignment.
- Tom's phone sat in a drawer through September. On **2 October** it syncs four entries dated in July and August.
- Marcus, who has volunteered since 2019, types his **14 November** shift with the year field still on last year. The entry says **14 November 2025**: 365 days late and entirely fictitious.

A 90-day window refuses Dee and Tom and accepts Marcus. A 12-month window accepts all three — the fabricated one at 364 days, by a single day. The honest late entry and the wrong one are both simply *old*, so age does not discriminate between them. What does is whether the person was eligible for that date, and whether a person ever looks at the two dates together.

**The decision in one line: there is no maximum age. The past is bounded by eligibility, and the future is bounded by the clock.**

**Rules.**

1. **No limit on how old the work is.** An entry dated three years ago is accepted if it is otherwise valid. Nothing in the API refuses an entry for its date alone.
2. **No limit on how late it is submitted.** The queue may drain whenever it drains. This keeps D-042's "however late", keeps §5.5's historical work meaningful, and keeps §7.1's promise whole: a queued entry is never refused for having waited.
3. **Eligibility is the past bound.** The work date must fall inside a period when the volunteer held an assignment on that project — an active one, or an ended one under §5.5 — and must not fall inside an archived interval (D-042, D-043). A date the volunteer was never eligible for is refused however recent it is. This is the guard a day-count was trying to be, and it already exists; this decision names it.
4. **The future is bounded at five minutes.** `startedAt` and `endedAt` may be at most five minutes ahead of the server clock. A shift whose end is three minutes ahead is accepted, and its `durationSeconds` includes those three minutes: refusing a volunteer who submits the instant they stop costs more than three minutes of recorded time. Beyond five minutes, the field fails validation as `DATE_IN_FUTURE`.
5. **A duration-only work date may be one day ahead of today** in the organisation's time zone, because a device in a later zone is genuinely on the next calendar day. This covers the ordinary travel case; a device two calendar days ahead (the extreme of UTC−12 to UTC+14) is refused and the volunteer corrects the date by a day.
6. **Ineligibility has its own code: `409 DATE_NOT_ELIGIBLE`.** A client must be able to tell "refresh and try again" (`VERSION_MISMATCH`) from "this date will never be accepted", or a sync client retries an eligibility refusal forever. The refusal D-042 already makes for an archived gap uses the same code, so one name covers both.
7. **Lateness is visible, not flagged.** `submittedAt`, `startedAt` and `workDate` all appear in every representation (D-055), so any client, report or reviewer computes the gap. There is no stored `backdated` boolean: it is derivable from two fields that already exist, and a stored copy can disagree with them.
8. **Project-less entries have no assignment to check**, so nothing bounds their past either — and they are administrator-only (D-051), which is where their review already happens. They are subject to rules 4 and 5 like any other entry.
9. **Moving a date is subject to the same rules.** Editing `startedAt` backwards, or changing a work date, is validated exactly as a create is; an edit that would move an entry into an archived interval is refused with the same `DATE_NOT_ELIGIBLE`.

**The shapes.**

Dee's August submission of March work is an ordinary `201`:

```http
POST /v1/time-entries HTTP/1.1
Content-Type: application/json

{ "id": "6f1c9a3e-…", "activityId": "b7d2…",
  "startedAt": "2026-03-08T13:00:00Z", "endedAt": "2026-03-08T16:30:00Z" }
```

```json
{
  "id": "6f1c9a3e-…",
  "version": 1,
  "startedAt": "2026-03-08T13:00:00Z",
  "endedAt": "2026-03-08T16:30:00Z",
  "workDate": "2026-03-08",
  "durationSeconds": 12600,
  "submittedAt": "2026-08-02T10:14:00Z",
  "approvalStatus": "pending",
  "createdAt": "2026-08-02T10:14:00Z"
}
```

Nothing is flagged. The coordinator sees `submittedAt` and `startedAt` together, 147 days apart, and that is the whole control.

A clock that is further ahead than five minutes:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "One or more fields are invalid.",
    "requestId": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a61",
    "details": {
      "errors": [
        { "path": "startedAt", "code": "DATE_IN_FUTURE",
          "message": "startedAt is more than five minutes ahead of the server clock." }
      ]
    }
  }
}
```

A date the volunteer was never eligible for:

```http
HTTP/1.1 409 Conflict
Content-Type: application/json
```

```json
{
  "error": {
    "code": "DATE_NOT_ELIGIBLE",
    "message": "This date is not covered by an assignment on that project.",
    "requestId": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a62",
    "details": { "workDate": "2026-02-14" }
  }
}
```

| Option | Dee's 147-day-old shift | What it costs |
|---|---|---|
| **No age limit; eligibility bounds the past and five minutes bounds the future (recommended)** | Accepted, as it should be | A mis-typed year from a long-standing volunteer is accepted too, and only review catches it; a stale device can add a multi-year backlog to a queue in one sync |
| A fixed 90-day window, refused beyond it | Refused — real hours discarded | Breaks the drawer phone and the seasonal volunteer, and contradicts "however late" |
| A fixed 12-month window | Accepted | Accepts the wrong year at 364 days, and the boundary is arbitrary in both directions |
| Late work always goes to approval once the gap exceeds 30 days | Accepted, held for review | Separates the two cases by machine, at the price of an entry waiting on a coordinator even where the organisation approves nothing |
| No future tolerance at all | Unaffected | A phone four minutes fast cannot submit the shift it just finished |

**Accepted costs.**

- A wrong year is accepted, and only a person catches it. The server can say the date was eligible; it cannot say the work happened.
- There is no "too old" code for a client to pre-validate, because there is no "too old".
- A coordinator's queue can jump by forty rows when a stale phone finally syncs, all with old dates and none of them wrong.
- An entry submitted in August against March work is judged by August's approval policy (D-045), so switching approval off in July auto-accepts March's backlog. The honest fix for that is the runner-up option, not a date window.
- A traveller two calendar days ahead of the organisation's zone must correct a work date by a day.
- `DATE_NOT_ELIGIBLE` joins `CONFLICT` and `VERSION_MISMATCH` at `409`, so clients that branch on status alone treat an eligibility refusal as retryable; the code is the contract, as D-039 requires.

**Rejected alternatives.** Any fixed day-count (simultaneously too short for the person who found a note and too long for the person who mis-typed a year, and every complaint moves the number rather than the rule); a reporting-period lock (needs a closed-period concept the record does not have — that belongs to B9 if reports ever need one); refusing late submission outright (discards eligible work the offline design exists to preserve); a stored `backdated` flag (a third copy of a derivable fact); `403` for ineligibility (reads as a permission problem, so a client asks for a grant instead of fixing the date); and refusing any future instant at all (rejects the volunteer who taps submit as they walk out, for the sake of a clock they did not set).

**Left open.** Whether an organisation-level maximum age should exist later as configuration (additive, and I would keep it out of the contract); whether five minutes is the right clock tolerance and whether it should instead be derived from the device's reported clock offset; whether a report should surface submission lag as a column rather than an entry flag (B9); whether `DATE_NOT_ELIGIBLE` should carry the assignment period in `details` so a volunteer sees why; and whether the one-day work-date tolerance is worth widening for deployed organisations whose volunteers cross the date line.

**Resolves:** backlog item B16 (§17), the last contract-blocking item in that list. It gives §16.9's archived-gap refusal the code it never named, fixes the date rules that §16.13 deferred, and constrains B9 (totals count entries by work date however late they arrive, not by submission date) and the per-endpoint code inventory in §15.12 item 29.

## 16.25 The entry's state: one submission, one decision

**Confirmed decision (D-058) — 24 November 2026.**

§15.8.6 confirmed that lifecycle status, approval status and conflict status are independent and must not be collapsed into one field, but it finalized none of their values. §15.5.3 listed "four entry states" — Draft, Pending approval, Approved, Rejected — which mixes the first two axes. D-044 then removed the first of them: a draft never reaches the server, so every server-side entry is submitted from the moment it exists. And D-044's own text let coordinators "approve, reject, or **return** entries", a third act that the record never defined. The submit, approve and reject routes therefore had a vocabulary and no grammar.

**The case this protects.** Nadia's Monday dashboard, approval switched on, Dee's fourteen Saturday entries in the queue:

- Nadia approves thirteen in a row and taps the fourteenth twice, because the list re-orders as she works. The second tap must not write a second decision, or the audit says she approved the same entry on two dates.
- The fourteenth is a duplicate of an entry Dee already submitted, so Nadia rejects it with a reason. Dee must see that reason, correct it and send it back — and the correction must not escape review because the organisation switched approval **off** on Thursday.
- Marcus opens the same entry on Wednesday from a list loaded Monday and taps Approve. His copy carries `version: 3`; the entry is at `version: 5` and already rejected. He must be told to refresh — not told nothing, and not shown a green tick.
- A fourth entry was submitted on Sunday, while approval was off. Nobody has checked it and nobody ever will. A report that calls it "approved" claims a review that never happened.

**Decision in one line: one approval status, fixed at submission and changed only by a decision or a resubmission; no lifecycle field at all — deletion is a timestamp beside it, not a fifth value (§16.30, D-063).**

**Rules.**

1. **`approvalStatus` is the entry's only status field.** There is no `status` axis and no lifecycle enum. Every server-side entry is submitted by definition (D-044) and `submittedAt` says when, so a `status` field would carry one value forever. This supersedes §15.8.6's first filter in part; its principle — that approval is never merged with lifecycle or conflict — is untouched.
2. **Four values, each set at submission or by a decision:**

   | Value | Meaning | Set by |
   |---|---|---|
   | `pending` | Approval was required when it was submitted and nobody has decided | the submission |
   | `approved` | A person with authority accepted it | that person's decision |
   | `rejected` | A person with authority refused it | that person's decision |
   | `not_required` | No approval was required when it was submitted; nobody will review it | the submission |

   `not_required` is the value §15.8.6 has been naming as "not requiring approval" all along. Reusing `approved` with an empty `reviewedBy` would overload one word with two meanings and make "how many hours did a person actually check?" unanswerable.

3. **The transition table.** Route shapes belong to §15.12 item 29; the states and guards are this decision's.

   | From | Act | To | Who may | Writes |
   |---|---|---|---|---|
   | — | submit (create) | `pending` or `not_required`, by the policy in force at submission (D-045) | the entry's owner only (D-044) | `submittedAt`, `version: 1` |
   | `pending` | approve | `approved` | a coordinator granted on that project, or an administrator; an owner may not approve their own entry unless they are an administrator (D-051) | `approvedAt`, `reviewedBy`, `rejectionReason: null` |
   | `pending` | reject | `rejected` | same as approve | `rejectedAt`, `reviewedBy`, optional `rejectionReason` |
   | `rejected` | correct and resubmit | `pending` | the entry's owner only | clears `approvedAt`, `rejectedAt` and `reviewedBy`; keeps `rejectionReason`; new `submittedAt` |
   | `approved` | edit | `approved`, or `pending` if the edit is material | any editor (§15.5.2) | `version`; a material edit clears `approvedAt` and `reviewedBy` and returns the entry to the queue (D-059, §16.26) |
   | `not_required` | edit | `not_required` | any editor (§15.5.2) | `version` only |
   | any | delete | *unchanged* — `deletedAt` is set and the status is not touched | the author, the project's coordinator while the organisation's `coordinatorsMayEditOrDeleteEntries` setting is on, or an administrator (D-063, §16.32) | `deletedAt`, `deletedBy`, `deleteReason`; no restore exists (§16.30) |

4. **Approval status is fixed at submission and changes only through a
decision, a resubmission, or a material edit to an approved entry.** No
policy change or timeout moves it (D-045); the material edit is D-059's
(§16.26).
5. **A resubmission returns to `pending`, judged by the policy that governed the original submission.** This is D-045's "anything already submitted keeps the handling it entered" applied to a correction: otherwise a rejected entry escapes review by waiting for approval to be switched off.
6. **`returned` is not a state.** It is rejection with a reason — a rejected entry is editable and resubmittable, which is everything "return" was being asked to mean. D-044's sentence is amended to "approve or reject".
7. **A rejection reason is optional**, mirroring §15.3.5's confirmed rule for assignment requests, and travels into the volunteer's notification when supplied. It survives a resubmission so the volunteer can still see why the entry came back, and clears when the entry is approved.
8. **The row shows the current decision; the audit trail shows the history.** `reviewedBy` and the decision timestamps describe the latest act, never a list. Prior decisions belong to B11's audit rows, which §15.3.6 already requires.
9. **An impossible transition is its own `409`: `INVALID_TRANSITION`**, with `details: { "from", "to", "allowedFrom": [...] }`. It is distinguishable from `VERSION_MISMATCH` (refresh and retry) and from `CONFLICT` (something else is in the way). Without it, a client that branches on status alone retries a decision that can never succeed.
10. **Version is checked before state.** A stale copy gets `409 VERSION_MISMATCH` with D-049's `current` resource, not an `INVALID_TRANSITION` about a state it never saw.
11. **Repeating a decision that is already true is `200` with the current state and no write** (D-055's idempotency by outcome). Approving an approved entry does not overwrite `reviewedBy` and does not add an audit row.
12. **Deletion is a timestamp, not a fifth value.** `deletedAt`, `deletedBy` and a required `deleteReason` are set by the delete route and cleared by nothing in the MVP (§16.30, D-063). `approvalStatus` is untouched: a deleted entry keeps the value it had, which is why a queue or a report can exclude it without asking what state it is in, and why the four values above stay four.
13. **Conflict status stays independent.** An overlap flag is not an approval state and resolving one does not approve hours (§15.8.6); it has no status values to fix, being a flag derived on read (§16.29, D-062).

**The shapes.**

A rejection with a reason:

```http
POST /v1/time-entries/6f1c9a3e-…/rejection HTTP/1.1
Authorization: Bearer eyJhbGciOi…
Content-Type: application/json

{ "version": 4, "reason": "This is the same shift as entry 2b7d…, submitted separately. Please keep one." }
```

```json
{
  "id": "6f1c9a3e-…",
  "version": 5,
  "approvalStatus": "rejected",
  "submittedAt": "2026-11-21T18:02:00Z",
  "rejectedAt": "2026-11-23T09:41:00Z",
  "reviewedBy": "77bd…",
  "rejectionReason": "This is the same shift as entry 2b7d…, submitted separately. Please keep one.",
  "updatedAt": "2026-11-23T09:41:00Z"
}
```

A decision the entry's state does not allow:

```http
HTTP/1.1 409 Conflict
Content-Type: application/json
```

```json
{
  "error": {
    "code": "INVALID_TRANSITION",
    "message": "A rejected entry cannot be approved. It must be resubmitted first.",
    "requestId": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a63",
    "details": { "from": "rejected", "to": "approved", "allowedFrom": ["pending"] }
  }
}
```

A correction that goes back into the queue, keeping the reason the volunteer is answering:

```json
{
  "id": "6f1c9a3e-…",
  "version": 6,
  "approvalStatus": "pending",
  "submittedAt": "2026-11-24T07:10:00Z",
  "approvedAt": null,
  "rejectedAt": null,
  "reviewedBy": null,
  "rejectionReason": "This is the same shift as entry 2b7d…, submitted separately. Please keep one."
}
```

| Option | Nadia's double tap | What it costs |
|---|---|---|
| **One approval axis with four values and a fixed transition table (recommended)** | Second tap returns `200` and writes nothing | Deletion arrives later as a timestamp beside this axis (§16.30, D-063), not as a fifth value |
| Three values, with `not_required` recorded as `approved` | Same | "Approved" stops meaning a person approved, and reports cannot separate checked hours from unchecked |
| A single combined `status` enum (submitted/pending/approved/rejected/deleted) | Same | Contradicts §15.8.6's confirmed separation, and every filter combination becomes a matrix of values |
| `returned` as a state distinct from `rejected` | Same | Two words for one transition; two identical-looking queues, and "may I edit this?" with two answers |
| No `INVALID_TRANSITION`, reuse `CONFLICT` | Same | A sync client cannot tell a decision that will never work from a transient conflict, so it retries forever |

**Accepted costs.**

- ~~Nothing in the MVP can say whether an entry is voided, because voiding does not exist; when item 20 adds `voidedAt`, its filter will be boolean where the other two are enum-valued.~~ **Answered 25 November 2026 (§16.30, D-063):** deletion is `deletedAt` beside this axis and filtered as a boolean — four statuses and one timestamp, never five statuses.
- `pending` can persist for an entry whose organisation no longer requires approval, because D-045 refuses to retro-apply policy.
- A volunteer can be blocked waiting for a coordinator even after approval is switched off — the price of rule 5.
- `rejectionReason` outliving the rejection makes a field whose meaning depends on `approvalStatus`.
- Version-before-state is easy to implement the other way round and will be got wrong once, with a confusing error as a result.
- Any material-change reapproval extends this table rather than slots into it, which is what item 2 settled (D-059, §16.26).

**Rejected alternatives.** A `status` axis carrying only `submitted` (a field that never changes value); a server-side `draft` state (D-044 removed it, and it would let the server hold hours nobody claimed); deriving `approvalStatus` from `approvedAt`/`reviewedBy` nulls (four states from three nullable columns is a matrix of illegal combinations); storing decisions only as audit events and computing status on read (correct history, but every list query pays for it and §15.8.6's filter becomes a join); letting any edit re-open approval (that is item 2's question, decided here by accident); and rejecting without a reason (nothing for the volunteer to correct toward).

**Left open.** ~~Whether item 20's voiding ships at all~~ (decided 25 November 2026, §16.30, D-063: it ships as deletion); whether a rejected entry should have a deadline before it is treated as abandoned; whether an administrator's self-approval needs a second reviewer when one exists (D-051 leaves it as visibility only); whether the decision notification is B10's work or this item's (B10 owns delivery, this decision owns the fact); and §15.12 item 2's material-change transition, which is now enabled by
D-059 (§16.26).

**Resolves:** §15.12 item 1. It supersedes §15.8.6's lifecycle filter in part, re-scoped §15.12 item 20 around a deletion timestamp, since decided (§16.30, D-063), amends D-044's wording, gives §16.12 the resubmission rule, and constrains B9 (hours reported from `approved` and `not_required` entries are not the same claim) and B11 (every decision is an audit row, even the ones the row no longer shows).

## 16.26 What counts as a material edit, and what reapproval does

**Confirmed decision (D-059) — 24 November 2026.**

§15.5.4 left four questions open when it recorded that an approved entry may be edited: which changes are material, whether a material edit demotes the entry immediately or leaves it approved while reapproval is pending, what repeated edits do, and how concurrent edits are detected — the last
of which was §15.12 item 6's, settled in §16.28 (D-061). §6.6 had already confirmed the direction — "material changes to approved entries that affect hours or substantive details should trigger reapproval when the policy requires it; prior approval should remain in audit history" — and D-058 reserved the `approved` → `pending` transition for this item. Nothing defined "material", so the direction could not be implemented.

**The case this protects.** Nadia approved Dee's Saturday shift on 12 November: 13:00–16:30, four hours, at the pantry.

- On 20 November Dee notices she logged the end as 15:30 and corrects it to 16:30. If that leaves the entry `approved`, an hour nobody reviewed has entered the approved total, and the month's report presents it as checked.
- The same day she fixes "pantrey" in her notes. If that also demands reapproval, Nadia's queue fills with entries claiming exactly the hours she already approved, and reviewers learn to approve without reading.
- Tom's entry was submitted on Sunday while approval was off, so it is `not_required`. On Tuesday he corrects which project it belongs to. If that re-opens approval, D-045's "keeps the handling it entered" has been reversed by the back door: a policy applied to a submission it never governed.
- Dee corrects the end time twice in ten minutes before Nadia looks. Nadia's screen shows version 6; the entry is at version 8. Her tap must fail as stale rather than approve a version she is no longer reading.

**Decision in one line: materiality is a property of the fields changed, and an edit never changes which approval handling an entry is under — only whether the review it already had is still valid.**

**What counts as material.** An edit is **material** if it changes what the entry claims: the hours or the category.

| Field | Material? | Why |
|---|---|---|
| `startedAt`, `endedAt`, `workDate`, duration | **Yes** | These are the hours; a change here changes the claim |
| `activityId` | **Yes** | Which programme the hours are for; moving an entry to another activity moves its project, so it changes who may review and what is reported. `projectId` is derived and cannot be set on its own (§16.37 answer 5) |
| `description` (project-less entries) | **Yes** | On a project-less entry this *is* the substance being approved; there is nothing else to review |
| `notes` | **No** | A note does not change the claim; making it material teaches reviewers to rubber-stamp |
| `durationSeconds`, `updatedAt`, `version` | not applicable | Server-computed (D-046, D-055) |

**Rules.**

1. **A material edit to an `approved` entry returns it to `pending` immediately** — not "approved with reapproval pending". That intermediate state would let unverified hours count as approved hours, which is the one thing `approved` means.
2. **The transition clears the current decision, not the history.** `approvedAt` and `reviewedBy` become `null` (D-058 rule 8: the row shows the current decision), and the audit trail keeps both the approval and the edit, with the fields that changed.
3. **A material edit to a `pending` entry leaves it `pending`.** No second state and no queue re-entry: the reviewer sees a higher `version`, and a decision made against the version they were reading fails as `VERSION_MISMATCH` (D-049).
4. **An immaterial edit changes only `version` and `updatedAt`.** An approved entry with a corrected note stays `approved`.
5. **An edit never changes an entry's approval handling.** An entry that was `not_required` at submission stays `not_required` however materially it is edited, because D-045 fixes the handling at submission; only the policy in force at a *submission* decides whether approval applies.
6. **A rejected entry is edited and resubmitted**, as D-058 has it. There is no materiality question, because the entry is already outside approval.
7. **Materiality is computed on the server, by comparing the submitted fields with the stored row** — never declared by the client. A client-supplied `material: true` is a claim the caller makes about its own request, and a client that forgets it silently avoids review.
8. **An administrator's edit reopens approval like anyone else's.** D-051 lets an administrator approve their own entries, so the reviewer may be the editor; the audit still shows the two acts separately.
9. **An edit that would move the entry outside eligibility is refused before materiality matters** — `409 DATE_NOT_ELIGIBLE` (D-057), or `400` for an invalid duration (D-046).
10. **Materiality is classified per field when a field is added.** A new entry field must be assigned to the material set or the immaterial set in the decision that introduces it; the default is material, because an unclassified field that can change is safer reviewed than not.

**The shapes.**

A material correction: the end time moves by an hour, so the entry leaves the approved set.

```http
PATCH /v1/time-entries/6f1c9a3e-… HTTP/1.1
Authorization: Bearer eyJhbGciOi…
Content-Type: application/json

{ "version": 6, "endedAt": "2026-11-12T16:30:00Z" }
```

```json
{
  "id": "6f1c9a3e-…",
  "version": 7,
  "startedAt": "2026-11-12T13:00:00Z",
  "endedAt": "2026-11-12T16:30:00Z",
  "durationSeconds": 12600,
  "approvalStatus": "pending",
  "approvedAt": null,
  "reviewedBy": null,
  "updatedAt": "2026-11-20T18:04:00Z"
}
```

The same entry with only its notes corrected returns `200` with `"approvalStatus": "approved"`, `"reviewedBy": "77bd…"`, `"approvedAt": "2026-11-13T08:20:00Z"` and `"version": 7`.

| Option | Dee's hour correction | What it costs |
|---|---|---|
| **Field-class materiality, immediate return to `pending`, handling fixed at submission (recommended)** | Re-enters the queue; the hour is never counted as approved | Every material edit costs an approver another look; a `not_required` entry can change a great deal and never be reviewed |
| Any edit is material | Re-enters | Note typos generate approval work, and reviewers stop reading |
| An approved entry stays approved however it is edited | Does not re-enter | Unreviewed hours are reported as approved; §6.6's confirmed direction is reversed |
| Re-evaluate the current policy on a material edit | Re-enters even for `not_required` entries | Reverses D-045's handling rule and lets a policy change catch submissions made before it |
| A separate `reapproval_pending` status | Re-enters a second queue | A second word for one queue, a fifth value in every filter, and reports that must sum two states |

**Accepted costs.**

- A `not_required` entry can have its project and hours changed repeatedly and never be reviewed — the deliberate consequence of D-045.
- A note-only correction to an approved entry is invisible to a reviewer outside the audit trail, so a note can be rewritten under an approval.
- Every material edit is a new approval job, and a volunteer who habitually corrects their end time keeps their coordinator busy.
- The row loses `approvedAt` on reopening, so "when was this first approved?" is answered only by the audit trail (B11).
- Materiality is server-computed from a field list, so any new entry field must be classified when it is added or the default decides it silently.
- A materiality rule about *fields* cannot tell a one-second rounding correction from an hour's change; both reopen review.

**Rejected alternatives.** A client-declared `material` flag (an unchecked client controls its own review); "anything except `notes` is material" written as a deny-list (new fields default to material by accident, and a future convenience field forces reapproval for nothing); keeping `approved` while reapproval is pending (unverified hours reported as approved); re-running the submission policy on an edit (contradicts D-045); requiring a fresh submission rather than an edit (throws away the record's identity and its audit chain, and D-049's version guard exists so that an edit can be attributed).

**Left open.** Whether a note should be material on a project-less entry, where the description carries the substance and the note may too; whether a material edit made by the approver in the same session should reopen at all; whether the reapproval request needs its own timestamp rather than relying on `updatedAt`; and whether a client should warn the owner before an edit sends an
approved entry back to the queue. What a reviewer sees when the version they
opened is not the version they decide is now §16.28's (D-061).

**Resolves:** §15.12 item 2, and with it §13's reapproval item. It implements §6.6's confirmed direction, enables the `approved` → `pending` transition D-058 reserved, and constrains B9 (approved hours and `not_required` hours are different claims) and B11 (the edit and the approval are separate audit rows, both retained).

## 16.27 A refused submission is preserved on the device, never in the database

**Confirmed decision (D-060) — 25 November 2026.**

§5.8, §7.5 and §10.5 each end with the same instruction, and none of them says how: an out-of-period, unauthorized or conflicting submission must be "preserved rather than silently discarded". D-044 had already removed the obvious server-side home for it — there are no drafts on the server — and D-058 removed the second one by refusing a lifecycle status, so a failed submission has nowhere to be stored even if the server wanted to keep it. §10.5's example named a code, `PROJECT_ASSIGNMENT_ENDED`, that D-057 replaced with `DATE_NOT_ELIGIBLE`, and its open note still asked whether an out-of-period submission becomes a rejected entry, a conflict or a separate review item.

**The case this protects.** Dee is at the pantry on Saturday 12 November with no signal, and queues three submissions — 12 November, 19 November and 26 November — before she leaves. Her assignment actually ended on 25 October: the coordinator took her off the project when the Saturday rota changed, and her phone still has the old project in its cached list.

- The first two arrive on Monday and are refused `409 DATE_NOT_ELIGIBLE`. If the app keeps only the last error for the queue, she sees one message a week later with no idea which work it was about.
- The third is refused `429` while the queue drains, then succeeds on retry. Nothing was wrong with it, so nothing should be thrown away — but a client that treats every non-`2xx` as "invalid" deletes four hours of real work.
- She corrects the dates on the first two and resends them against her current project. Those are the same records, with the same client-generated ids (D-049), and they are accepted. The earlier attempt was never a server record; it was a device state she has now moved out of.
- Tom's entry overlaps Nadia's own. That is a conflict, not a refusal (D-047), and it is accepted and stored. If overlap were a refusal, the volunteer would lose the work rather than see the flag.

**Decision in one line: three outcomes, only one of which leaves a record on the server; preservation is a client obligation with a visible blocked state, and the server never stores a refusal.**

**The three outcomes.**

| Outcome | Statuses | What the server does | What the client must do |
|---|---|---|---|
| **Accepted** | `201`, or `200` for a replay (`Idempotency-Replay`, D-055) | Validates, stores, returns the resource | Replace the queued item with the stored one and clear the queue entry |
| **Refused, correctable** | `400`, `403`, `404`, `409` | Writes nothing and stores nothing | Keep the item, mark it **blocked**, show `code`, `message` and `requestId`, and wait for a human edit |
| **Refused, retryable** | `429`, `5xx`, no response at all | May or may not have written; on `429` nothing was written | Keep the item **queued** and retry with backoff, sending the same `id` |

A `401` belongs to neither class: it is a dead access token, which D-056's refresh path handles and then retries, and if the refresh also fails the item stays queued while the volunteer signs in again.

**Rules.**

1. **A refusal stores nothing.** No entry, no `rejected_submissions` table, no audit row, no notification, and no line in any list. The response is D-039's envelope and nothing else.
2. **Preservation is the client's job, and it is mandatory.** A refused submission stays on the device until the volunteer either corrects it into an accepted submission or discards it deliberately. Discarding is a device action, exactly as discarding a draft is (D-044).
3. **A blocked item is visible, not silent.** The device shows it as unsent work with the server's `code`, `message` and `X-Request-Id`, so a support question has a request to look up (D-053). A queue that silently retries or silently drops fails this rule equally.
4. **Correctable and retryable are different states with different remedies.** A `409` must not be retried unchanged — D-057 says an ineligible date "will never be accepted" — while a `429` must be. A client that treats them alike either hammers the server or discards good work.
5. **A refusal is terminal for the request, not for the record.** The volunteer corrects the blocked item and submits it again, reusing the same client-generated `id` because it is the same entry; a genuinely different entry gets a new id. Nothing the volunteer typed is lost by the refusal itself.
6. **Overlap and conflict are never refusals.** A conflicting submission is accepted and stored with its conflict flag (§16.14, D-047), computed in the response like any read (§16.29, D-062). The volunteer's work is not refused because a coordinator might need to look at it.
7. **A refused edit leaves the stored row exactly as it was.** Where the refusal is `409 VERSION_MISMATCH`, the envelope's `current` copy (D-049) tells the client what the row now is; the client's local copy is stale and must be reconciled before it resends, not overwritten with its own older version.
8. **A resend of an accepted submission is a replay, not a refusal.** If the `id` already exists and the body matches, the response is `200` with `Idempotency-Replay` (D-055). A client whose first attempt timed out gets the record back instead of a "duplicate" error to interpret.
9. **No server-side deadline and no server-side cleanup.** Nothing expires a blocked item on the device and nothing on the server needs purging, because nothing was stored. Ageing a blocked item is device policy, as it is for drafts.
10. **Refusals are not evidence for anything.** They do not count toward approval queues, volunteer histories, totals or audit, and a coordinator cannot see that a volunteer tried and failed, because the deployment holds no such fact.

**The shapes.**

The refusal Dee's phone receives for the second submission:

```http
POST /v1/time-entries HTTP/1.1
Authorization: Bearer eyJhbGciOi…
Content-Type: application/json

{ "id": "0d5e2c71-…", "version": 0, "workDate": "2026-11-19", "startedAt": "2026-11-19T09:00:00Z", "endedAt": "2026-11-19T13:00:00Z", "projectId": "b21f…" }
```

```http
HTTP/1.1 409 Conflict
Content-Type: application/json
X-Request-Id: 018f3a6c-9d21-7c4b-8f0a-2b6c9e5d1a44

{
  "error": {
    "code": "DATE_NOT_ELIGIBLE",
    "message": "This work date is outside your assignment to this project.",
    "details": { "workDate": "2026-11-19", "assignmentEnd": "2026-10-25" }
  }
}
```

What the device keeps for it — a client-side record, not an API resource:

```json
{
  "localId": "q-0041",
  "state": "blocked",
  "body": { "id": "0d5e2c71-…", "workDate": "2026-11-19", "…": "…" },
  "attempts": 1,
  "lastRefusal": {
    "status": 409,
    "code": "DATE_NOT_ELIGIBLE",
    "message": "This work date is outside your assignment to this project.",
    "requestId": "018f3a6c-9d21-7c4b-8f0a-2b6c9e5d1a44",
    "at": "2026-11-16T08:12:31Z"
  }
}
```

The retryable case differs in one field and one instruction: `"state": "queued"`, a last outcome of `429` with `Retry-After: 30` (D-053), and the same body resent after that interval with no edit.

| Option | Dee's three queued submissions | What it costs |
|---|---|---|
| **A device-side blocked state, and nothing stored on the server (recommended)** | Two blocked with `409`, one retried after `429` and accepted; she corrects the two | The server cannot answer "did this volunteer try to submit?"; a lost device loses the blocked work, as it loses drafts |
| An `unaccepted` table holding refused submissions | All three stored, visible to her and to support | Reverses D-044 in part: the server again holds hours nobody claimed, and a validation refusal gains a lifecycle |
| Store refusals as `rejected` entries in her own history | All three appear as rejected | Conflates "a reviewer said no" with "the server could not accept this", and pollutes approval queues and totals |
| Respond `200` with a row flagged failed | As above | A success status for a failure, and every list must filter the flag out or show it |
| Drop the item on refusal and show a toast | Nothing kept | Exactly what §5.8, §7.5 and §10.5 forbid; her four hours are unrecoverable |

**Accepted costs.**

- A volunteer who loses their phone loses blocked work with it; there is no server-side copy to recover, the same accepted cost as drafts (D-044).
- Nobody at the organisation can see that a volunteer's submissions are being refused, so a wrong cached project goes unnoticed until the volunteer calls.
- The device is the only place a refusal's `code` and `requestId` survive, so support depends on the volunteer still having the app.
- Clients must distinguish correctable from retryable refusals and back off on `429`; a naive "retry everything" client will hammer the buckets D-053 defines.
- Blocked items can age indefinitely on a device with no server-side nudge and no deadline, and no route can list them.

**Rejected alternatives.** An `unaccepted_submissions` table (the only option that answers "what did they try to send?", but it puts hours the volunteer has not successfully claimed back into the database and needs its own retention, visibility and audit rules, superseding D-044 in part); treating every refusal as a `rejected` entry (one word for two different acts, and approval queues and totals would then need to exclude them); accepting first and validating later (stores invalid rows so they can be explained — the same table by another name); a `200` with `"stored": false` (a success code for a failure, and every client must still branch); silent retry with a fresh `id` per attempt (turns one submission into a duplicate, or into two entries when the first attempt actually succeeded).

**Left open.** Whether a permanently blocked submission should ever raise a notification to the volunteer or a coordinator (B10 owns delivery, and this decision deliberately records no fact to notify from); whether the device should show blocked items differently from unsubmitted drafts; whether a blocked item should survive sign-out on a shared device; and whether `details` should carry enough for a client to propose a
correction, such as the nearest eligible date, rather than only the reason.
What a stale edit does next is §16.28's (D-061).

**Resolves:** §15.12 item 5. It closes the open statements in §5.8, §7.5 and §10.5, replaces §10.5's illustrative `PROJECT_ASSIGNMENT_ENDED` with D-057's `DATE_NOT_ELIGIBLE`, and constrains §16.11 (a refused submission is a blocked draft, not a stored one), D-039 (no new status class and no new envelope) and B10 (there is no refusal event to deliver).

## 16.28 A stale edit is refused, shown what changed, and re-applied by hand

**Confirmed decision (D-061) — 25 November 2026.**

§15.12 item 6 asked two things in one sentence: how concurrent edits are
*detected* and how they are *reconciled*. D-049 settled detection — an
integer `version` compared inside the write, `409 VERSION_MISMATCH` carrying
`current` — and said plainly that it was leaving "the reconciliation
interface for a detected concurrent edit" to this item. Three later sections
repeated the debt: §15.5.4's "Still open", and the "Left open" lists of
§16.26 and §16.27, each ending with the same clause about what a reviewer
sees when the version they opened is not the version they decide. Until it is
settled the contract says only "the write failed", and the three answers a
client is likely to invent on its own — retry it, force it, or merge it — are
the three that lose work.

**The case this protects.** Saturday pantry, 08:15. Nadia keeps the approval
queue open on the office tablet, Tom has the same queue on his phone, and Dee
is at the door signing people in.

- Nadia opens Dee's Saturday entry at `version: 7` — four hours of food
  preparation — and is called away before she decides.
- At 08:17 Dee fixes a mis-set end time on her own phone. Her `PATCH` carries
  `version: 7` and is accepted as `version: 8`; the entry is now five hours.
- At 08:19 Tom approves from the copy he loaded at 08:12, `version: 6`. He
  must not get a green tick: he would be approving a number that no longer
  exists. He gets `409 VERSION_MISMATCH` with the current entry, which shows
  five hours still `pending`.
- At 08:24 Nadia taps Approve from her `version: 7` copy. Same answer, same
  body — and her screen can say "hours changed from 4:00 to 5:00 while you
  were away" without a second fetch, because `changedFields` names `hours`
  and `current` shows the value.
- Had either of them been able to force the write, Dee's correction would
  vanish and nobody would learn of it: the audit would record an approval of
  four hours against an entry that now says five.

**Decision in one line: one code for every stale write, carrying the current
entry and the names of the fields that moved; nothing retries, forces or
merges on its own, and a decision is taken again on what the reviewer can now
see rather than re-applied.**

**Rules.**

1. **One code, `409 VERSION_MISMATCH`, on every versioned route.** An edit, an
   approval, a rejection, an archive: the same code, the same envelope
   (D-039), the same `details` keys. There is no `ALREADY_DECIDED` and no
   per-route variant, because the fact is the same — the caller wrote against
   a version that is no longer current — and a client should not have to learn
   one fact once per route.
2. **`details` carries the current entry, not a description of it.**
   `currentVersion`, `updatedAt` and `current` as D-049 fixed them, where
   `current` is the entry in its full read shape: `approvalStatus`,
   `reviewedBy`, hours, `conflicts` — everything the person needs in order to
   decide again. "Someone else changed this" costs a round trip on the
   connection that has just failed.
3. **`changedFields` names what moved.** One key added to that same `details`
   object: an array of field names, the union of the fields the server changed
   in the versions after the one the caller sent — `["hours"]`,
   `["notes", "category"]`, `[]` when only server timestamps moved. It is
   computed from the field names recorded with each accepted mutation, the
   same record B11's audit trail will expose. Names only: no values, no
   per-version breakdown, no timestamps.
4. **It is a hint, and `current` is the authority.** `changedFields` may be
   absent — a retention window that dropped the intervening records, a
   resource whose history is not kept — and a client must render correctly
   without it. What a client must not do is read the list as permission to
   keep its own values for the fields it does not name: the entry is replaced
   wholesale from `current`, as §16.22 already requires.
5. **Nothing retries automatically.** Not the client's outbox, not a
   background sync, not the server. A stale write is the one case where the
   right action depends on what the other person did, and the client does not
   know that.
6. **No `force`.** No `force: true`, no `If-Match: *`, no "overwrite anyway".
   Deliberately replacing a newer version is an ordinary write sent at
   `current.version` after reading `current`: the same path as any edit, the
   other writer's value left in the audit trail, and no way to do it without
   having seen what is being overwritten.
7. **No locks.** No edit lease, no `423 Locked`, no "Nadia is editing this".
   An offline phone holds a draft for days, so a lock either expires before
   the write arrives or outlives the phone that took it; and the case locks
   exist for — two people in one entry at the same second — is the case the
   version check already catches, in one round trip and only when it happens.
8. **No field-level merge.** The version is entry-wide (D-049). Merging needs
   a winner rule per field, and the right rule differs: two notes can be
   joined, two durations cannot.
9. **A decision is taken again, not re-applied.** When an approval or a
   rejection collides, the client shows `current` and asks the reviewer to
   decide on it; it must not offer "re-apply my approval". Re-sending the
   decision would approve hours the reviewer never read, which is the act
   D-058 says a person performs. Where `current.approvalStatus` is already
   decided, the reviewer sees who decided and when, and their tap is refused
   as stale — the repeat that returns `200` and writes nothing is the one made
   at the *current* version, not the one made against an old copy.
10. **A collision is settled before anything else is judged.** The version
    check runs before the eligibility and state checks (D-058), so a stale
    body gets `VERSION_MISMATCH` even where the same body would also be an
    `INVALID_TRANSITION` or a `DATE_NOT_ELIGIBLE`. The person reads the
    current entry first; the next attempt is judged on its own merits, one
    reason at a time.
11. **The stale copy is never silently discarded.** For an offline queue this
    is D-060's blocked state: what the volunteer typed stays on the device
    until they re-apply it or deliberately discard it (§16.27).

**The shapes.** Nadia's approve at 08:24, and the answer:

```http
POST /v1/time-entries/6f1c9a3e-…/approval HTTP/1.1
Authorization: Bearer eyJhbGciOi…
Content-Type: application/json

{ "version": 7 }
```

```http
HTTP/1.1 409 Conflict
Content-Type: application/json
X-Request-Id: 018f3b02-77d4-7a10-9c31-4e8b2d6f0a17

{
  "error": {
    "code": "VERSION_MISMATCH",
    "message": "This entry changed while you were reading it.",
    "requestId": "018f3b02-77d4-7a10-9c31-4e8b2d6f0a17",
    "details": {
      "currentVersion": 8,
      "updatedAt": "2026-11-21T08:17:04Z",
      "changedFields": ["hours"],
      "current": {
        "id": "6f1c9a3e-…",
        "version": 8,
        "approvalStatus": "pending",
        "workDate": "2026-11-21",
        "durationSeconds": 18000,
        "category": "food_preparation",
        "submittedAt": "2026-11-21T07:58:00Z",
        "updatedAt": "2026-11-21T08:17:04Z"
      }
    }
  }
}
```

Her screen reads "Dee changed the hours from 4:00 to 5:00 at 08:17 — approve
5:00?", and Approve resends `{ "version": 8 }`. If she had instead seen five
hours already approved by Tom, no approve button would be offered at all.

The volunteer's side is the same body with a different person behind it. Dee's
tablet, still holding a note it drafted against `version: 5`, sends:

```http
PATCH /v1/time-entries/6f1c9a3e-… HTTP/1.1
Content-Type: application/json

{ "version": 5, "notes": "Sorted the tinned goods, then the fridge." }
```

and receives `currentVersion: 6` with `changedFields: ["startedAt"]`: her
phone's earlier correction moved the start time, her note is unaffected, and
`current` is what she re-applies it to. Until she does, D-060's blocked item
keeps the text on the device.

| Option | What happens at 08:19 | What it costs |
|---|---|---|
| **One code, with `current` and `changedFields`, re-applied by hand (recommended)** | Tom is told the entry is now five hours and still pending; he decides again | Clients must build a conflict screen, and every mutation carries a version |
| A second code, `ALREADY_DECIDED`, for decisions | Same screen, one more branch | Two names for one fact; the client still needs `current` to say who decided and when |
| Automatic re-apply at the new version | The approval lands on five hours nobody read | Approves work the reviewer never saw; a rejected-then-corrected entry is approved by a decision about different work |
| `force: true`, or `If-Match: *` | Tom's approval wins and Dee's correction is overwritten | Silent loss, and an audit row that disagrees with the entry |
| Field-level merge | Hours from Tom, note from Dee | Needs a winner rule per field, and two durations cannot be merged |
| Edit locks held while a reviewer has the entry open | Tom is refused until Nadia closes it | A lock nobody releases: Nadia was called away at 08:15 and the entry waits all day |

**Accepted costs.**

- Every mutation carries a version, so a client that has not read the entry
  cannot write to it — D-049's cost, restated here because reconciliation is
  where people meet it.
- A conflict screen is a screen, and it is the one place where a client's own
  interface can lose work by being wrong.
- `changedFields` is best-effort. A client that leans on it instead of
  rendering `current` shows a partial picture once history is trimmed.
- A collision costs a full entry in the reply — a few hundred bytes — on every
  occasion, not only the one that matters.
- Two coordinators working one queue collide more often than two volunteers,
  because putting several people in front of the same rows is what a queue is
  for.

**Rejected alternatives.** `updatedAt` instead of a version (same-second
writes look concurrent; D-049 rejected it already); a `409` without `current`
(a second round trip on the connection that just failed, which an offline
client may never get); returning a field-level diff instead of the entry
(§16.22's rule that a client never merges); turning a collision into a
server-side queue item or notification (that is B10's delivery, and it would
let a stored row outlive the fact it describes); locking the entry for the
duration of a review; and last-write-wins for `notes` alone (the one field
where a merge looks safe is the one where both people's wording tends to
matter).

**Left open.** Whether `changedFields` should carry the previous and current
value per field (a larger body, and `current` already holds half of it);
whether an administrator should be able to see that a decision was refused as
stale (an audit question for B11 — today the refusal leaves no row, by D-060's
rule that a refusal stores nothing); whether a conflict screen should offer
"keep my version" as a whole-entry replacement in one tap (it is the same
write at `current.version`, but the screen would have to show what it
replaces); whether two devices belonging to one volunteer should detect the
collision before sending, which saves a round trip and can never be relied on;
and whether a reviewer whose decision was refused should be told once they
have closed the app (B10 owns delivery).

**Resolves:** §15.12 item 6's reconciliation half — with D-049's detection the
item is closed — and §15.5.4's last open question. It clears the "Left open"
clauses in §16.26 and §16.27, and settles §15.12 item 30's conflict-response half; change tracking is settled separately (§16.31, D-064). It constrains §16.4 (`changedFields` is a
`details` key on one existing code, with no new status and no new code),
§16.22 (the `409` body gains one key and keeps its shape), D-058 (a stale
decision is re-taken, never re-applied), D-060 (a refused edit is a blocked
item on the device) and B11 (the field-name change record the audit trail
exposes is what makes `changedFields` computable).

## 16.29 Overlap and conflict values: a derived flag, not a status

**Confirmed decision (D-062) — 25 November 2026.**

D-047 settled what an overlap *is* and that it is advisory. It did not settle
how the fact is *represented*. §15.8.6 promised an independent "conflict
status" filter, §16.25 kept conflict status as one of three axes with its
values still to fix, and §15.12 item 21 asked for "overlap warning and review
behavior". Until the representation is fixed, no read shape, filter, queue
column or approval rule can be drafted against it — and the representation
decides whether there is a column at all.

**The case this protects.** Dee volunteers at the Saturday Pantry. On
Saturday she logs 09:00–12:00 from her phone at the site, then that evening
logs 10:00–13:00 again from her tablet, having forgotten the first. Nadia
coordinates the pantry and works her approval queue on Tuesday morning.

- **Saturday, 20:14.** The tablet's `POST /v1/time-entries` returns `201`
  with `hasConflict: true` and a pair list naming the 09:00–12:00 entry. The
  app says *"This overlaps your 09:00–12:00 pantry shift."* Dee fixes it in
  one edit before she puts the tablet down.
- **Saturday, 20:20.** The connection dropped before the app rendered that
  response. The outbox retries with the same client-generated `id` and gets
  `200` with `Idempotency-Replay: true` — and the same `hasConflict` and
  pair list, because the replay is the entry in its read shape (D-055,
  §16.22). The warning is not a one-shot that a lost response can destroy.
- **Tuesday, 08:50.** Nadia's queue shows fourteen pending entries; one row
  carries a conflict marker with the same pair detail, because the flag is
  computed when the queue is read. It cannot have gone stale since Saturday.
- **Tuesday, 08:52.** She approves it anyway. Nothing blocks her, and the
  response repeats the entry with `hasConflict: true`, so the marker does not
  disappear from her screen the moment she acts on it.
- **The following week.** Dee opens November. Both entries still carry the
  flag. Nothing had to be stored, delivered or remembered for that to be
  true.

The question was never "should the volunteer be told" — D-047 already says
the submission succeeds and carries the pair. It is where that fact *lives*:
in a status column with a lifecycle of its own, in a notification row with
delivery behind it, or in the entries themselves.

**The rules.**

1. **Derived on every read, never stored.** `hasConflict` and `conflicts` are
   computed from the volunteer's entries as they exist at the moment of the
   read. There is no `conflictStatus` column, no `resolvedAt`, no
   `resolvedBy`, no resolve route, and no stored copy to fall out of step
   with the intervals it describes.
2. **The definition and its membership are unchanged.** D-047's rules stand
   exactly: submitted timestamp entries of one volunteer, across every
   project and activity, half-open intervals, no tolerance, duration-only
   entries excluded, rejected entries excluded. This decision changes neither
   what a conflict is nor when one exists — only where the answer is kept.
3. **Both fields are always present, and the list is bounded by the pair.**
   `hasConflict` is a boolean on every entry representation, `false` included.
   `conflicts` is an array, `[]` when there is none — never `null`, never
   omitted, so a client never has to distinguish "no conflicts" from "the
   server did not send the field". Each member is
   `{ entryId, startedAt, endedAt }`: the partner's identity and the interval
   that produced the overlap, not a copy of the partner entry. Members are
   ordered by `startedAt` ascending, then `entryId` ascending, so two reads of
   an unchanged entry return byte-identical lists.
4. **The pair is symmetric.** If A conflicts with B then B conflicts with A,
   and both carry each other. The earlier entry is not "the conflicted one":
   D-047 already says the earlier entry is never re-judged, and a flag on one
   side only would make the marker depend on which row a screen happened to
   load.
5. **The third filter is a boolean, not an enum.** §15.8.6's conflict filter
   becomes `hasConflict=true|false`. Omitted, both are returned, so the
   filter is a narrowing and never a default that hides rows. Any other value
   is `400 VALIDATION_FAILED` (§16.4). It combines with every other filter
   under §15.8.7's AND rule, and because it is part of a request's filter set
   it is part of the cursor's identity: changing it invalidates an existing
   cursor with `CURSOR_QUERY_MISMATCH` (§16.21, D-054), automatically and
   with no extra rule.
6. **There is no resolve act, because there is no status to resolve.**
   Resolution is D-047's answer — edit one of the two entries, or reject it.
   Rejecting clears the flag on the partner for free, since membership
   excludes rejected entries. Nothing is written to record that a conflict was
   dealt with, and nothing needs to be: the intervals are the record.
7. **Approval warns and proceeds.** A conflicted entry is approvable by
   whoever §16.18 already allows. No transition is added, no `409` is raised,
   and `409 INVALID_TRANSITION` never means "unresolved conflict". The
   approval queue's row carries `hasConflict` so the reviewer sees it before
   deciding, and the approval response returns the entry in its read shape
   with the flag repeated. A conflict is information for the person deciding,
   not a precondition they must satisfy first.
8. **`hasConflict` is a view field, outside `version`.** A partner entry
   arriving changes what the read says but changes nothing about the stored
   entry: no `version` bump, no `updatedAt` change, no audit row (B11), and
   the name never appears in `details.changedFields` (D-061) — that field
   reports what a *write* changed. A client must not treat a difference
   between its cached `hasConflict` and a response's as a concurrent edit, and
   must not send it back as one.
9. **No notification.** A detected conflict creates no notification row, and
   B10's delivery list does not include one. Recording why, because this was
   the contested half: §15.3.8 makes notifications persistent server records, so
   a notification is the only way to tell a *different device* later — but
   the fact itself is already durable and current on both entries, the person
   who can act on it is looking at one of them, and an advisory flag does not
   earn a permanent inbox item that can outlive the overlap it describes. A
   client may warn *before* sending, by comparing its own cached entries; that
   is a courtesy, never the record, and the server's flag decides.
10. **The client announces it at the three moments a response can carry it.**
    This is a contract obligation on clients, stated here because the warning
    is the only announcement the system makes: (a) on `201 Created` for the
    submission, (b) on `200` with `Idempotency-Replay: true` for a retry of
    that same submission, and (c) in the per-item result of a bulk sync (§16.31, D-064), so a flushed offline outbox does not swallow the flag on every entry at once. A client that shows "Saved" and discards the body has
    taken the decision to tell nobody.
11. **No new code, route or permission.** A conflict adds no error code, no
    endpoint and no authority rule: whoever may read the entry may see its
    flag. The pair list may name an entry the reader cannot open — a project
    filter (§15.8.4) returns one side, and a coordinator may lack authority on
    the partner's project — so a client renders the partner by `entryId` and
    times and does not assume a fetch of it will succeed.
12. **Reports are untouched.** A conflict does not change whether hours count.
    Approving a conflicted entry counts its hours exactly as approving any
    other does; what an approved hour is remains B9's question. A conflict is
    a claim about the same person's time, not a discount on it.

**The shapes.**

An entry with a conflict, as returned by any read, by `201`, by an approving
`200` and by a replay:

```json
{
  "id": "2b7d5c1e-8f3a-4c92-b0d4-1e6f8a9c7d20",
  "workDate": "2026-11-21",
  "startedAt": "2026-11-21T10:00:00Z",
  "endedAt": "2026-11-21T13:00:00Z",
  "durationSeconds": 10800,
  "projectId": "0d9a…",
  "activityId": "5f2b…",
  "notes": null,
  "approvalStatus": "pending",
  "version": 1,
  "hasConflict": true,
  "conflicts": [
    {
      "entryId": "6f1c9a3e-0b7d-4f51-a8c3-2d9e4b6f1a77",
      "startedAt": "2026-11-21T09:00:00Z",
      "endedAt": "2026-11-21T12:00:00Z"
    }
  ],
  "submittedAt": "2026-11-23T08:10:11Z",
  "updatedAt": "2026-11-23T08:10:11Z"
}
```

The same entry with no conflict, unchanged elsewhere:

```json
  "hasConflict": false,
  "conflicts": [],
```

The filter, asking one volunteer's November for the rows that need a look:

```http
GET /v1/time-entries?volunteerId=…&from=2026-11-01&to=2026-11-30&hasConflict=true&pageSize=50
Authorization: Bearer …
```

The bulk-sync item result carries the same two fields; the rest of that result is the client's own record of the ordinary responses (§16.31, D-064), so this is the part it must include:

```json
{
  "id": "2b7d5c1e-8f3a-4c92-b0d4-1e6f8a9c7d20",
  "outcome": "accepted",
  "replay": true,
  "hasConflict": true,
  "conflicts": [ { "entryId": "6f1c9a3e-…", "startedAt": "2026-11-21T09:00:00Z", "endedAt": "2026-11-21T12:00:00Z" } ]
}
```

**Worked examples.**

| Event | What the entry reads | `version` |
|---|---|---|
| 09:00–12:00 exists; 10:00–13:00 submitted | `hasConflict: true`, one pair | `1` on both |
| The same submission retried after a lost response | `200`, replay, same flag and pair | unchanged |
| Coordinator rejects the 09:00–12:00 entry | `hasConflict: false`, `[]` — no write touched the 10:00 entry | unchanged |
| Volunteer edits 10:00–13:00 to 12:00–15:00 | `hasConflict: false`, `[]` | `2` — the edit, not the flag |
| Volunteer edits only `notes` | `hasConflict` unchanged | `2` — D-059's immaterial edit |
| Two entries ending and starting at 12:00 | `false` both ways | unchanged |
| A duration-only entry on the same date | `false` — no position in the day to compare | unchanged |
| An approved conflicted entry, then its partner is rejected | `hasConflict: false`; still `approved` | unchanged |

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **Derived flag and pair list on every read (recommended)** | One representation, always current; no column, no lifecycle, no resolve act; a conflict can appear or vanish without a write to the entry and the read simply answers differently | Every read of an entry pays a comparison over the volunteer's overlapping window; the announcement depends on a client rendering it; nothing records that anyone was told |
| A stored enum `conflictStatus: none \| unresolved \| resolved` | A filter answered from an index; `resolved` is explicit | Needs a resolve act nobody performs, since resolution is editing or rejecting; `resolved` becomes a second record of what the intervals already say, and goes wrong when the *partner* is rejected by someone else |
| A stored boolean column maintained by trigger or service | Cheap to filter; a row to point at | Every write path must recompute both sides; one missed path (a rejection, a restore, an assignment change) leaves a stored lie that no read can detect |
| Deriving it in the queue view only | The reviewer sees it without paying on every entry read | The volunteer — the person who can fix it in one edit — sees nothing, and D-047's response field has no source |
| A notification row per detected conflict | The other device learns on its next sync | A permanent inbox item for an advisory fact, delivery work in B10, read state, retention, and a row that can claim an overlap that no longer exists; and no backfill if added later |
| Blocking approval until the conflict is separated | Nothing reaches the ledger with contradictory time | Turns an advisory fact into a gate D-047 explicitly rejected, and strands the queue on a volunteer who may not return |

**Accepted consequences.**

- **A read costs a comparison.** Each entry read looks at the volunteer's
  entries for the surrounding window, so the flag is not free per row. That
  is the index §16.36 sizes: the overlap scan reads the volunteer's own rows by
  `(volunteer_id, local_anchor)` and applies an interval predicate on the
  instants, because no interval index is built for it. The alternative is a
  stored value that must be recomputed by every writer instead.
- **The flag can change with no version and no audit row.** A client that
  diffs its cache must treat `hasConflict` and `conflicts` as view data, and
  any future "unseen conflict" counter cannot be stored either — it would be
  a second copy of a derived fact, which is the thing this decision refuses.
- **The announcement is a one-shot per response.** Nothing anywhere records
  that a warning was displayed. A volunteer who never reopens either entry,
  and whose client swallowed the response, learns nothing until she does.
- **The pair list can name what the reader cannot open.** A project filter
  returns one side of a conflict, and a coordinator may have no authority on
  the partner's project; the screen must survive a `403` or `404` on the
  partner and still say what overlaps what.
- **Silence on the other device is by design.** Dee editing one entry on her
  tablet does not tell her phone. The phone's next read is correct, and that
  is the whole of the promise.

**Left open.** Whether a coordinator is told that a queue entry conflicts
(visible on the row today; a notification if ever wanted is B10's work, and
this decision's refusal of conflict notifications would have to be revisited
rather than assumed); whether a coordinator may edit or reject another
volunteer's entry at all, which is the remainder of §15.12 item 14 now that
there is no separate resolve act; whether an instance with a strict approval
policy should ever gate on a conflict (rejected for the MVP, revisitable if
disputes show up); whether each member of `conflicts` should also carry
`projectId` so a client can render the partner without a second read (a
larger body and a field that names something the caller may not be allowed to
see); ~~whether item 20's voiding, if it exists, removes a voided entry from
membership~~ (answered 25 November 2026, §16.30, D-063: a deleted entry leaves
the conflict set); and whether the computed flag ever needs an index of its own
— **answered 27 November 2026 (§16.36, D-069):** it cannot have one, because
the flag is computed per read over rows the anchor index has already found.

**Resolves:** §15.12 item 21. It supersedes §15.8.6's third filter in part
(boolean, not status), replaces the "conflict status" axis §16.25 rule 13
reserved with a flag, answers D-047's deferred question about whether an
unresolved conflict blocks approval, and narrows §15.12 item 14 to approval to
edit or reject. It constrains §16.22 rule 4 and §16.16 (a replay carries the
derived fields, which is how a lost response still warns), §16.27 rule 6 (a
conflict is never a refusal, and the flag is computed like any read), §16.31 (a flushed outbox's per-item result must carry `hasConflict` and `conflicts`), B10
(no conflict notification), B11 (the flag is not an audit event, while every
write that creates one still is), B9 (a conflicted hour counts like any other)
and B15 (§16.36, D-069: no index is built for the computed flag; the overlap
scan uses the anchor index).

## 16.30 Deletion: a timestamp, not a fifth status

**Confirmed decision (D-063) — 25 November 2026.**

§15.6 has said "no deletion or voiding policy has been adopted" since the
record began, and D-058 narrowed the question to a single shape: with no
lifecycle axis, a `voided` value had nowhere to live, so all that could be
decided was whether a nullable timestamp exists. D-058's fixed transition
table created two holes nothing else fills — an approved entry that should
never have counted, and a pending entry the volunteer wants to withdraw — and
neither can be reached by editing, which rewrites the claim instead of
retracting it.

**The word.** The API, the filter and the interface say **deleted**.
"Void" is retired from the contract. What deletion means here is *marked as
deleted*: the row is never removed, every read still returns it, and D-052's
retention rule is untouched. This decision exists so that "deleted" means one
thing on every screen and in every route, rather than three things in three
places.

**The case this protects.** Dee's 4-hour shift on 12 October is approved in
November. In December the project lead tells her the session was cancelled —
the centre was closed and nobody worked. Nadia is the coordinator, approval
is switched on, and October's totals have already been reported to a funder.

- **December, 09:41.** Dee opens the entry and taps **Delete**. The app asks
  why, because the request will not be accepted without a reason. She types
  *"Session cancelled — centre closed"*.
- The request is `POST /v1/time-entries/2b7d…/delete`, and it answers `200`
  with the entry in its read shape: `approvalStatus` still `approved`,
  `deletedAt` set, `deletedBy` her, `deleteReason` her sentence, `version`
  incremented from 3 to 4.
- **09:42.** October's total drops by four hours and now adds up to what
  happened. The entry is not in Nadia's queue: there is nothing to decide.
  It is not in her conflict set either, so a 09:00–12:00 entry that day is no
  longer flagged.
- **March, an auditor.** The entry still exists, still shows the original
  10:00–14:00 claim and its approval, and carries who deleted it, when, and
  why. Nothing was destroyed and nothing was rewritten — the claim and its
  retraction are both on the record.
- **The counterfactual.** Under the rules as they stood, Dee's only lever was
  to edit the entry, and D-059 returns a material edit to `pending`: four
  hours nobody worked would have come back into Nadia's queue as a *new
  claim*, to be approved as though it were work.

**The rules.**

1. **Deleted means marked, never removed.** The row is retained under D-052.
   Every read that returned it before still returns it, and no route in the
   API removes an entry. A volunteer's export (§16.19) includes deleted
   entries and their deletion fields.
2. **Three fields, and no fourth.** `deletedAt` (timestamp, set from the
   server clock), `deletedBy` (the acting user id) and `deleteReason`
   (1–500 characters, required). All three are `null` on a live entry and all
   three are set together, in one write, by one route. `approvalStatus` is not
   touched: a deleted entry keeps the value it had, which is what makes
   "deleted and approved" a coherent thing to read rather than a state the
   model has to explain.
3. **The act is a named route that answers with the entry.**
   `POST /v1/time-entries/{id}/delete` with `{ "reason": "…" }` returns
   `200 OK` and the entry in its read shape (D-055). Not `PATCH` with a
   client-supplied `deletedAt`: the timestamp is an audit fact, and the server
   owns the clock (D-053). Not `DELETE` with a body, because a required body
   on that verb is asked to be dropped by intermediaries, and not `204`,
   because nothing was removed — §16.22's rule that deletion is the one
   `204 No Content` still describes the routes that leave no representation
   behind, which this one is not.
4. **Authority: the author, the project's coordinator, an administrator.**
   The author may delete her own entry at any approval status, including one
   already approved. A coordinator with an active grant on the entry's project
   may delete any entry in it, and an administrator may delete any entry.
   Project-less entries are administrator-only, as they are for approval
   (§16.18). A coordinator deleting an entry they approved themselves is
allowed: D-051 bars approving one's own entry because that grants hours,
while deleting withdraws them.

**Amended 26 November 2026 (§16.32, D-065):** the coordinator clause is
conditional on the organisation's `coordinatorsMayEditOrDeleteEntries` setting. With
it off, only the author and an administrator may delete, and the refusal is
the `403 FORBIDDEN` §16.32 defines. The author's and administrator's clauses
are unchanged.
5. **The effects are four exclusions and no deletion.** A deleted entry is
   out of reported hours and totals (B9), out of every approval queue, and
   out of D-047's conflict membership — which answers the membership question
   §16.29 left open, and means deleting one side of an overlap ends the
   conflict with no separate act. It stays readable, stays in the audit
   trail, and stays in the volunteer's own history.
6. **No restore.** Deletion is terminal for the entry's life in the MVP.
   A mistaken deletion is corrected by recording the work again as a new
   entry, which is honest about what happened. The field is what would make a
   restore cheap later — clearing `deletedAt` returns the previous
   `approvalStatus` with no state rule to invent — but the policy is that
   nothing in the MVP un-deletes, so no route, transition or `version` rule
   for it exists.
7. **Lists exclude deleted entries; asking for them is explicit.** Every list
   route omits them unless `deleted=true` is sent. `deleted=false` is the
   documented default, spelled out so a client can see what it is relying on,
   and any other value is `400 VALIDATION_FAILED`. This is the one filter whose
   omission is not "both", deliberately: a conflict flag narrows a live set,
   while a deleted row is a retracted claim, and listing it by default would
   put withdrawn work back into every screen. `GET /v1/time-entries/{id}`
   always returns it, deleted or not.
8. **A deleted entry accepts nothing but a read.** Editing, approving,
   rejecting or submitting it again is `409 INVALID_TRANSITION` carrying
   `current` (D-049, D-058); repeating the delete is rule 9's `200`. No new error code: the client sees
   `deletedAt` in the copy it gets back and knows exactly why.
9. **Repeating the delete is a decision already true.** A second identical
   request returns `200` with the entry and writes nothing — no second audit
   row and no replaced reason (D-058 rule 11's precedent). A different reason
   on the second request is still "already deleted", not an amendment.
10. **Deletion is a write like any other.** It bumps `version`, appears in
    `changedFields` (D-061), and produces exactly one audit row carrying the
    actor and the reason (B11). That row is the only place the retraction is
    explained, because the reports simply stop counting the hours.
11. **Totals are computed at read time, so a past period can change.** Which entries produce a number is settled in §16.33 (D-066). A
    December deletion changes October's total. That is the point — the
    alternative is a report that keeps hours nobody worked because a month
    boundary has passed — and it is why every total carries a predicate on
    `deletedAt` rather than a stored snapshot. Any published figure is a
    figure as of when it was read.
12. **No status value, no lifecycle axis, no supersession of D-058.** The
    four `approvalStatus` values stay four. Deletion is a timestamp beside
    them, exactly as `archivedAt` sits beside a project's fields (D-042) and
    `anonymisedAt` beside a user's (D-052), which is why §16.25 rule 12 is
    rewritten in place rather than superseded: the rule that reserved this
    field has now filled it.

**The shapes.**

```http
POST /v1/time-entries/2b7d5c1e-8f3a-4c92-b0d4-1e6f8a9c7d20/delete HTTP/1.1
Authorization: Bearer eyJhbGciOi…
Content-Type: application/json

{ "reason": "Session cancelled — centre closed" }
```

```json
{
  "id": "2b7d5c1e-8f3a-4c92-b0d4-1e6f8a9c7d20",
  "workDate": "2026-10-12",
  "startedAt": "2026-10-12T10:00:00Z",
  "endedAt": "2026-10-12T14:00:00Z",
  "durationSeconds": 14400,
  "projectId": "0d9a…",
  "activityId": "5f2b…",
  "notes": null,
  "approvalStatus": "approved",
  "version": 4,
  "hasConflict": false,
  "conflicts": [],
  "deletedAt": "2026-12-03T09:41:07Z",
  "deletedBy": "a71e4c62-…",
  "deleteReason": "Session cancelled — centre closed",
  "submittedAt": "2026-11-02T07:55:40Z",
  "updatedAt": "2026-12-03T09:41:07Z"
}
```

A live entry carries the three fields as `null`, always present, so a client
never has to distinguish "not deleted" from "the server did not say". The
list filter, asking for October including what was withdrawn:

```http
GET /v1/time-entries?volunteerId=…&from=2026-10-01&to=2026-10-31&deleted=true
Authorization: Bearer …
```

And a write against a deleted entry:

```json
{
  "error": {
    "code": "INVALID_TRANSITION",
    "message": "This entry was deleted on 3 December 2026 and cannot be changed.",
    "requestId": "018f3b1c-…",
    "current": { "id": "2b7d…", "approvalStatus": "approved", "version": 4,
                 "deletedAt": "2026-12-03T09:41:07Z", "deletedBy": "a71e4c62-…",
                 "deleteReason": "Session cancelled — centre closed" }
  }
}
```

**Worked examples.**

| Case | What happens | Reports |
|---|---|---|
| Author deletes her own pending entry | `200`, three fields set, `version` 1 → 2, one audit row | Excluded |
| Coordinator deletes an entry she approved in November | `200`; allowed, because deletion withdraws hours rather than granting them | Excluded |
| Author deletes an overdue entry nobody reviewed | `200`; the queue loses a row it was never going to resolve | Excluded |
| The deleted entry's partner in a conflict, read afterwards | `hasConflict: false` on the surviving entry, no write to it | Unchanged for the survivor |
| Second identical delete request | `200`, same body, no new audit row, reason unchanged | Excluded |
| Coordinator outside the entry's project tries to delete it | `403 FORBIDDEN`; the entry is untouched | Included |
| Deletion applied to a project-less entry by a coordinator | `403`; administrator-only (§16.18) | Included until an administrator acts |

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **`deletedAt` + `deletedBy` + required reason, no restore (recommended)** | Total removal from the ledger while keeping claim, decision and retraction on the record; no state matrix; one nullable column to migrate | Past-period totals change retroactively; a mistaken deletion needs a new entry |
| A `lifecycleStatus` axis (`active \| deleted`) | Explicit non-null state, no null semantics in queries | Still needs `deletedAt` for "when and why", so it stores one fact twice; doubles the transition table; and raises "what is a deleted entry's `approvalStatus`" and "what does a restore return to", which the field never asks |
| `deleted` as a fifth `approvalStatus` value | One field, one filter | Collapses approval and deletion, which §15.8.6 and D-058 forbid; needs a transition into and out of the value from all four others, and a rejection message that cannot say whether a person decided anything |
| Hard delete | The row is gone | Contradicts D-052, destroys the audit trail, and makes an approved-then-removed hour unexplainable |
| Delete with a restore toggle | Mis-taps are cheap | A rule for the status a restored entry returns to, an audit row per flip, and a second way for an hour to re-enter a closed period |
| Deletion that leaves the entry in the conflict set | Fewer derived queries | The volunteer's two claims would keep flagging each other after one was withdrawn, and the survivor would show a conflict against work that no longer exists |

**Accepted costs.**

- **Past totals move.** A funder's October figure and December's copy of it
  can differ, because deletion is a current fact and reports are computed at
  read time. Every exported figure is a figure as of its export.
- **A required reason is friction.** Deleting a mis-tapped entry costs a
  sentence. The precedent is `rejectionReason` (D-058): an act that removes
  hours from a report records why.
- **No restore means a typo can cost an entry.** The correction is a new
  entry, which reads as two acts rather than one reversal — the honest
  version, and cheaper than a state machine that remembers "what it was".
- **Three nullable columns join the schema and no filter can use them
  without care.** A query that forgets `deleted_at is null` leaks retracted
  hours into a total, and nothing in the type system stops it. B15's index
  strategy should make the live set the cheap one. **Answered 27 November 2026
  (§16.36, D-069):** the list's index leads on `volunteer_id` and orders by the
  anchor, so the live set is the cheap query — it filters `deleted_at IS NULL`
  over rows already narrowed to one person. The index is deliberately **not**
  partial, so §15.8.6's `deleted=true` listing reads the withdrawn rows from the
  same index rather than a second one.
- **Deletion is a mouthful of fields on every representation.** Three extra
  members on every entry in every list, nearly always `null`, for the sake of
  the one screen that shows a withdrawn claim.

**Left open.** Whether a coordinator is told that an approved entry was
deleted under them (a notification is B10's; today the queue simply stops
listing it); whether an entry deleted by one coordinator should be visible as
deleted rather than absent to the volunteer who submitted it (this decision
says visible, on every read); whether an administrator should ever be able to
restore one (rejected for the MVP, and the field makes it a later decision
rather than a migration); whether a deleted entry still counts toward a
dispute or claim figure that asks "what was claimed" rather than "what is
owed" (a separate report, B9); and whether the delete route needs a
server-side two-step confirmation (it does not — the client confirms, because
no server rule can distinguish a mis-tap from an intention).

**Resolves:** §15.12 item 20 and §15.6. It rewrites §16.25 rule 12 in place
rather than superseding D-058 — the state model is unchanged and the field
that rule reserved now exists — turns §15.8.6's first filter into the
`deleted` boolean, replaces §15.7.1's withdrawn lifecycle bullet, answers
§16.29's membership question (a deleted entry leaves the conflict set), and
retires "void" from the contract. It constrains B9 (deleted hours are in no
total), B11 (one audit row per deletion, carrying the reason), B10 (no
deletion notification in the MVP), §16.22 (the `204` rule still covers only
routes that remove a row) and B15 (the anchor index that makes the live set cheap, kept in §16.36).

## 16.31 Catching up: one counter, your own entries, and nothing privileged on the device

**Confirmed decision (D-064) — 25 November 2026.**

§7.1 has required since the record began that the client "must also download
server-side changes; synchronization is not only uploading local changes",
and §7.6 left the protocol unsaid on purpose: no giant all-purpose
`/v1/sync`, and synchronization designed once the domain was clear. It is
clear now — an entry has an id (D-049), a `version` (§16.16), a total order
(§16.3), a state machine (§16.25), an advisory conflict (§16.29) and a
deletion (§16.30) — so the download half has one question left: a phone was
away for three days, and how does it learn what changed without downloading
everything?

The answer is deliberately small: **a counter that only rises, a feed of the
caller's own entries ordered by it, and a rule that nothing a role grants is
kept on the device.**

**The case this protects.** Dee records Monday to Wednesday at a rural
placement with no signal — forty entries queued. While she is away Nadia,
who holds that project's coordinator grant, approves two of them, corrects a
third's end time from 17:00 to 18:00, and deletes a fourth as a duplicate.
Dee walks back into signal. Without a change feed her app must either
re-download every entry she has ever written — on a rural connection, on
every launch — or trust its cache, in which case it shows approved hours as
pending, a deleted entry as live, Tuesday's total wrong by two hours, and
keeps offering to resubmit the deletion. With the feed she asks one question,
receives four rows, and the four are the four that changed.

**Decision in one line: a monotonic `changeSeq` per organisation, taken in
the writing transaction; a `GET /v1/sync` feed of the caller's own entries,
deletions included, ordered by it; no cursor meaning from the beginning; the
number never exposed; privileged lists live-only and never persisted; and
coordination actions requiring connectivity.**

**Rules.**

1. **The counter is a row, not a clock.** One counter row holds the last
   value. A write that changes an entry's read shape takes the next value and
   stamps the entry's `change_seq` with it, in the same transaction as the
   write. No timestamp, no zone, no tie-break, no rewriting of history: the
   only two things a change feed must never do are hand out a number twice
   and hand them out in the wrong order, and a counter does neither by
   construction.
2. **A write that writes nothing takes no number.** A replayed create under
   `Idempotency-Replay` (§16.22), a second approval (§16.25) and a repeat
   delete (§16.30) change nothing, so the feed stays quiet for them.
   Everything that bumps `version` bumps `changeSeq` with it — including an
   immaterial `notes`-only edit (D-059), which changes what a read returns
   even though it moves no state.
3. **Every write path takes one, and this is the rule most likely to be
   broken.** An approval or a deletion performed by a coordinator is a write
   to *the volunteer's* row. If the increment is wired only into the routes a
   volunteer calls, Dee's phone shows `pending` for ever while the queue and
   the reports say `approved`, and no request anywhere returns an error. The
   feed's correctness is a property of every writer, not of the feed route.
4. **`GET /v1/sync` is a page of the caller's entries, ordered by
   `changeSeq` ascending, in the ordinary envelope.** It takes `cursor` and
   `pageSize` and nothing else — no filters, no `since`, no `sort`. The body
   is `items`, `nextCursor`, `pageSize` (D-040, D-054), with `pageSize`
   defaulting to 50 and capped at 100 as everywhere (§16.20). A row that
   changed twice appears twice in a catch-up; the client keeps the highest
   `version` it has seen and ignores an older one, which is also what makes
   replaying a page harmless.
5. **The feed is subject-scoped, not actor-scoped.** "Own" means the entry's
   author is the caller. A row appears because the row is theirs and
   *something* changed it — their submission, a coordinator's approval, an
   administrator's correction, a deletion — never because the caller is the
   one who changed it. Roles do not widen the feed, and the sync route never
   asks what a caller's role is; §16.18's authority stays on the routes that
   act.
6. **No cursor means from the beginning, so the feed is also the first
   sync.** A new phone, a reinstalled app and a person returning after a
   month use one route, and paging to `nextCursor: null` is a complete mirror
   of the caller's own entries. Deleted entries are included, in a first sync
   too: a client that has never held a row cannot otherwise be told that it
   is gone.
7. **The sequence is not in the contract.** No `changeSeq` member in any
   representation, no `since` parameter, no header. The only handle is the
   opaque cursor (§16.2), which never expires and is bound to the feed as its
   own collection under D-054's `c` field. Exposing the number would invite a
   client to compute its own frontier — and to compare numbers belonging to
   different rows, or to an instance that has been rebuilt from a backup.
8. **Deletion is reported, which is why a list cannot do this job.** A
   deleted row travels with `deletedAt`, `deletedBy` and `deleteReason` set
   and `approvalStatus` untouched (D-063). Lists exclude it (§16.30); the
   feed is the only place a phone can learn that a row it holds has been
   withdrawn, and the only way it can stop offering to resubmit it.
9. **Nothing a role grants is kept on the device.** Persisted locally: the
   caller's own entries and the outbox. Never persisted: another volunteer's
   entries, an approval queue, the users list, the audit log, assignment
   requests. Those are fetched live and dropped when the app closes, when the
   session ends (§16.23), on any `401` or `403`, and whenever access narrows.
   The outbox is never cleared by any of those (D-056): it is the person's own
   unsent work, and the two rules point in opposite directions on purpose.
10. **Coordination actions require connectivity.** Approve, reject, delete or
    edit another volunteer's entry, decide an assignment request, archive or
    restore a project, grant or end a coordination: no queue, no optimistic
    tick, no "will send later". Offline, the control is unavailable and says
    so. Queued actions are the caller's own entry writes only — create, edit,
    delete, submit — under the ordinary rules (§16.16, §16.27, §16.28).
11. **The feed does not replace a list.** `GET /v1/time-entries` answers
    "show me my November, newest first"; `/v1/sync` answers "bring me up to
    date". The orderings differ because the questions do — the feed is
    ordered by when a row changed (§16.3 orders by work time) — and a screen
    that browses history still calls the list.
12. **Nothing here adds a write route.** The outbox is the ordinary routes
    replayed one entry per request (§16.16, §16.22, §16.27, §16.28); D-062's
    "bulk-sync item result" is the client's own record of those responses.
    The giant endpoint §7.6 declined stays declined: this is one narrow read
    for one collection.
13. **A person is not two clients.** A volunteer who coordinates, and an
    administrator who volunteers, hold one outbox and one feed. Their
    coordination work needs signal; their own hours do not. The sync layer
    never switches modes, because the only thing it ever handles is the
    caller's own claims about their own time.

**The shapes.**

A first sync — no cursor, so from the beginning:

```http
GET /v1/sync?pageSize=100 HTTP/1.1
Authorization: Bearer …
```

```json
{
  "items": [
    {
      "id": "2b7d5c1e-8f3a-4c92-b0d4-1e6f8a9c7d20",
      "volunteerId": "9c21…",
      "workDate": "2026-11-21",
      "startedAt": "2026-11-21T10:00:00Z",
      "endedAt": "2026-11-21T13:00:00Z",
      "durationSeconds": 10800,
      "projectId": "0d9a…",
      "activityId": "5f2b…",
      "notes": null,
      "approvalStatus": "pending",
      "version": 1,
      "hasConflict": false,
      "conflicts": [],
      "submittedAt": "2026-11-23T08:10:11Z",
      "updatedAt": "2026-11-23T08:10:11Z",
      "deletedAt": null,
      "deletedBy": null,
      "deleteReason": null
    }
  ],
  "nextCursor": null,
  "pageSize": 100
}
```

Dee's catch-up, after three days away — two rows changed, one of them by
someone else, one of them deleted:

```http
GET /v1/sync?cursor=eyJjIjoic3luYyIsImtb… HTTP/1.1
Authorization: Bearer …
```

```json
{
  "items": [
    {
      "id": "0f6a…", "volunteerId": "9c21…", "workDate": "2026-11-19",
      "startedAt": "2026-11-19T09:00:00Z", "endedAt": "2026-11-19T12:00:00Z",
      "durationSeconds": 10800, "projectId": "0d9a…", "activityId": "5f2b…",
      "notes": null, "approvalStatus": "approved", "version": 4,
      "hasConflict": false, "conflicts": [],
      "submittedAt": "2026-11-19T18:02:00Z", "updatedAt": "2026-11-24T09:40:12Z",
      "deletedAt": null, "deletedBy": null, "deleteReason": null
    },
    {
      "id": "77b2…", "volunteerId": "9c21…", "workDate": "2026-11-20",
      "startedAt": "2026-11-20T09:00:00Z", "endedAt": "2026-11-20T12:00:00Z",
      "durationSeconds": 10800, "projectId": "0d9a…", "activityId": "5f2b…",
      "notes": null, "approvalStatus": "pending", "version": 3,
      "hasConflict": false, "conflicts": [],
      "submittedAt": "2026-11-20T17:55:00Z", "updatedAt": "2026-11-24T09:41:03Z",
      "deletedAt": "2026-11-24T09:41:03Z", "deletedBy": "4e8f…",
      "deleteReason": "Duplicate of the 09:00 entry"
    }
  ],
  "nextCursor": null,
  "pageSize": 50
}
```

The same person's coordination view, which is not a feed and is not kept:

```http
GET /v1/time-entries?approvalStatus=pending&projectId=0d9a…&pageSize=50 HTTP/1.1
Authorization: Bearer …
```

and, after the grant ends, from a device that still holds a cached page:

```http
→ 403 FORBIDDEN
{ "error": { "code": "FORBIDDEN", "message": "…", "requestId": "…" } }
```

The client drops the view. It never gets a page it may keep, so it has
nothing to be wrong about later.

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **Monotonic counter with a pull feed of the caller's own entries (recommended)** | One integer and one index; a precise answer to "what changed"; deletions reportable; no clock, no tie, no zone | One row serialises every entry write on the instance; a first sync downloads the person's whole history; the client must be idempotent by `version` |
| Reusing `updatedAt` (or a `since` timestamp on the list) | Nothing new to store | Same-second ties lose rows, a clock correction hides everything in the gap, a row written late is skipped, and a deleted entry never appears at all — the one case the feed exists for |
| A full event log ("approved by X at T", "end time 17:00 → 18:00") | Replay of intent, and a possible future undo | A second history that can disagree with the audit log (B11), a writer in every path, retention rules, and it answers a question nobody has asked — the feed only needs *what is now true* |
| Extending the feed to notifications, requests, projects and users | One client loop for everything | Forces the counter onto every table, and forces decisions that are still open — notification retention (§15.12 item 25), delivery (B10), audit contents and readers (B11) — in the wrong order |
| Mirroring the coordinator's queue on the device | A coordinator can review on the train | Cached copies of other people's hours that outlive the grant that allowed them; no request is ever made that could refuse |
| Queuing coordination actions, guarded by `version` | No approval is ever taken against an unseen row | A flaky hour becomes a queue of `409`s, on a screen the person has already left; the safe variant is additive later |
| A push channel (websocket) instead of a pull | Live queues | A socket per phone, presence, reconnect and missed events; a pull after reconnect gives the same answer with no state to lose |
| A `collection`-agnostic `/v1/sync` that also uploads | One route for both directions | It is the giant endpoint §7.6 declined, and it would put business state and sync state in one request (D-028) |

**Accepted consequences.**

- **One row serialises entry writes.** The counter is the instance's write
  ceiling. At one organisation's scale that is a row update per write; it is
  named here so that nobody is surprised by it under a bulk import.
- **A first sync is the caller's whole history, deleted entries included.**
  Bounded by one person's own claims, paid once per install, and the price of
  the same route serving first install and catch-up.
- **A row can appear twice in one catch-up.** Idempotence by `version` is a
  client obligation, not a server guarantee.
- **The feed has no retention and no truncation.** A cursor from a year ago
  still works. If the counter is ever reset — a restore from backup, an
  instance rebuild — clients must be forced to re-sync rather than trusted to
  notice; that is an operational rule. **Answered 27 November 2026 (§16.36,
  D-069):** the mechanism is an install epoch in every cursor, bumped on a
  restore, so a cursor from before the restore is refused and the client
  re-syncs.
- **Coordination needs signal.** A coordinator in a basement walks upstairs.
  That asymmetry is deliberate: a volunteer losing an hour's work cannot
  recreate a shift from memory, while a coordinator retrying an approval
  loses ten seconds.
- **An offline device keeps believing it has access until it next speaks.**
  Revocation is enforced by refusal on the next request, not by a pushed
  event — which is exactly why nothing privileged is stored to be read in the
  meantime.
- **Two clients, one person.** The volunteer's feed carries rows they cannot
  act on in a coordination capacity and vice versa; the API does not reconcile
  the two views, because they are two screens over one set of rows.

**Left open.** Whether a future `collection` discriminator extends the same
route to notifications or requests (a later decision; the cursor's `c` field
leaves the door open, and neither has a reason to need it yet); whether an
administrator needs a cross-volunteer feed for operational catch-up (rejected
for the MVP — the audit log is the record, B11); whether a first sync may
omit deleted rows the caller has never held, which would need a first-sync
marker in the cursor and is not worth the special case now; whether the
sequence is a table row or a database sequence, and whether the index is on
`(volunteer_id, change_seq)` or `change_seq` alone — **answered 27 November
2026 (§16.36, D-069):** a row in the instance's single state row, and the index
on `(volunteer_id, change_seq)`, because every read of the feed is scoped to
one author; whether a queued
deletion of one's own entry deserves the same "are you sure" on the device
that the client already gives it online (a client question, not a contract
one); whether the counter should also drive unread counts (it must not — a
count over a paginated list is what §16.21 rule 6 refuses, and the counting
endpoint in §16.43 (D-076) is the answer); and whether a conflict detected
during a catch-up needs any announcement beyond the response itself (§16.29
says no, and this decision does not revisit it).

**Resolves:** §15.12 item 30 — its change-tracking half, which was the last
one — and with it §13 item 19. It answers §7.1's download obligation and
§7.6's deferred protocol note without selecting the giant endpoint §7.6
declined, and it settles the download half of synchronization that D-049,
D-061 and D-063 had each left standing. It constrains B15 (one counter row
and one index on `change_seq`), B10 (notifications stay out of the feed and
remain the only "come and look" channel), B11 (the feed is not the audit log:
a counter says a row changed, not who changed it or why), §16.21 (the feed is
not a list and the list contract is unchanged), §16.23 (an ended session
pauses the feed and still never clears the outbox), §16.30 (deleted rows
travel in the feed) and §16.18 (a role grants actions, never breadth of
offline storage).

## 16.32 Who may edit an entry: authorship, a grant, and an organisation switch

**Confirmed decision (D-065) — 26 November 2026.**

§15.12 item 14 began as a question about conflict resolution and was narrowed
on 25 November 2026 (§16.29, D-062) to the one thing left: who may edit or
reject another volunteer's entry. The record could not answer it. §15.5.2 gave
a coordinator "entries belonging to volunteers assigned to a project they
coordinate", while D-051's predicate is an active grant on the entry's
project and says nothing about who is currently assigned; §16.26, §16.25 and
§16.30 each delegate to "any editor (§15.5.2)" without saying what that means
after an assignment ends. §5.5 and D-057 rule 3 meanwhile let a volunteer
submit work dated inside an assignment that has ended, without saying whether
they could still correct the entries they had already written.

The owner settled the policy on 26 November 2026. An administrator always
holds edit authority over anyone's entries in their organisation.
Organisations decide whether coordinators hold it. And authorship is
authority: a volunteer keeps their own entries wherever they were written,
whether or not the project still lists them.

**The case this protects.** Tom volunteers at the Saturday Pantry from
February to June. On 30 June Nadia, who coordinates the pantry, ends his
assignment because he is moving away. On 20 June he had worked 09:00–13:00
and never logged it.

- **3 July.** Tom opens the pantry under past projects and logs 20 June. The
  server checks the date against **Tom's** assignment periods — 20 June is
  inside them — and answers `201` with `approvalStatus: "pending"`. Under
  "entries belonging to volunteers assigned to the project" nobody can now
  open it: Tom is not assigned, so a coordinator row in his queue would be a
  claim against a person the project no longer contains. The four hours
  would sit pending for ever, short in every total, with no screen saying
  why.
- **5 July.** Tom corrects his approved March entry from 4 hours to 3 — he
  double-counted. The edit succeeds on authorship alone: no grant, no
  assignment, and the pantry may no longer be in his project list at all.
  Because hours are material (D-059) it returns to `pending`, and it must
  appear in Nadia's queue even though its author has left.
- **6 July.** Nadia corrects Tom's 20 June end time. She holds an active
  grant on the pantry, so she may. She may not move the date to 2 July: a
  date move is validated as a create (§16.24 rule 9), and the eligibility
  checked is **Tom's**, which ended on 30 June.
- **November.** Hearth & Hands switches `coordinatorsMayEditOrDeleteEntries` off,
  because its funder requires reported hours to be the volunteer's own
  words. Dee types 09:00–15:00 instead of 09:00–13:00 and submits. Nadia
  opens the queue: the row reads six hours and there is no Edit control on
  it. She rejects with a reason — *"this reads 09:00–15:00; the shift ended
  at 13:00"* — and Dee corrects and resubmits. Nobody but Dee rewrote her
  words, which is the policy working. If Nadia's app had offered the control
  anyway and let her type, the refusal that came back would have to keep her
  text rather than throw it away.

The question was never whether a coordinator may read an entry on their
project, or decide it. It is who may rewrite the claim, and under what
condition the organisation can take that lever away.

**Decision in one line: three sources and one switch — the author by
authorship, an administrator always, and a coordinator holding an active
grant on the entry's project while the organisation's
`coordinatorsMayEditOrDeleteEntries` setting is on. The switch covers the two acts
that change another member's record, editing the entry and deleting it, and
nothing else.**

**The rules.**

1. **One predicate, three sources and a switch.**

   ```
   mayChange(caller, entry) =
        caller is the entry's author
     or caller.role = administrator
     or (active project_coordinators grant on entry.projectId
         and organisation.coordinatorsMayEditOrDeleteEntries)
   ```

   Nobody else. A project-less entry has no project to hold a grant, so it is the author's or an administrator's, exactly as §16.18 already says for approval and D-063 for deletion. The first clause is authorship and needs no grant, no assignment and no setting; the third clause is the *other members'* one, it covers editing and deleting alike, and it is what the project field in rule 10 answers.

2. **Authorship is not a role and does not expire with the assignment.** The
   author reads, edits, deletes and resubmits their own rejected entry for
   as long as the account can sign in — on a project they left years ago, on
   a date inside the assignment they then held. Leaving a project ends the
   assignment and any grant they held; it changes nothing about an entry
   they wrote. D-057 rule 3 allowed the submission after departure; this
   rule allows the correction that follows it.

3. **A coordinator's scope is the entry's project, not the author's current
   assignment.** "Entries belonging to volunteers assigned to a project they
   coordinate" is struck from §15.5.2, and §16.18's read row loses the same
   phrase. Keeping it would have made every entry a departed volunteer
   wrote unreachable by the only people who can review it — which is the
   opposite of what item 14 was asking for.

4. **Administrators always.** The setting governs the coordinator clause and
   nothing else. An administrator's authority is §4.4's: organisation-wide,
   not conditional on a grant, not narrowed per project, and not something
   an organisation can switch off. An administrator who also holds a
   coordinator grant is an administrator for this purpose.

5. **The switch gates the two acts that change another member's record:
   editing an entry and deleting it.** Reading an entry, approving it,
   rejecting it, archiving and restoring a project (D-041), managing
   assignments and editing the project itself are not gated. Approve and
   reject are how an approval policy is honoured at all. Deletion is a
   retraction with a required reason (D-063) rather than a rewrite, which is
   why it was first left outside the switch; it is inside it now, because a
   coordinator who may not rewrite a volunteer's hours should not be able to
   withdraw them either.

6. **One boolean, organisation-wide, default off.**
   `coordinatorsMayEditOrDeleteEntries` is an organisation setting recorded with the
   others — the approval policy (D-045), the self-assignment and
   coordinator-grant settings §15.3.3 and §16.18 describe, and
   `projectCreationRequiresApproval`. It is an administrator operation,
   recorded with the acting user and the time (B11), and it is read on the
   request that needs it rather than copied into a session. There is no
   per-project override in the MVP; that is §17's, not this decision's. One
   switch covers both acts: there is no separate delete setting, because an
   organisation that withholds one withholds both, and a second switch would
   add states for a policy nobody has asked to split. **Amended 27 November
   2026 (§16.37, D-070):** the default is `false`, not `true` — this section
   first recorded it on while the organisation read below already showed
   `false`, and the owner has settled it off. A capability that rewrites or
   withdraws another member's claim is granted, never assumed.

7. **Effective on the next request, never retroactively.** A change never
   revisits an act already taken — the rule D-051 already applies to a role
   change. Entries edited while the setting was on stay edited, with the
   editor's name in the audit trail; nothing is re-reviewed or reverted
   because the switch moved.

8. **A refusal is `403 FORBIDDEN`, and it names the setting.**

   ```
   PATCH /v1/time-entries/6f1c9a3e-…
   ```

   ```
   HTTP/1.1 403 Forbidden
   ```

   ```json
   {
     "error": {
       "code": "FORBIDDEN",
       "message": "Coordinators may not edit another member's entries in this organisation.",
       "details": { "setting": "coordinatorsMayEditOrDeleteEntries" },
       "requestId": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a63"
     }
   }
   ```

   Not `409 INVALID_TRANSITION`: the entry's state is not the problem. Not
   `404`: the coordinator may read the entry. No new code — this is the
   established answer for "authenticated but not permitted on this entry",
   which D-063's table already uses for a coordinator outside the project —
   and `details.setting` is one key on an existing code, the shape D-061 used
   for `changedFields`. The delete route answers identically:
   `POST /v1/time-entries/{id}/delete` is `403 FORBIDDEN` with
   `details.setting` naming the same setting, and the entry is untouched.

9. **A gated edit is never a lost edit.** The server stores nothing; the
   client keeps the typed text on the device and offers the path that
   exists — reject with a reason on a pending entry, or ask the volunteer on
   an approved one. This is D-060's habit applied to a different refusal: a
   refusal that destroys the person's work teaches them to stop trying. A
   gated delete has no draft to keep, but the reason the coordinator typed
   belongs in the message they send to whoever can act.

10. **The capability is published per project, per caller, and it answers
    about someone else's entry only.** The project representation carries
    `canChangeOthersEntries`, which answers exactly one question: *may this caller
    edit or delete an entry on this project that another member wrote?* It is `true`
    for an administrator, `true` for a coordinator with an active grant
    while the setting is on, and `false` otherwise — including for a
    coordinator whose grant has ended, and for a coordinator on a project
    that is not the entry's.

    **It is not a statement about the caller's own entries.** It is `false`
    for an ordinary volunteer on a project they volunteer for, and that fact
    says nothing about entries they wrote: the author clause of rule 1 is
    unconditional, so a volunteer reads, edits, deletes and resubmits their
    own work whatever this field says. A client must never use
    `canChangeOthersEntries` to hide the edit or delete control on a person's own
    entry; it
    decides whether to show the edit and delete controls on **another member's**
    row.

    It folds the grant check in, so the client never re-implements rule 1. It
    is a courtesy for the interface, never the enforcement: a client that
    hides the control still handles the `403`, because the setting can change
    under an open editor.

11. **With the switch off, a wrong approved entry is the volunteer's to fix,
    or an administrator's.** Approve-to-reject is not a transition (D-058),
    and both the edit and the delete are gated, so the paths that remain are:
    the volunteer edits it — a material edit returns it to `pending`, and the
    coordinator then reviews the fix, which keeps their authority over the
    hours — or an administrator edits or deletes it. A claim for work that
    never happened therefore waits for one of those two rather than being
    withdrawn by the coordinator who spotted it. That delay is the setting's
    cost, recorded here rather than engineered away.

12. **A date move is validated against the author's assignment history.**
    §16.24 rule 9 makes every date change a create for validation purposes;
    the eligibility it checks is the assignment of the person the hours
    belong to. A coordinator cannot move a departed volunteer's entry onto a
    date that volunteer was never assigned, even though the coordinator's own
    assignment covers it. Checking the caller's eligibility would pass it.

13. **Departure changes nothing about the entry.** A pending entry stays
    pending and reviewable by the project's remaining coordinators and its
    administrators; an approved entry stays approved; nothing is reassigned,
    auto-approved or auto-rejected when an assignment ends. What happens to a
    departed volunteer's pending *assignment requests* remains §15.12 item
    16's question.

**Amended 26 November 2026, the day it was recorded.** The section first put
the switch around content edits only and left deletion to the coordinator
whatever it said. The owner has since decided that deletion is guarded too —
so the switch covers both ways a coordinator can change someone else's
record, and so a closed editor cannot be routed around by withdrawing the
entry instead. Two names changed with it, because a name that describes less
than the field does is how ambiguity starts: the setting is
`coordinatorsMayEditOrDeleteEntries` (now covering both acts) and the project field
is `canChangeOthersEntries` (now also covering both). The earlier names are
superseded here, in the register and in §17, and nothing else about the
decision moves.

14. **Every change is attributed to the person who made it.** The editor or deleter
    is recorded whichever clause allowed the act (B11), and a coordinator's change
    reaches the volunteer through `GET /v1/sync` — the change is to the
    volunteer's own row, so the feed carries it (D-064 rule 5) — never through
    a copy of privileged data on their phone.

**The shapes.**

The setting, in the organisation read:

```json
{
  "id": "org",
  "name": "Hearth & Hands",
  "settings": {
    "coordinatorsMayEditOrDeleteEntries": false,
    "projectCreationRequiresApproval": false
  }
}
```

The capability, in the project read — one boolean, computed for the caller,
and about other members' entries. This is Dee's view of the pantry she
volunteers for:

```json
{
  "id": "a3f1…",
  "name": "Saturday Pantry",
  "archivedAt": null,
  "canChangeOthersEntries": false
}
```

What it means, per caller, for that same project:

| Caller | `canChangeOthersEntries` | Reading |
|---|---|---|
| Dee, a volunteer there | `false` | she may not edit or delete Tom's pantry entries; her own remain hers (rule 1) |
| Nadia, active grant, setting on | `true` | she may edit or delete Dee's and Tom's pantry entries |
| Nadia, active grant, setting off | `false` | neither, for theirs; she rejects with a reason. Her own entries are unaffected |
| Nadia, grant ended | `false` | neither, for theirs; her own entries are still hers |
| An administrator | `true` | anyone's, always — the setting does not reach the role |

The field never answers "may I edit or delete my own entry", because that
answer is always yes and comes from being its author.

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **Three sources and one switch (recommended)** | Authors keep their record; administrators are never blocked; an organisation can honour a funder's "the volunteer's own words" requirement | Two clauses and a setting on two acts; the client needs the capability to draw both controls |
| Gate every coordination write, including approve and reject | "Coordinators only read" as a complete policy | An organisation with approval on has nobody but administrators who can decide anything, which is not what "don't edit my volunteers' hours" asks for |

| Default the setting on | Makes §15.5.2's long-documented behaviour the rule rather than the exception | The most powerful act in the record — rewriting or withdrawing another member's claim — is on without anyone choosing it, and every organisation that disagrees must find the switch (§16.37 answer 6 defaults it off) |
| Per-project override in the MVP | Matches how projects actually differ — a youth programme and a payroll-funded one | A second source for one capability, a control per project, and a rule for which wins; deferred to §17 |
| A per-entry "nobody may edit this" flag | Consent exactly where the volunteer wants it | A column, a consent screen, a rule for a volunteer who sets it and then leaves, and a per-entry check on every write — for a policy organisations ask for once, not per entry |
| Express it as a role | One word to check | It is not organisation-wide authority, and a grant is per project; §16.18 already spent this argument |

**Accepted costs.**

- **Every entry write consults the organisation row.** The setting is read on
  the request, not carried in a token, because a session outlives it.
- **The interface needs one new field.** `canChangeOthersEntries` must be computed,
  not cached, and a client that ignores it will show controls that refuse —
  correct, but a support question every time.
- **Corrections and retractions slow down when the switch is off.** Both
  pass through the volunteer or an administrator, so a wrong approved entry
  and a claim for work that never happened can sit in the totals until one of
  them acts. That is the point of the setting, and it is the one case a
  coordinator cannot resolve alone.
- **An organisation that flips the switch will see screens change shape
  between launches.** The version guard and the `403` handle it; it is still
  a visible policy rather than an invisible one, which is preferable to a
  rule nobody can point at.

**Left open.** Whether a project may override the organisation setting (and
which wins) — a §17 item, not a gap in this decision; whether entries inside
an already-reported period can be locked against edits or deletion by anyone,
which §16.33 (D-066) records as its own open question rather than deciding
here; whether an administrator using
this authority must give a reason, as deletion requires (today only the audit
row carries it); whether a volunteer may name someone to edit their entries
on their behalf, which the MVP does not have; and §15.12 item 16's remaining
questions about a departure's effect on pending entries and assignment
requests.

**Resolves:** §15.12 item 14, and with it the conflict between §15.5.2's
"volunteers assigned to" and D-051's project predicate — the phrase is struck
in both places, and this decision is what §16.25's "any editor (§15.5.2)",
§16.26's reapproval path and §16.28's stale-write hand-off resolve through.
It confirms D-057 rule 3 from the other side (a departed volunteer may correct
what they wrote), amends D-063 rule 4's coordinator clause so that it answers
to the same setting (the author and administrator clauses there are
unchanged), and constrains §15.12 item 29 (the project representation gains `canChangeOthersEntries`,
which answers about other members' entries only, and the organisation read
carries the setting), B9 (totals count changes made by
anyone this predicate admits, and a gated delete withholds hours the
coordinator cannot withdraw), B11 (one audit row per edit, and the actor for
each setting change) and §16.31 (a coordinator's edit reaches the volunteer
through the feed, not through a stored list).

## 16.33 Reported hours: accepted entries, summed at read time

**Confirmed decision (D-066) — 26 November 2026.**

B9 asked what a reported hour is. The record has used the word "totals" since
§15.6 without defining one: D-059 returns a materially edited approved entry
to `pending`, D-063 removes a deleted entry from "the totals", §16.30 says a
past period can change, and §16.32 now decides who may change what they count.
B17's ceilings, B19's rounding and any export all consume the same number, so
every one of them was inheriting a definition nobody had written.

**The case this protects.** Nadia closes October for a funder on 3 November.

- Three of Dee's 31 October entries were submitted on Sunday night and are
  still `pending`; one October entry was approved and then deleted as a
  duplicated session. The report says **186 hours**: the three unaccepted
  claims are out, and the withdrawn one is out.
- **5 November.** She approves the three and re-runs it: **192**. Nothing was
  edited. The number moved because a total is a statement about what the
  organisation has accepted, not a snapshot of what was typed.
- Her funder's week ends on Sunday. A `groupBy=week` row labelled `2026-10-25`
  covers 25–31 October, exactly the week the funder reports on. Weeks starting
  Monday would split it across two rows and make Nadia explain a boundary that
  is not hers.
- Meanwhile a volunteer adds up her own month from the list screens and gets
  190, because the entry she corrected mid-scroll came back on the next page.
  §16.1's live pages make a client-summed total an estimate; the report is the
  number.

**Decision in one line: an hour is reported when its entry is `approved` or
`not_required` and not deleted; totals are summed at read time from `workDate`
in the organisation's time zone; weeks start on Sunday; and one grouped read
returns `seconds` per group.**

**The rules.**

1. **The counted set is one predicate.** An entry counts when
   `approvalStatus` is `approved` or `not_required` **and** `deletedAt` is
   null. `pending`, `rejected` and deleted entries never count. Nothing else
   — not project, not activity, not how the entry arrived — filters the set.

2. **Why `not_required` counts and `pending` does not.** D-058 created
   `not_required` because "nobody will review it" is not "a person approved
   it"; when approval is off, submission *is* the organisation's acceptance,
   which is what the policy in force at submission said (D-045). A `pending`
   entry is a claim nobody has accepted yet, and counting it produces a total
   that moves when a reviewer merely does their job — the number would change
   without anyone changing the work.

3. **Computed at read time, never stored.** There is no rollup table and no
   cached period. Every writer would otherwise have to invalidate it,
   including the three hardest cases already in the record: a coordinator
   approving somebody else's row (§16.31 rule 3), a deletion that changes a
   period nobody edited this month (D-063 rule 11), and a material edit
   returning an approved entry to `pending` (D-059). The price is that a
   closed period can change; a screen quoting a funder says *as of* and the
   date it was read, rather than presenting itself as a filing.

4. **A period is the entry's `workDate`, in the organisation's time zone.**
   Not `submittedAt`: October's work submitted in November is October's, and a
   period that follows arrival would leave the same hours in two months and
   neither. The organisation row carries the zone (§16.17). There is no
   per-request zone and no per-project zone; a project in another zone is a
   reporting question for later, not a second clock in the contract.

5. **Weeks start on Sunday.** Fixed for the MVP, by the owner's decision of
   26 November 2026 (the recommendation had been Monday). A week is the
   seven days from its Sunday, and a `week` group's `key` is that Sunday's
   date — `2026-10-25` — so the label carries the convention and a client
   never has to know it. ISO week numbers are not used, because ISO weeks
   start on Monday and would label one of our weeks with the number of
   another.

   **This is a reporting convention only.** It fixes how a `week` group is
   cut and nothing else: B17's weekly ceilings must follow the
   organisation's legal or payroll week, which may start on Monday, so a
   limit is never enforced against this Sunday boundary. A weekly cap
   measured on reporting weeks would let the seventh day of a
   Monday-to-Sunday rota fall outside the cap it is measured by.

6. **Seconds are the number.** D-046 makes seconds canonical, so a report
   returns `seconds` and never decimal hours, a rounded figure or a formatted
   string. Rounding for a timesheet or a payroll file is B19's and happens
   once, at export; abbreviating for display is the client's business.

7. **One route, one read.** `GET /v1/reports/hours`, with `from` and `to`
   required, `to` exclusive, both dates in the organisation's zone, and the
   range capped at 366 days. A missing, malformed or over-long range is
   `400 VALIDATION_FAILED` with `details.errors`.

8. **One grouping per request.** `groupBy=project`, `activity`, `volunteer`
   or `week`. Anything else is `400 VALIDATION_FAILED`. Nested groupings —
   project within volunteer, week within project — are not in the MVP: each is
   a second dimension on the same rows, and a client that needs one asks twice
   with different groupings.

9. **A row is `{ key, label, seconds, entryCount }`.** `key` is the project or
   activity id, the volunteer's id, or the week's Sunday date. `label` is the
   project's or activity's current name, or the volunteer's display name,
   resolved at read time — a rename shows up in the next report rather than in
   a stored copy. An entry with no project groups under `key: null` and
   `label: "No project"`, so the rows reconcile to the ledger instead of
   quietly dropping those hours. `entryCount` is the number of entries in the
   row, not seconds and not distinct volunteers.

10. **Order, envelope, and no grand total.** Rows are ordered by `seconds`
    descending, then `key` ascending, in D-040's body under D-054's rules:
    `pageSize` defaults to 50 and caps at 100, the cursor is bound to the
    collection and the filter set (`CURSOR_QUERY_MISMATCH` otherwise), and the
    body carries no `total`. A range total is a second number that can
    disagree with the rows that produce it, and the entry list has none
    either; paging the rows is how a caller sums a range.

11. **What a caller may total follows what they may read** (§16.32, D-065).
    With no filter, a caller gets their own hours. A coordinator gets the
    projects they hold a grant on — every volunteer, and every date, not only
    current assignments. An administrator gets the instance. A `projectId` or
    `volunteerId` outside that scope is `403 FORBIDDEN` (§15.8.9), the same
    answer a filter gets everywhere else; `groupBy=volunteer` is therefore
    a coordinator's and an administrator's view, and a volunteer's own report
    returns the one row that is theirs.

12. **Archived projects and departed volunteers count.** Archival ends
    eligibility for new work, not the work already done (D-042), and a
    volunteer who left still has hours in the ledger. Excluding either would
    shrink a funder's total without anybody deciding that it should.

13. **A report is a read, and it is not the list.** ~~No audit row, no
    notification, no `changeSeq`~~ **Amended 28 November 2026 (D-074, §16.41):**
    the grouped JSON leaves no audit row and returns sums; its CSV
    serialisation returns the entries those sums were taken from and writes
    one audit row before it streams, because it is the point at which the
    record leaves the instance. Neither writes a notification or a
    `changeSeq`, and nothing is cached on a device for later (D-064 rule 9:
    another volunteer's hours are privileged data). The JSON never returns
    entries; drilling into a row goes to `GET /v1/time-entries` with the same
    range and a filter, which is §16.31 rule 11's division between the feed
    and the list applied to totals and entries.

**The shapes.**

```http
GET /v1/reports/hours?from=2026-10-01&to=2026-11-01&groupBy=project
Authorization: Bearer eyJhbGciOi…
```

```json
{
  "items": [
    { "key": "a3f1…", "label": "Saturday Pantry", "seconds": 412200, "entryCount": 31 },
    { "key": "b21f…", "label": "Winter Shelter",  "seconds": 158400, "entryCount": 12 },
    { "key": null,    "label": "No project",      "seconds":  21600, "entryCount":  2 }
  ],
  "nextCursor": null,
  "pageSize": 50
}
```

The same range by week, for the funder whose weeks end on Sunday:

```http
GET /v1/reports/hours?from=2026-10-01&to=2026-11-01&groupBy=week
```

```json
{
  "items": [
    { "key": "2026-10-25", "label": "Week of 25 October 2026", "seconds": 64800, "entryCount": 6 }
  ],
  "nextCursor": null,
  "pageSize": 50
}
```

A filter outside the caller's scope, which is a scope claim and not a lookup:

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "You may not report hours for this project.",
    "requestId": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a63"
  }
}
```

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **Predicate over `approved` and `not_required`, read time, `workDate`, Sunday weeks (recommended)** | One definition every other rule can point at; no rollup to invalidate; a funder's week is a row | A closed period can change, so a quoted figure needs its read date |
| Count `pending` as well | A total matching "everything I logged" | Hours nobody accepted appear in a funder report, and the number drops when a reviewer rejects |
| Count only `approved` | The strictest reading of "checked hours" | With approval off, an organisation's entire ledger reads zero — `not_required` exists for exactly this |
| A stored rollup per period, updated by writers | Cheap reads on a large instance | Every writer must invalidate it, including a coordinator's approval of someone else's row; a missed one is a wrong number with no error anywhere |
| Client-side aggregation from the entry list | No report route | Wrong under live pages, and `pageSize`'s cap makes a month a dozen requests |
| Periods from `submittedAt` | Matches "what arrived this month" | October's work submitted in November falls out of October for ever |
| ISO or Monday-start weeks | One convention with the calendar | Splits the reporting week the setting was asked to express; ISO numbers would label it wrongly |
| A `total` member beside the rows | One number for the range, no paging | A second number that can disagree with the rows; the entry list has none either |
| A per-entry report route | Exact rows the totals came from | It is `GET /v1/time-entries` with a filter, and a second route would drift from it |

**Accepted costs.**

- **A quorum of numbers moves.** Approval, deletion and a material edit all
  change past totals, which is correct and surprising; every screen that
  quotes a figure needs the date it was read.
- **A 366-day cap.** A longer range is `400`, so a multi-year comparison is
  several requests. It bounds the work one request can ask for.
- **`label` is resolved per read.** Two reports run a week apart can label the
  same project differently after a rename, and neither is wrong.
- **A report and a list can differ for seconds.** Under live pages an entry
  submitted between the two reads appears in one and not the other; the report
  is as-of its read, and deduplicating is D-035's client obligation, not a
  total's.

**Left open.** Whether hours inside an already-reported period can be locked
against edits or deletion — the companion of §16.32's left-open item, and the
only thing that would make a quoted figure stable; whether a project may carry
its own reporting time zone; daily and weekly *ceilings* on hours (B17), which
this decision gives a set to measure rather than deciding; decimal hours and
~~boundary rounding at export (B19); and CSV or PDF export, which §16.7
deferred and which would consume this shape~~ — **decided 28 November 2026
(§16.41, D-074):** CSV ships on this route, rounding `hours` once to two
decimals half-up, and PDF does not ship.

**Resolves:** backlog item B9, and §16.30 rule 11's "totals" with it — a past
period can change because it is recomputed from entries, and this decision
says which entries. It settles the "reported hours" language D-059 and D-063
each leaned on, gives B17 one set to measure and B19 exact seconds to round,
and constrains §16.7 (an export ships this predicate and these shapes —
answered by D-074, §16.41), §15.8 (a list still carries no total) and B11
(a JSON report leaves no audit row; its CSV export does, since D-074).

## 16.34 The audit trail: one row per write, and who may read it

**Confirmed decision (D-067) — 26 November 2026.**

B11 asked what the audit trail is. Six decisions already name it as an output
without saying what a row holds: D-043's restore, D-052's erasure, D-059's
material edit, D-063's deletion, D-065's gated change and D-066's exclusion of
reports. A trail written by every one of them and specified by none is a table
that cannot be drafted, an access rule nobody can test, and — because the
record is never deleted (D-052) — a growing pile with no defined shape.

**The case this protects.** A funder's auditor visits in February and asks
what happened to three of Dee's October entries.

- The entry now reads `deletedAt: "2026-11-05…"`, `deletedBy: "n4d1…"` and a
  `deleteReason` — the last write only. It does not say the hours were 7, then
  6; that Nadia approved it on 3 November; or that she deleted it two days
  later, after the funder's period had closed.
- The trail answers with four rows against the same `entityId`, oldest first:
  `created`, `updated` with `{"seconds": {"before": 25200, "after": 21600}}`,
  `approved`, then `deleted` with the reason. Each carries the `requestId` the
  client already saw on the response, so a support question about one tap is
  answered from one column.
- The volunteer who made the entries has since asked to be erased. Her user
  row reads "Former member" (D-052), but the four rows still name her
  `actorId`: the work stays attributable to a person who existed rather than
  to nobody, and the erasure is a fifth row naming the administrator who
  performed it.

**Decision in one line: every accepted write leaves one insert-only row, in
the write's own transaction, carrying who, what, when, on which entity and
which fields moved; actors outlive anonymisation; and one filtered, read-only
collection shows a caller the rows their own read scope already allows.**

**The rules.**

1. **One row per accepted write, in the write's own transaction.** The row is
   committed with the change or not at all, so a trail can neither record a
   write that rolled back nor miss one that committed. There is no after-commit
   hook, no queue and no best-effort write: the cost is one insert on the
   write's path, and the benefit is that the trail and the record cannot
   disagree. **Amended 28 November 2026 (D-075, §16.42):** the import is the one
   accepted write that leaves a single row for the batch instead of one per
   row — it records that a file of entries was imported, by whom, which file and
   how many rows, and does not restate that fact ten thousand times.
   **Amended 28 November 2026 (D-077, §16.44):** the installation is the
   second exception and the narrower one — the rows a bootstrap writes leave
   no entry, because the act has no authenticated caller and a row could only
   name the new administrator as their own creator. The trail on a new
   instance therefore begins with the first act a signed-in person performs.

2. **What a row holds.** `id` (a UUIDv7, minted the way D-053 mints request
   ids), `at`, `actorId`, `entityType`, `entityId`, `action`, `requestId`, an
   optional `reason`, and `changes`. `entityType` is one of `time_entry`,
   `project`, `activity`, `assignment`, `assignment_request`,
   `project_creation_request`, `project_coordinator`, `organisation` or
   `user`. **Amended 29 November 2026 (§16.55, D-088):** `organisation` joins
   them as the eighth, so a settings change has an entity to be filed
   against. **Amended 30 November 2026 (§16.57, D-090):**
   `project_creation_request` joins them as the ninth, so an approval has both
   the decision and the project it produced to be filed under. `requestId` is the same id the caller got
   in `X-Request-Id` (D-053), which is what joins a row to a log line and a
   support report. `changes` holds only the fields the write moved, each as
   `{ "before": …, "after": … }`, with `before: null` on a create and
   `after: null` on a delete: the difference, never a copy of the resource.
   No credential material, no token, no session id and no message body is ever
   recorded. One act writes no values at all: on `erased`, `changes` names the
   fields the erasure destroyed with `before` and `after` both `null`, because
   recording the value the erasure exists to remove would preserve it in the
   one table nothing purges (§16.38, D-071).

3. **Insert-only, and never purged.** Nothing updates a row and nothing
   deletes one — not the API, not a retention job, not an administrator. A
   correction is a later row, which is what makes the earlier mistake still
   visible. Rows live as long as the deployment's record does, which D-052
   already makes indefinite.

4. **Anonymisation keeps the actor.** D-052 anonymises the user row in place;
   it does not reach the trail. `actorId` continues to resolve, to a tombstone
   that reads "Former member" — the one constant §16.38 fixes for it (D-071) —
   so past actions stay attributable. The erasure itself is a row —
   `action: "erased"`, the administrator as actor, the anonymised user as
   entity, and `changes` naming the fields it destroyed with no values —
   because a record whose person disappeared with no trace of the act would be
   the one change the trail could not explain.

5. **Read scope mirrors the entity's read scope.** A caller sees a row when
   they may already read the thing it names: a volunteer sees rows about their
   own entries and their own membership; a coordinator sees rows for the
   projects they hold an active grant on; an administrator sees the instance.
   `user` rows and `project_coordinator` rows for other people are
   administrator-only, except that a coordinator sees grants on their own
   projects. The trail never widens anyone's view: it is the same predicate as
   §16.18 and §16.32, applied to rows rather than entries.

6. **One collection, read-only, and no write route.** `GET /v1/audit-log`
   takes `entityType`, `entityId`, `actorId`, `action`, `from` and `to` (ISO
   8601 instants, `to` exclusive), orders by `at` descending then `id`
   descending, and uses D-054's envelope: `pageSize` defaults to 50 and caps at
   100, the cursor is bound to the collection and the filter set
   (`CURSOR_QUERY_MISMATCH` otherwise), and the body carries no `total`.
   There is no single-row route — drilling into one change is the collection
   filtered by `entityId` and `action` — and no route creates a row, because
   rows are a consequence of writes and never an API's input.

7. **Reads, refusals and replays are not audited.** Lists, reports and a
   `/v1/sync` pull change nothing, change no state and are visible in the
   request log instead (D-053). **Amended 28 November 2026 (D-074, §16.41):**
   the CSV export of a report is the one read that writes a row, because it is
   the point at which the record leaves the instance; the grouped JSON of the
   same data remains unaudited. A `4xx` is a write that did not happen
   (D-060), so it leaves no row. An idempotent replay that returns the earlier
   result (D-055) adds no row either: one accepted write, one row, however
   many times the client sent it.

8. **A fixed action vocabulary.** `created`, `updated`, `deleted`,
   `submitted`, `approved`, `rejected`, `restored`, `archived`, `granted`,
   `revoked`, `erased`, `export`, `import`, `enrollment_issued`, `enrolled`,
   `join_ticket_opened`, `join_ticket_revoked`, `self_registered`,
   `sign_in_requested`, `signed_in`. A client filters on these strings,
   so a new action is a decision and a contract change, never a word a feature
   invents on the way past. `export` and `import` joined on 28 November 2026
   with the report export (§16.41, D-074) and the import (§16.42, D-075);
   `enrollment_issued` and `enrolled` joined the same day with the enrollment
   grant (§16.45, D-078).

**The shapes.**

```http
GET /v1/audit-log?entityType=time_entry&entityId=8c2a…&from=2026-10-01T00:00:00Z&to=2026-12-01T00:00:00Z
Authorization: Bearer eyJhbGciOi…
```

```json
{
  "items": [
    {
      "id": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a63",
      "at": "2026-11-05T16:41:02.118Z",
      "actorId": "n4d1…",
      "entityType": "time_entry",
      "entityId": "8c2a…",
      "action": "deleted",
      "requestId": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a70",
      "reason": "Duplicate of the 31 October session",
      "changes": { "deletedAt": { "before": null, "after": "2026-11-05T16:41:02.118Z" } }
    },
    {
      "id": "0193a0f3-2c44-7a01-9b7e-0f2c8d5e6b11",
      "at": "2026-11-03T09:02:44.006Z",
      "actorId": "n4d1…",
      "entityType": "time_entry",
      "entityId": "8c2a…",
      "action": "approved",
      "requestId": "0193a0f3-2c44-7a01-9b7e-0f2c8d5e6b20",
      "changes": { "approvalStatus": { "before": "pending", "after": "approved" } }
    }
  ],
  "nextCursor": null,
  "pageSize": 50
}
```

A volunteer asking for someone else's entry, which is the ordinary scope
refusal and not a separate audit rule:

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "You may not read this entry's history.",
    "requestId": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a71"
  }
}
```

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **One insert-only row per accepted write, in the transaction (recommended)** | A history that matches the record exactly, one shape for every entity, and one route to read it | One insert on every write's path, and a table that only grows |
| Keep only the fields already on the entity (`deletedBy`, `updatedAt`, `version`) | No second table | The last write only; the approval before the edit, and the edit before the delete, are gone |
| One table per entity type | Columns that fit each entity | Six routes, six access rules and six drafts of the same idea |
| A JSON blob per row with free-text action and message | Any feature can record anything without a decision | Unindexable, unfilterable, and the client parses prose to find an approval |
| Write the row after the commit, from a queue | No insert on the write's path | A crash between the two leaves a change with no record and no error anywhere |
| Delete rows on a retention schedule | A smaller table | The history ends before the record does, which is the one thing an audit trail is for |
| Let volunteers read the whole trail | Transparency | One volunteer reads another's hours, corrections and deletions |
| Audit reads, reports and sync pulls | Complete activity picture | The trail fills with non-changes and stops being a history of the record; the request log already has it |
| Reuse `changeSeq` or `version` as the trail | One number, no second table | The feed is per-caller and entry-only; the trail is per-entity, organisation-wide and must include the erasure |

**Accepted costs.**

- **Every write pays an insert.** The test suite, imports and any bulk
  operation all pay it too; one row per write is the price of the trail being
  true rather than eventual.
- **The table grows for ever.** D-052 already promised the record is kept, so
  this follows from it rather than being a new promise, but it does mean B15
  owes the trail an index and an archival answer eventually.
- **`changes` copies old values.** A corrected typo in a name, an old project
  title or an earlier hours figure stays readable to whoever may read the
  entity. That is the point, and it also means an erasure does not remove a
  former display name that once appeared in a `changes` pair: D-052's
  anonymisation covers the user row, not what the record said at the time. The
  one exception is the erasure's own row, which names the fields it destroyed
  and records none of their values (§16.38, D-071).
- **A deleted entry's history stays readable.** The entry leaves the lists and
  the totals (D-063), but its rows remain, so "deleted" is not "gone" for
  anyone who may read it — which is what makes the deletion reviewable.

**Left open.** Whether an organisation may export the trail as CSV (it would
need no rounding rule, since §16.41's applies only to hours);
whether support may search it by `requestId`, which the field allows and the
filter list above does not yet offer; whether the trail outlives the record on
an organisation-wide deletion, which D-052 says cannot happen through the API;
and whether authentication events (enrollments, failed attempts, session ends)
belong here or stay in the request log — B10 and B14's territory rather than
this decision's.

**Resolves:** backlog item B11. It gives D-043, D-052, D-059, D-063 and D-065
the output each already assumed, makes D-066's "no audit row for a report" a
rule with a reason rather than an aside, and constrains B8 (the audit list uses
the one envelope but its contents and access are this decision's), B10 (a
notification's read state is not an audited write), B15 (two indexes — the
entity's history and the organisation's feed order, both kept in §16.36 — and a
table that is never pruned) and §15.12 item 29 (one route in the inventory: `GET /v1/audit-log`).

## 16.35 Notifications: in-app only, written with the act, and a mailbox of one's own

**Confirmed decision (D-068) — 26 November 2026.**

B10 asked how a notification travels. §15.3.8 fixed who hears about what, and
D-054 (§16.21) had already fixed the list they arrive in. Nothing said how a row
comes into being, whether reading one is a write, what deleting one does, or
whether a mailbox belongs to its reader — so five features would each have
answered it differently: a mailer beside every act, a "mark all read" that
returns rows D-055 rule 9 forbids, and a notification pointing at an entry its
reader may no longer open.

**The case this protects.** Sal asks to join Thursday's pantry shift at 08:50 on
Monday. Approval is required, and three people coordinate that project: Priya,
Nadia and Owen. Each of them has the request in their inbox by 08:50:01 — three
rows, written in the same transaction as the request itself, because a
coordinator told about a request that never existed, or not told about one that
does, is the failure this decision is about. At 09:10 Nadia approves. Sal is
told; Nadia is not told about her own approval, so the inbox she opened to find
Sal's request is not an inbox her own act fills. At 09:20 Owen deletes his copy
of the request notification — it is his, nobody else's, and afterwards it is
gone rather than hidden, because a notification has no history worth keeping.
At 09:21 his phone replays the same delete out of a stale queue and still gets
`204`. At 09:30 Sal's phone is in a tunnel; it does not ask, so it is not told.
At 14:02 he opens the app and the row is there, unread, because a notification
is a record and not a message that was either delivered or lost.

**Rules.**

1. **In-app only, and the app is what asks.** No email, no SMS, no push
   notification and no server-sent stream: the only transport is the persisted
   row and the list route D-054 fixed. The app asks on cold start, on foreground
   resume, on pull-to-refresh and when the screen opens; order, filters and
   paging are §16.21's and are not restated here. Nothing wakes a device, so
   latency is bounded by the next ask — and an unread row survives a lost
   phone, a reinstall and a second device because it lives on the server
   (§15.3.8).
2. **Written in the act's own transaction, one row per recipient, with the
   recipient set resolved at write time.** The approval that moves an entry to
   `approved` inserts its notification in the same transaction: there is no
   mailer, no queue and no reconciliation job, so an approved entry cannot be
   unannounced and a notification cannot describe an act that rolled back. A
   notification belongs to **one** person; four coordinators on a project mean
   four rows, not one shared row with four read flags. Recipients are whoever
   holds the role *at the instant of the write*: a coordinator granted a minute
   later is not told about the request that was already pending — the pending
   queue is that catch-up route — and one removed a minute later keeps the row
   she was already given.
3. **Thirteen types, and an explicit list of what raises nothing.** The
   vocabulary is fixed: `ASSIGNMENT_REQUEST_SUBMITTED`,
   `ASSIGNMENT_REQUEST_WITHDRAWN`, `ASSIGNMENT_REQUEST_APPROVED`,
   `ASSIGNMENT_REQUEST_REJECTED`, `ASSIGNMENT_REQUEST_CANCELLED`,
   `ASSIGNMENT_CREATED`, `ASSIGNMENT_ENDED`, `COORDINATOR_ASSIGNED`,
   `COORDINATOR_REMOVED`, `ENTRY_APPROVED`, `ENTRY_REJECTED`,
   `PROJECT_CREATION_APPROVED` and `PROJECT_CREATION_REJECTED`. A new type is a
   decision, not a string a caller invents. Raises nothing: an advisory overlap
   (D-062), a refused submission (D-059), a report read (D-066), a notification
   read or deleted, a change-feed pull (D-064), the arrival of a project-creation
   request — only its decision is announced (§16.57, D-090) — and, because there
   is no server timer, a timer start or stop (D-048). `message` carries
   human-written text only, which in the MVP means a rejection reason; every
   other type is rendered from the client's own text for that type.
   **Amended 30 November 2026 (§16.57, D-090):** the two creation types join for
   the request an approval turns into a project, and both go to the requester,
   which is why the vocabulary is thirteen.

4. **The actor is never notified of their own act.** Nadia's approval does not
   arrive in Nadia's inbox. This is what keeps a coordinator's mailbox a list of
   things to *do* rather than a log of what they have done, and it is why the
   fan-out in rule 2 excludes the caller before it counts recipients.
5. **Exactly once per act, by a uniqueness constraint.** The row is unique on
   recipient, type and subject: the entry's `id` together with the `version`
   that was approved or rejected, and the request's `id` for the
   assignment-request types and the creation-request types. A retried write is a
   replay and inserts nothing (D-055 rule 4); a
   later approval of the same entry at a higher `version` is a genuinely new act
   and does notify.
6. **Unread is `readAt`, and there is one row per person.** `readAt` is null
   until the person marks it, and the server's instant afterwards; the filter is
   `unreadOnly` (§16.21). One row per recipient is what makes read state
   personal without a receipts table, and deletion personal without touching
   anyone else's copy.
7. **Marking read is a bulk call that returns a count; deleting is the one hard
   delete.** `POST /v1/notifications/read` takes `{"ids": [ …1–100… ]}` or
   `{"all": true}` and answers `{"updated": n}` with no rows (D-055 rule 9).
   Unknown, deleted and other people's ids are skipped, so `updated` may be
   fewer than the ids sent; repeating the call answers `200` with
   `{"updated": 0}`. `DELETE /v1/notifications/{id}` answers `204` with no body.
   **Deletion is a hard delete regardless of any other decision**: the row is
   removed, not marked, because a notification is the one record with no history
   anyone may read — D-052 keeps the record and D-063 marks entries, while this
   row simply goes. Repeating the delete is `204` as well, since there is
   nothing left to report; another person's id is `404 NOT_FOUND`. **A bulk mark-read returns no rows**, so the client sets
   `readAt` locally for display — it knows which ids it sent — and the server's
   value arrives on the next list fetch; read state is display state, not
   business data.
8. **The mailbox is the caller's, and nobody administers it.** Every route is
   scoped to the caller's `sub` as `recipientId`; no route accepts a user id,
   and there is no administrator view — which closes the access half of §15.12
   item 25 (§15.3.8 asked whether administrators may manage another person's
   notifications, and the answer is that they may not). Reads and deletes leave
   no audit row (D-067) and no `changeSeq` (D-064): a mailbox is per-person, and
   putting it in the feed would force the counter onto the one table D-064
   deliberately kept out.
9. **Erasure empties the mailbox; retention is settled elsewhere.** A notification is
   personal rather than organisational, so an erasure under D-052 deletes the
   person's notifications with the rest of their personal data, and no recipient
   id survives. The deletion is not audited row by row: the erasure's single
   row is the record that the act happened, and a per-notification entry would
   copy what she was told into the permanent trail (§16.38, D-071). Automatic retention — how long an unread row lives before it is
   removed — is decided in §16.39 (D-072) and enforced by the sweep in §16.40
   (D-073); this decision set no period, and the one that now exists is a month
   after reading or the organisation's mailbox window, whichever comes first.

**The shapes.** Paths and verbs are illustrative pending §15.12 item 29; the
bodies and status codes are what this decision fixes.

```http
GET /v1/notifications?unreadOnly=true
```

```json
{
  "items": [
    { "id": "5b7c…", "type": "ASSIGNMENT_REQUEST_APPROVED",
      "createdAt": "2026-11-23T09:10:04Z", "readAt": null,
      "entryId": null, "projectId": "a3f1…",
      "assignmentRequestId": "c19e…", "projectCreationRequestId": null,
      "message": null }
  ],
  "nextCursor": "eyJjIjoibm90aWZpY2F0aW9ucyIsImYiOiJ1bnJlYWQiLCJrIjpbIjIwMjYtMTEtMjNUMDk6MTA6MDRaIiwiNWI3YyJdfQ",
  "pageSize": 50
}
```

Marking two of them read, then asking again:

```json
{ "ids": ["5b7c…", "5b7d…"] }
```

```json
{ "updated": 2 }
```

```json
{ "all": true }
```

```json
{ "updated": 0 }
```

Deleting one of his own:

```http
DELETE /v1/notifications/5b7c…
```

```http
HTTP/1.1 204 No Content
```

and the second attempt, or someone else's id:

```http
HTTP/1.1 404 Not Found
```

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "No such notification.",
    "requestId": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a74"
  }
}
```

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **In-app only, rows written in the act's transaction, one per recipient, hard delete (recommended)** | One route the app already has, a mailbox that matches what happened, and a delete that is simply gone | Unseen for hours when the app is closed; rows scale with recipients; no recovery from a delete |
| Email or SMS beside it | Reach outside the app | Deliverability, templates, bounces, unsubscribe, a second copy of one fact to keep in step, and a volunteer's hours leaving the instance |
| Push notifications | A badge that moves without a fetch | Device tokens, a second delivery path with retries and a queue — and the row is still needed, so the email/push shape is additive infrastructure the MVP does not have |
| A mailer job after the commit | No insert on the write's path | A crash between the two leaves an approval with no notification and no error anywhere |
| One shared row with per-person read receipts | Fewer rows | A join table, and every person's read is a write against one row everyone is reading |
| A `deletedAt` tombstone on notifications | Uniform with entries | A hidden column every query must filter, for a row whose history nobody may read |
| A `read: true` flag instead of `readAt` | One boolean to flip | No time, two fields that can disagree, and nothing to order or age by |
| One mark-read route per notification | The simplest single call | Thirty round trips for a screen of thirty unread rows |
| Server-side "mark everything before now" | The client sends no ids | It marks rows the client never saw, and it trusts a client clock |
| Free-text `type` | Any event can be added without a decision | Unrenderable without a lookup table, and a typo becomes a new type |
| Administrator access to another person's mailbox | Support can clear a stuck badge | One person reading another's professional messages, and erasure becomes a second reader's problem |

**Accepted costs.**

- **No push means a notification can sit unseen for hours.** The badge is only
  as fresh as the last ask, and because no list returns a total (§16.21 rule 6)
  it counts what the app has fetched — and the counting endpoint deferred then
  was decided on 28 November 2026 (§16.43, D-076): one caller-scoped route returns
  the unread count beside the other two badges, still only as fresh as the last
  ask.
- **The write path fans out.** Every act that names recipients reads the
  recipient set inside its transaction, and rows scale with recipients rather
  than acts: 43 pending requests across four coordinators is 172 rows.
- **A removed coordinator keeps her rows.** Some of them point at records she
  may no longer read, so the client must handle a `403` or `404` when it follows
  `entryId` or `assignmentRequestId`; a mailbox is what she was told, not what
  she may still see.
- **Late joiners are not backfilled.** A coordinator granted after a request
  arrived learns about it from the pending queue or not at all.
- **A mark-read that returns no rows can disagree for a moment.** The app sets
  `readAt` itself and can differ from the server until the next fetch —
  invisible for a dot, wrong for anything that tried to report on it.
- **A hard delete is irreversible and leaves no trail.** The act's audit row
  survives (D-067) while the notification about it can vanish, so "who was told
  what" is the one question the record cannot answer.
- **Thirteen types and a "raises nothing" list must be kept in step** with §15.3.8; a new event in either place means a new type and a migration.

**Left open.** ~~The retention period and any automatic cleanup (§15.3.8, §15.12
item 25)~~ — settled 28 November 2026 (§16.39, D-072): a read notification is
deleted a month after it is read or at the organisation's mailbox window,
whichever comes first, an unread one at that window, and the mechanism that
enforces both is D-073's (§16.40); whether
`since` and `until` bound `createdAt` or `readAt`, which
§16.21 leaves to the contract; marking a notification unread, deliberately
absent from the MVP; a "seen in the list" state distinct from read; whether
coordinator notifications for approval-free self-service changes are mandatory
or configurable (§15.3.8's optional case, §15.12 item 25's other half); email or
push as a later transport, which would be additive to this row rather than a
replacement for it; whether the counting endpoint in §16.7 carries the unread
figure. Whether an erasure's mailbox deletion is audited is no longer open: it
is not, and the erasure's row is the record that it happened (§16.38, D-071).

**Resolves:** backlog item B10 (§17), and the access half of §15.12 item 25 —
administrators cannot manage another person's notifications. It gives D-054's
"transport must not invent a second list" its answer, gives D-055 rule 9 the
bulk shape it deferred, writes down the "raises nothing" facts D-059, D-062,
D-064 and D-066 each assumed, and constrains B15 (the mailbox order `(recipient_id, created_at desc, id
desc)` and the uniqueness constraint behind rule 5; **§16.36 (D-069) keeps both
and drops the separate unread index**, since `readAt IS NULL` filters rows the
mailbox index has already narrowed to one person) and §15.12 item 29 (the list, the read mark
and the delete, in one collection).

------------------------------------------------------------------------


## 16.36 Schema, migrations and indexes: one anchor, add-only changes, five indexes

**Confirmed decision (D-069) — 27 November 2026.**

B15 was the last item in the backlog and the only one whose subject was not
behaviour but the database underneath it: which engine, how it changes once
real hours are in it, and which indexes exist. Two earlier decisions had
already half-answered it. §16.3 (D-038) rejected storing a derived local date
— "it duplicates the source of truth and can drift from the instant it came
from" — and then, three sentences later, required the schema to index exactly
that derived date. §16.31 (D-064) left "whether the sequence is a table row or
a database sequence, and whether the index is on `(volunteer_id, change_seq)`
or `change_seq` alone" to this decision, along with the mechanism that forces
a re-sync after a restore. §16.29, §16.34 and §16.35 each named the indexes
their own tables need. Left alone, all of it would have been settled by
whoever wrote the first migration, in whatever order the code happened to
need it.

The answer is smaller than the proposal it replaces: **one stored local anchor
instead of a derived date and a derived time, migrations that only add and
fill and remove later, and five indexes, each named to the query it serves.**
Everything else waits for a measurement.

**The case this protects.** Nadia coordinates a pantry with 180 volunteers and
three years of entries — 240,000 rows in `time_entries`. Dee opens her list for
November. The server reads her eleven rows from one index and stops; it does
not read her history, translate timestamps for it, or sort the result in
memory. The page arrives in the time it takes to read eleven rows.

Then, at 02:00 on Thursday, the installer restores Tuesday's backup. Every
phone in the organisation holds a sync cursor pointing at change 91,442 in a
feed that now ends at 89,900. The first phone to ask is told its cursor is
invalid and re-syncs from the beginning; it shows an approval that happened on
Wednesday as pending again, because in this database it has not happened yet.
Without the epoch that cursor would have been honoured, the phone would have
been told "nothing new" for ever, and nobody would have seen an error.

**Decision in one line: PostgreSQL; one `local_anchor` per entry written at
save time; migrations that add, fill and later remove, behind a version guard
and a rehearsed restore; eight performance indexes and seven uniqueness rules — five and four when this was decided, raised by §16.40, §16.45, §16.46, §16.47 and §16.51; and an install epoch in every cursor so a restore is visible to every client.**

**Rules.**

1. **Engine: PostgreSQL, one database per instance.** D-050 makes the
   deployment the tenant, so there is one database per organisation and no
   cross-tenant query to design for. Postgres is chosen for the three things
   this decision actually uses: transactional DDL, so a failed migration leaves
   the schema as it was; `timestamptz` with `AT TIME ZONE`, which is the one
   conversion the record needs and the only place it needs it; and a unique
   index, which is how the mailbox's exactly-once rule (D-068 rule 5) is
   enforced rather than hoped for.

2. **The entry carries one local anchor.** `local_anchor` is a `timestamp`
   **without** time zone: the wall-clock local date and time the work is filed
   under. For a timestamped entry it is `started_at AT TIME ZONE
   organisation.timezone`. For a duration-only entry it is the work date at
   `00:00:00`. It is written by the server in the API business layer, in the
   same statement as the entry's other columns, and is never accepted from a
   client. It is recomputed only when a field it derives from changes —
   `startedAt`, or a duration-only entry's date. There is no `work_date` column
   and no `local_start_time` column: the API's `workDate` is
   `local_anchor::date`, and the ordering time is the anchor itself.

3. **The anchor is a projection, never a source.** Elapsed time comes from the
   instants (D-046); the anchor contributes nothing to `durationSeconds`, to a
   total (§16.33) or to an overlap (§16.29). It is a second copy of one fact —
   the local reading of `started_at` — and the record accepts that copy for one
   reason: a converted value can only be sorted and range-filtered with an
   index if it is already written down. The copy is safe because it has one
   writer (the server), one direction (instant to anchor) and a check: a
   periodic job compares every row's anchor against `started_at AT TIME ZONE
   zone` and reports divergences as defects, exactly as D-046's duration
   invariant does. A client can never write it, so it cannot drift from a
   client's clock.

4. **The time zone is applied at write time and never again.** A change to the
   organisation's time zone applies to entries written afterwards; existing
   anchors keep the local reading they were filed under. This is the opposite
   of what §16.3 accepted before its amendment ("a change of zone reinterprets
   history"), and it is deliberate: an October report must not change because a
   setting was changed in December. The setting stays editable — no lock and no
   "set once" flag — but its effect is now bounded, and the interface must not
   promise that old entries will move.

5. **Every entry query reads the anchor, and there are four of them.** The list
   orders by it and pages on it (§16.3); the date filter is a half-open range
   on it (§15.8.1); the report groups by `local_anchor::date` (§16.33); the
   overlap check scans a volunteer's rows by it (§16.29). Because filtering,
   ordering and paging read the same column, they cannot disagree about which
   date an entry belongs to — the property §16.3 has required since it was
   written, now obtained from one value instead of two derivations.

6. **Migrations add, fill, remove — in three releases.** A column that replaces
   another is added and written in one release, backfilled in that release or
   the next, made `NOT NULL` and indexed once the backfill is clean, and the
   old column is dropped only after no code reads it. Never add and drop in one
   release. A migration that must not run inside a transaction —
   `CREATE INDEX CONCURRENTLY` on a table with rows — is marked as such and run
   alone, outside the wrapper, because Postgres refuses it inside one.

7. **The server refuses to start against a database newer than itself.** The
   installed `schema_version` and the version the code carries are compared at
   boot. If the database's is greater, the server logs one line naming both
   numbers and exits non-zero. It does not guess, and it does not "try anyway".
   Per-instance upgrades (D-050) make this a real state rather than a
   hypothetical: a binary that meets a newer database must fail where an
   installer can see it, not half-read tables whose shape it does not know.

8. **Migrations run at boot, under an advisory lock, one transaction each.** A
   single `pg_advisory_lock` is taken, the applied set is read, pending
   migrations are applied in numeric order, each in its own transaction with
   its number recorded, and the lock is released. Two server processes starting
   at once is the normal case after a restart; the lock makes it one migration
   run. A migration that fails rolls back only itself, and the server exits
   rather than serving a half-migrated schema. **Amended 28 November 2026
   (D-077, §16.44):** the installation command runs this same migrator under
   this same lock, because on a fresh database it runs before the server ever
   starts; and the server refuses to start when the `organisation` row is
   absent, with one log line naming that command — a fresh instance before
   its bootstrap is an install in progress, not a service.

9. **Back up before a migration, and rehearse the restore.** A migration that
   can destroy data — a drop, a narrowing type, a backfill that deletes —
   ships only with a verified restore of the previous release's backup, tested
   on a copy. A green backup job is not verification. There are no
   down-migrations as an obligation (the rejected table says why), and no
   "forward-only" rule either: it cannot be checked, and a forward migration
   can drop a column as easily as a backward one. The real undo is the restore,
   which is why it is rehearsed.

10. **Eight performance indexes and seven uniqueness rules, and no others.** **Amended 28 November 2026 (§16.45, D-078):** `enrollment_grants (code_hash)` is the fifth uniqueness rule, and being the lookup it forces, it adds no performance index.
    Each index is named to the query that forces it; the four unique rows are
    rules the engine enforces, not tuning knobs. **Amended 27 November 2026
    (§16.37, D-070):** the inventory gained three uniqueness constraints when
    the tables were constrained. **Amended 28 November 2026 (§16.40, D-073):**
    the retention sweep reads the whole of `notifications` on every run, so two
    indexes are admitted for a full-table scan rather than a guess about a
    filter — the measurement rule below met in advance, not excepted from.

| Index or constraint | Serves | Why it is forced |
|---|---|---|
| `time_entries (volunteer_id, local_anchor DESC, id DESC)` | the list (§16.3) in both its live and `deleted=true` forms (§15.8.6), the date filter (§15.8.1), the keyset cursor, the report's range (§16.33), the overlap scan (§16.29) | one index answers every read of a person's own rows, in the order and range they are read. It is **not** partial: §15.8.6 exposes `deleted=true`, so the withdrawn-history listing needs the same order over exactly the rows a live-set index would exclude. Carrying them costs almost nothing, because deletion is exceptional (D-063) and every other query simply filters `deleted_at IS NULL` on the rows the index returns |
| `time_entries (volunteer_id, change_seq)` | `GET /v1/sync` (§16.31) | the feed is always one author's rows in one order, deleted rows included; a bare `change_seq` index would read every author's writes and filter them |
| `audit_log (entity_type, entity_id, at DESC, id DESC)` | one record's history (§16.34) | the common question is "what happened to this entry", not "what happened in this organisation" |
| `audit_log (at DESC, id DESC)` | the organisation's trail order (§16.34) | an insert-only table grows without bound; an unfiltered read must not sort it |
| `notifications (recipient_id, created_at DESC, id DESC)` | the mailbox (§16.35, §16.21) | one person's rows, newest first; `unreadOnly` filters rows this index has already narrowed |
| `notifications (created_at)` | the retention sweep (§16.40): the unread clock and the window cap | the sweep reads every notification on every run, so this is a full-table range read rather than a filtered list; without it each daily run scans the largest growing table, at any instance size |
| `notifications (read_at)` **partial** `WHERE read_at IS NOT NULL` | the sweep's read clock (§16.40) | only read rows have that clock, and the partial predicate keeps unread rows — the majority, since most notifications are never opened — out of an index that never needs them |
| `volunteer_assignments (volunteer_id, project_id, starts_on)` | assignment eligibility (§16.51, D-084): every entry create, every date move and every imported row | one volunteer's assignments on one project, read as a date range; without it each check scans the whole table, which is the full-table read D-073 admitted two indexes for rather than a guess at a filter |
| `notifications (recipient_id, type, subject_id, subject_version)` **unique** | exactly once per act (§16.35 rule 5) | the rule is enforced by the engine or it is not enforced. `subject_version` is `0`, never null, for the request types: a unique index treats nulls as distinct, so a null there would let the same request be announced twice |
| `memberships (user_id)` **unique, partial** `WHERE status <> 'removed'` | one live membership per person (§16.37 answer 1) | a removed row is retained (D-052) and a rejoin adds a new one, so the predicate, not the column, is what makes a person have one membership at a time |
| `users (lower(email))` **unique, partial** `WHERE anonymised_at IS NULL` | a real address is never blocked by an anonymised placeholder (D-052's accepted cost) | case-folded because the same address in two cases is one address; partial because the placeholder must be allowed to repeat |
| `assignment_requests (volunteer_id, project_id)` **unique, partial** `WHERE status = 'pending'` | at most one pending request per person per project (§16.37 answer 7) | a double tap or a replayed queue must resolve to one request a coordinator can decide once; resolved rows stay outside the predicate so history accumulates |
| `enrollment_grants (code_hash)` **unique** | redeeming an enrollment grant (§16.45, D-078) | the column holds an HMAC of a twelve-character code; without the rule two grants could collide and the second would be unredeemable, and because the unique index is also the lookup it needs no separate performance index |
| `access_requests (request_token_hash)` **unique** | both lookups of a request — the status poll and the session collector — and nothing else (§16.47, D-080; §16.49, D-082) | the token is a capability held by one phone for one request; two rows sharing a hash would mean one phone could collect another's session. Unique also makes the poll and the collector lookups, so neither adds a performance index: `GET /v1/auth/access-requests/{id}` and `POST /v1/auth/access-requests/{id}/session` read the same row by the same path |
| `join_tickets (code_hash)` **unique** | opening a join ticket, and every scan of it (§16.46, D-079) | one ticket is one door, and two doors with the same hash would mean the second admits nobody. Being both the rule and the lookup, it is the sixth uniqueness rule and adds no performance index |

**Amended 28 November 2026 (D-079, §16.46):** `join_tickets (code_hash)` is the
sixth uniqueness rule. The table above is thirteen rows; the performance count
stays seven, because the new rule is the lookup and no other read of a ticket
exists. **Amended 28 November 2026 (D-080, §16.47):** `sign_in_requests
(request_token_hash)` is the seventh and the table is fourteen rows, still with
the performance count unchanged, for the same reason. **Amended 28 November 2026
    (D-082, §16.49):** that index is now the lookup for two calls, not one — the
    status poll and the session collector of the same request — so the two calls read
    one row by one path and the inventory does not move. **Amended 28 November 2026
(D-082, §16.49):** `sign_in_requests` is renamed `access_requests`; the rename
adds no rule and no index, so the inventory stays at seven and fourteen.

**Amended 29 November 2026 (D-084, §16.51):**
`volunteer_assignments (volunteer_id, project_id, starts_on)` is the eighth
performance index — one volunteer's rows on one project, read as a date range on
every entry write and every imported row. The inventory is eight performance
indexes and seven uniqueness rules.

11. **What is deliberately not indexed.** `hasConflict` and `conflicts`
    (§16.29) are computed by comparing pairs of rows; no column exists to
    index and none is added. The coordinator's pending queue filtered by
    project is left out until it is measured — it is a filter over rows already
    scoped to a handful of projects, and an index now would be a guess carrying
    a write cost on the busiest table. **Amended 28 November 2026 (§16.43,
    D-076):** the counts that summarise a queue run on this same scan and add
    no index; the two queue counters count exactly the lists this rule declines
    to index. The users list's prefix filter (§16.21)
    scans one organisation's members, hundreds at most. Reports have no rollup
    table and no index beyond the anchor range (§16.33). The `deleted=true`
    listing is served by the anchor index with a filter on the rows it returns,
    not by a second index on the withdrawn set; if that listing ever grows large
    enough to matter, a partial index `WHERE deleted_at IS NOT NULL` is the
    measured addition, and rule 10's test is what would admit it. **Further
    indexes are admitted by a measurement, not by taste:** the query plan showing a
    sequential scan at a named row count, and one sentence on what the extra
    index costs every write. That rule is what keeps the performance inventory at
eight.

12. **The cursor carries an install epoch.** D-037's payload gains `e`: an
    integer held beside the change counter and bumped whenever the database is
    restored from a backup, rebuilt, or replaced by an import (D-036). **Amended 28 November 2026 (§16.42, D-075):**
    the MVP's import only inserts, and inserted rows take new `change_seq`
    values, so an existing cursor picks them up rather than missing them — no
    bump. Only a restore rewinds the counter, so the bump follows a restore, or
    a future import that rewrites or deletes, which this one never does. A cursor
    whose `e` differs from the current value is refused as `400
    INVALID_CURSOR`, and the client restarts — for `/v1/sync`, that is a first
    sync. Without it a restore rewinds `change_seq`, and a phone holding a
    cursor from after the restore is told "nothing new" for ever, with no error
    anywhere. It is the only server state a cursor depends on, and it is one
    integer per installation, not one per token. Rejected: comparing the
    cursor's position with the highest number in the feed, which cannot work
    for the list cursor (an anchor is not a counter) and would fail silently
    for the feed one.

13. **Transactions: the decisions already name which writes are one.** An entry
    write and its `change_seq` (D-064 rule 1); an entry write and its audit row
    (D-067 rule 1); an act, its notification rows and its audit row (D-068 rule
    2); a deletion, its audit row and its `changeSeq` (D-063, D-067). This
    decision adds no transaction boundary and no isolation level: read
    committed, with the counter row's update serialising entry writes as D-064
    already accepted. Concurrency is guarded by `version` (D-049), not by
    locking a row a person is editing.

**The shapes.** Column and index definitions, illustrative in naming and exact
in intent.

```sql
-- The instance's counters, in one row. D-064's "a row, not a clock".
CREATE TABLE instance_state (
  only_row        boolean PRIMARY KEY DEFAULT true CHECK (only_row),
  schema_version  integer NOT NULL,
  change_seq      bigint  NOT NULL,
  cursor_epoch    integer NOT NULL
);

-- The anchor. work_date and local_start_time are gone: workDate is its date.
ALTER TABLE time_entries
  ADD COLUMN local_anchor timestamp NOT NULL;   -- local wall clock, no zone

-- Not partial: the live list and §15.8.6's `deleted=true` listing are the same
-- order over the same rows, and a live-set predicate would make one of them
-- lose the index.
CREATE INDEX time_entries_owner_anchor
  ON time_entries (volunteer_id, local_anchor DESC, id DESC);

CREATE INDEX time_entries_owner_change
  ON time_entries (volunteer_id, change_seq);

CREATE INDEX audit_log_entity
  ON audit_log (entity_type, entity_id, at DESC, id DESC);

CREATE INDEX audit_log_feed
  ON audit_log (at DESC, id DESC);

CREATE INDEX notifications_mailbox
  ON notifications (recipient_id, created_at DESC, id DESC);

CREATE UNIQUE INDEX notifications_once
  ON notifications (recipient_id, type, subject_id, subject_version);
  -- subject_version is 0 for the request types: a unique index treats nulls
  -- as distinct, and a null would defeat exactly-once.
```

The two reads that matter, with the index each one uses:

```sql
-- The list, the date filter and the cursor, in one index scan.
SELECT …
FROM time_entries
WHERE volunteer_id = $1
  AND deleted_at IS NULL                              -- a filter, not an index predicate
  AND local_anchor >= $2 AND local_anchor < $3        -- half-open, inclusive dates
  AND (local_anchor, id) < ($4, $5)                   -- the cursor; omitted on page one
ORDER BY local_anchor DESC, id DESC
LIMIT $6;

-- The withdrawn listing (§15.8.6, deleted=true): the same index, the same
-- order, the other side of the predicate.
SELECT …
FROM time_entries
WHERE volunteer_id = $1 AND deleted_at IS NOT NULL
ORDER BY local_anchor DESC, id DESC
LIMIT $2;

-- The feed.
SELECT …
FROM time_entries
WHERE volunteer_id = $1 AND change_seq > $2
ORDER BY change_seq
LIMIT $3;
```

A cursor's payload, as D-037 defines it and this decision extends it:

```json
{ "v": 1, "k": ["2026-11-21T10:00:00", "2b7d5c1e-…"], "q": "…", "e": 4 }
```

**Adding a column to a table that already has rows.** The anchor is the first
migration this project will actually run against real hours, so it is the
worked example:

- **Release N.** Add `local_anchor` as nullable. Every write path sets it —
  create, edit, import — in the same statement as the fields it derives from.
  Backfill existing rows in batches, newest first, so the busiest data is
  correct first. Serve reads from the old derivation while the backfill runs.
- **Release N–N+1.** Add the comparison check (anchor against the instant,
  §16.36 rule 3) and run it until it reports nothing. Set `NOT NULL`. Build
  `time_entries_owner_anchor` with `CREATE INDEX CONCURRENTLY`, in its own
  non-transactional migration. Switch the list, the filter and the cursor to
  the anchor.
- **Release N+2.** Drop `work_date` and `local_start_time`, after a release in
  which no code read them and no query named them. Not before.

That is the whole rule 6, applied. The two intermediate releases are the price
of never having a window in which the system has neither a working old path
nor a complete new one.

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **One stored anchor, written at save time (recommended)** | One sort key, one filter, one cursor element, one index; ordering stops depending on the zone setting after the fact | One extra column on the busiest table; a copy that needs a check; a zone change does not move history |
| Deriving the date and time at read time, with an expression index | Nothing extra stored | Every query carries the expression; a functional index pins the zone as a literal and must be rebuilt when the setting changes; duration-only entries have no instant to convert, so a `COALESCE` and a second expression are needed anyway; the cursor is three parts; two entry kinds in every clause. This is what §16.3 originally required while rejecting the stored copy |
| Two stored columns, `work_date` and `local_start_time` | Each readable alone; the date sorts without a cast | One fact in two columns, which can disagree; a `COALESCE` in the ordering and the cursor; a start-of-day sentinel every query must remember |
| A generated column | No writer can forget to set it | The zone is part of the definition, so a zone change rewrites every row at once — the reinterpretation rule 4 exists to prevent — and the column still has to be indexed separately, so nothing is saved over writing it in the API layer |
| SQLite | One file, an easy install | One writer at a time, backup-while-running becomes the installer's problem, and neither the advisory lock nor the server's multi-process deployment survives |
| A full per-table index inventory, written now | No query is ever slow | Every index taxes the busiest table's writes, and most would answer questions nobody has asked |
| A separate index for `readAt IS NULL` | An unread count could seek | The mailbox index already narrows to one person's rows; a second index on a table written once per act buys a filter over tens of rows |
| A down-migration for every change | A script to run | Doubles the work to write and test; a drop or a narrowing cannot be reversed by any script; the restore is the real undo, so the restore is what gets rehearsed |
| A house rule that migrations are forward-only | Sounds prudent | Nothing checks it, and a forward migration can delete a column as easily as a backward one |
| A database sequence for `change_seq` | No row to update | Gaps on rollback, and no commit order: two writers can take 5 and 6 and commit 6 first, so a reader that sees 6 never sees 5 |
| Indexing the feed on `change_seq` alone | One index for every author | Every read scans other authors' writes and filters them out |
| Client-side detection of a restore | No server state at all | A client cannot tell "nothing new" from "history rewound", which is precisely the failure being prevented |

**Accepted costs.**

- **The anchor is a copy, and copies drift.** Accepted with one writer, one
  direction and a comparison job. A divergence is a defect with a named cause,
  not an accepted state.
- **A time zone change leaves history where it was filed.** Correct for
  reporting, and surprising the first time an administrator changes the setting
  and old entries do not move.
- **A timed entry at exactly `00:00:00` local ties with a duration-only entry
  on that date.** The entry ID separates them. It is the only place the two
  kinds of entry are not ordered apart, and it is what a single sort key costs.
- **The overlap check scans a volunteer's rows.** It reads by
  `(volunteer_id, local_anchor)` and applies an interval predicate on the
  instants, because no interval index is built. At a few hundred rows per
  person this is invisible; at a hundred thousand it would need a different
  structure, and rule 11's measurement is how that would be found.
- **Two indexes on the hottest table.** Every entry write maintains both. That
  is the price of the list and the feed, and it is paid on the write that
  already takes the counter row.
- **A restore makes every active client re-sync once.** One route, its own
  history, no data lost — and a visible pause rather than a silent wrong
  answer.
- **An index on a populated table is an operational step, not a boot step.**
  `CREATE INDEX CONCURRENTLY` is slower, runs outside the migration
  transaction, and can be left invalid by a failure, which the installer must
  notice and retry.

**Left open.** ~~The table-by-table DDL beyond the columns named here~~ —
enumerated in §16.37 (D-070), which also adds three uniqueness constraints to
rule 10's inventory; whether an entry's anchor also keeps the zone name it was
written under, so a time zone change can be explained years later (a fourth
small column, and adding it later is a fill-only migration); whether
`time_entries` should be partitioned by year at some row count; backup cadence,
backup retention and off-instance copies (§15.12 item 31, operational); whether
the pending-queue and users-list indexes earn their place once there is
production-shaped data (rule 11 is the test); and whether an import (D-036)
preserves the source's anchors or re-derives them in the target's zone —
preserving is the default, because it cannot invent history, and the import
now answers it: an imported row's anchor is re-derived in the organisation's
time zone, because a CSV carries no source zone (§16.42, D-075).

**Resolves:** backlog item B15 (§17) — database engine, migrations and index
strategy — and with it the implementation question D-038 left standing. It
amends D-038 in two places (a stored anchor instead of a read-time derivation;
the zone applied at write time instead of reinterpreting history) and amends
D-037 twice (`k` is two parts, and the payload gains `e`). It answers D-064's
two left-open questions — a row rather than a sequence, and
`(volunteer_id, change_seq)` rather than `change_seq` alone — and supplies the
restore mechanism that decision assigned here. It sizes the overlap scan D-062
called "B15's index", keeps D-067's two audit indexes and D-068's mailbox order
and uniqueness constraint, and drops the separate unread index D-068 assumed
(it filtered rows the mailbox index had already found). It settled the engine,
column and index halves of §15.12 item 28; §16.37 (D-070) closes the item with
the table-by-table constraints.

------------------------------------------------------------------------


## 16.37 The tables and their constraints: eight answers, and what the engine holds

**Confirmed decision (D-070) — 27 November 2026.**

§16.36 settled the engine, the anchor, the migration habit and five performance
indexes, and said in as many words that "the table-by-table DDL beyond the
columns named here … belongs to §15.12 item 28 and is not enumerated here".
Item 28 asks for three things and had one and a half: the schema (a third), the
constraints (nothing), and the transaction requirements (D-069 rule 13). What
was left is the part a first migration would otherwise invent at whatever
moment the code needed a column: which columns may not be null, which pairs
must agree, which rows may coexist, and which of the record's rules the
database can hold on its own.

Eight questions were open when this was taken up, and the owner answered all
eight in one pass: what a membership's status may be, whether a project's name
must be unique, what a coordinator's authorization actually is, whether an
entry stores its project, what the coordinator edit switch defaults to, how
many pending assignment requests one person may have on one project, what the
entry's free-text field is called, and when anonymisation gets a second look.

**The case this protects.** Hearth & Hands is three years old. An
administrator imports a mailing list and half the rows are people who already
have accounts. Two volunteers on a flaky connection each send the same
assignment request twice, and the coordinator's queue shows four rows for two
people. A restored backup leaves a grant whose `ended_by` is set and whose
`ended_at` is not. Marisol is erased, and the placeholder address written over
hers must not collide with a real volunteer who later joins. None of these
is a validation rule the API can be trusted to remember in every route: they
are shapes. Either the database refuses the state or it keeps it for ever, and
the difference is decided here, once, rather than in whichever handler was
written last.

**Decision in one line: eight answers — a membership's status is `active`,
`inactive` or `removed`; a project's name need not be unique; a coordinator is
a grant and never an assignment type; `time_entries` stores no `project_id`
because its activity is its project claim; the coordinator edit switch defaults
off; one person may have one pending assignment request per project; the
entry's field is `notes`; and anonymisation is handed to a review of its own —
and, from those answers, the table-by-table constraints, with the engine
holding the ones it can and each one it cannot named and checked somewhere
else.**

**The eight answers.**

1. **A membership's status is one of four values: `active`, `inactive`, `pending`,
   `removed`.** `active` is a membership in force: it authenticates and acts
   within its role. `inactive` is a membership that exists and confers
   nothing — the value a suspension would use if §15.2.1's deferred
   feature ever ships. `removed` is a membership that has ended, by departure
   or by erasure (D-052 rule 1): the role closes, the grants end, every active
   assignment ends at the same instant (§16.53, D-086), the sessions stop being
   usable, and the row stays. There is no separate `pending` flag: `pending` is a status value
   (D-079, §16.46), set by a registration and left by an approval, which is a
   transition from `pending` to `active` — never from `inactive`, which stays
   the suspension state. The membership's `joined_at` says when the row
   appeared, and approval does not rewrite it.
   Because a removed membership is retained and rejoining creates a new one
   (D-052), the uniqueness rule is partial — **at most one non-removed
   membership per person** — and the role lives on the membership, where §3.3
   put it, not on the user row.

2. **Anonymisation is handed to its own review, and nothing about it is
   changed here.** This decision records the handover rather than the answer:
   D-052's trade — keep the hours, destroy the identity — has not been argued
   against its alternatives since it was taken, and the record already shows
   two signs of that. The anonymised person was called "Former volunteer" in
   §16.19 rule 2 and "Former member" in §16.34 rule 4, and no decision chose
   between them; and the export D-052 publishes carried a membership `status`
   that, until answer 1, had no value list to draw from. The review that
   follows this section takes up what anonymisation protects, what it fails to
   protect, what the replacement name should be, and whether the erasure's
   mailbox deletion (which D-068 says is not audited) should stay unaudited.
   The two names and the export's status were left exactly as they were until
   then, deliberately, rather than half-fixed there.

   **Taken up 28 November 2026 (D-071, §16.38):** the review ran. The name is
   "Former member" in both sections, the address is one sentinel, the mailbox
   question is answered, and the export's `status` draws on answer 1. This
   answer was a handover, and §16.38 is its receipt.

3. **A project's name need not be unique.** Two projects in one organisation
   may share a name, and the database has no constraint against it. Names are
   for people, not for lookup: every route addresses a project by id, the
   archive and restore acts take an id, and the two "Saturday Pantry" rows a
   real organisation keeps — one for the pantry, one for its deliveries — are
   distinguished by their activities, not their labels. A unique index here
   would force an administrator to rename a project to satisfy a constraint
   nobody asked for, and the failure would arrive as a `409` on a rename rather
   than as a duplicate anybody minded. Emptiness is still refused:
   `CHECK (length(btrim(name)) > 0)`.

4. **A coordinator is a grant, not an assignment type.** D-051 has said this
   since it was written, and two older lists still said otherwise: §5.1's
   assignment record preserved "the assignment type or role, distinguishing
   volunteer and coordinator assignments", and §15.3.6 repeated it. Both are
   corrected. There is one kind of assignment — a volunteer assigned to a
   project — and coordination is a `project_coordinators` row with
   `granted_by`, `granted_at` and `ended_at` (D-051). The two histories are
   retained the same way (ended, never deleted), and they are two tables
   because they answer two questions: who was on the project, and who
   authorized work on it.

5. **`time_entries` stores no `project_id`.** An activity belongs to exactly
   one project (`activities.project_id` is `NOT NULL`), so an entry's project
   is its activity's project, and a second column would be a copy that can
   disagree with the row it copies. This is the same argument D-069 made
   against a derived `work_date` and in favour of one anchor: one claim, one
   place. It also removes a whole class of bad state — an entry whose
   `project_id` names one project and whose `activity_id` belongs to another —
   and with it the composite `(project_id, activity_id)` foreign key that
   would otherwise have been needed to prevent it. `projectId` stays in every
   read shape and in the `projectId` list filter, derived through the activity;
   it is not accepted in a create or edit body, where the activity is the only
   claim the client makes. A project-less entry has no activity at all and
   carries `activity_description` instead, which is why the two are exclusive
   and one of them is required.

6. **The coordinator edit switch defaults off.** §16.32 rule 6 recorded it as
   "default on", and the organisation read in the same section already showed
   `false`. The owner has settled it on the side the record was displaying: a
   new instance does not let a coordinator rewrite or withdraw another
   member's hours until an administrator turns it on. The reasoning that once
   argued for on — that it makes §15.5.2's long-documented behaviour the rule
   rather than the exception — is now the cost rather than the benefit: the
   capability is powerful, it is the only one in the record that lets one
   person rewrite another's claim, and a default that has to be switched off
   is a default nobody chose. §16.32 is amended in both places.

7. **At most one pending assignment request per person per project.** A
   partial unique index on `(volunteer_id, project_id) WHERE status =
   'pending'` makes a double tap, a replayed offline queue and two open
   screens resolve to one row: the second insert fails and the API answers
   with the existing request (D-055's replay shape) rather than creating a
   duplicate for a coordinator to decide twice. Resolved and withdrawn
   requests are outside the predicate, so history accumulates as §15.3.5 and
   §15.3.6 require, and a person refused once may ask again.

8. **The entry's free-text field is `notes`.** D-049's create example sent
   `note` while every other mention — D-054's register line, D-059's
   materiality table, D-052's export — used `notes`. The field is `notes`
   everywhere: one spelling, one column, no alias.

**The constraints, table by table.** "The engine holds" is what a `CHECK`, a
`UNIQUE`, a `NOT NULL` or a foreign key enforces on every write, including one
made by a migration, a console or a future route nobody has written yet.

| Table | Columns fixed here | What the engine holds | Why |
|---|---|---|---|
| `organisation` | `only_row`, `name`, `timezone`, the settings of D-045 and §15.3.3, `coordinators_may_edit_or_delete_entries`, `project_creation_requires_approval` | single row (`only_row` primary key with `CHECK (only_row)`); both settings `NOT NULL DEFAULT false` | one instance is one organisation (D-050); a setting that is null has no meaning, and answer 6 fixes one of the two defaults. The row is written by the installation (§16.44, D-077) and never seeded by a migration, so `name` and `timezone` are the operator's answers rather than a guess |
| `users` | `id`, `email`, `display_name`, `anonymised_at` | partial unique on `lower(email) WHERE anonymised_at IS NULL`; `display_name` not empty and at most 100 characters; `email` at most 254 characters (§16.54, D-087) | D-052's accepted cost, now enforced: an anonymised placeholder can never block a real address — it is the constant `erased@invalid` (§16.38, D-071) — and two live accounts cannot share one |
| `memberships` | `id`, `user_id`, `role`, `status`, `joined_at`, `removed_at` | `role IN ('volunteer','administrator')`; `status IN ('active','inactive','pending','removed')`; `removed_at` set exactly when `removed`; partial unique `(user_id) WHERE status <> 'removed'` | answer 1: one live membership per person, and a rejoin after removal; a `pending` row counts as live, so one person cannot hold two applications at once |
| `projects` | `id`, `name`, `created_by`, `archived_at` | `name` non-empty; no uniqueness | answer 3 |
| `project_creation_requests` | `id`, `requested_by`, `name`, `status`, `requested_at`, `decided_at`, `decided_by`, `project_id` | `status IN ('pending','approved','rejected','withdrawn','cancelled')`; `(status = 'pending') = (decided_at IS NULL)`; `decided_at` and `decided_by` set together; `project_id` set exactly when `approved`; `name` non-empty; `requested_by` and `decided_by` foreign keys `RESTRICT`; no uniqueness | §16.57 (D-090): the intention to create a project, held apart from the project itself, so `projects` gains no state. The status shape is assignment requests' (§16.52, D-085), `project_id` is what the approval produced, and the absent uniqueness lets one person ask for two projects at once |
| `activities` | `id`, `project_id`, `name`, `archived_at` | `project_id NOT NULL`; `name` non-empty | this `NOT NULL` is what lets `time_entries` drop `project_id` (answer 5) |
| `project_coordinators` | as D-051 already fixed them | partial unique `(project_id, user_id) WHERE ended_at IS NULL`; `ended_at` and `ended_by` set together; `granted_at <= ended_at` when ended | one active grant per person per project, and a grant that cannot claim to have ended without saying who ended it |
| `volunteer_assignments` | `id`, `volunteer_id`, `project_id`, `started_at`, `ended_at`, `ended_by`, `starts_on`, `ends_on` | both foreign keys `RESTRICT`; `ended_at` and `ended_by` set together; `ends_on` set exactly when `ended_at` is; `ends_on >= starts_on`; `ended_at >= started_at`; no overlap rule | §16.51 (D-084) fixes the types the shape was waiting on: the instants are the boundary and the acts that wrote it, the dates are their organisation-zone projections frozen at write, and eligibility compares the entry's frozen work date to them. Overlap stays permitted, so an active assignment and a new one may cover the same day. **Amended 16 December 2026:** the read shape carries every column — `id`, `volunteerId`, `projectId`, `startedAt`, `startsOn`, `endedAt`, `endsOn` and `endedBy` (§16.51 rule 10). |
| `assignment_requests` | `id`, `volunteer_id`, `project_id`, `status`, `requested_at`, `decided_at`, `decided_by` | `status IN ('pending','approved','rejected','withdrawn','cancelled')`; `(status = 'pending') = (decided_at IS NULL)`; `decided_at` and `decided_by` set together; partial unique `(volunteer_id, project_id) WHERE status = 'pending'` | answer 7, plus a decision that cannot be undated. A withdrawal stamps both fields with the volunteer, because a null there would read as "never decided"; a cancellation stamps them with the act that archived the project or ended the membership (§16.52, D-085), so the fifth status cannot be mistaken for the volunteer's own withdrawal |
| `time_entries` | `id`, `volunteer_id`, `activity_id`, `activity_description`, `started_at`, `ended_at`, `duration_seconds`, `local_anchor`, `notes`, `approval_status`, `submitted_at`, `approved_at`, `rejected_at`, `reviewed_by`, `rejection_reason`, `deleted_at`, `deleted_by`, `delete_reason`, `change_seq`, `version` | the five groups of checks below | the entry is where the record's rules meet, and none of them may depend on a route remembering |
| `notifications` | `id`, `recipient_id`, `type`, `subject_id`, `subject_version`, `created_at`, `read_at` | `type` in D-068's thirteen; unique `(recipient_id, type, subject_id, subject_version)`; `recipient_id` foreign key `RESTRICT` | exactly once per act (D-068 rule 5), and a mailbox that cannot outlive the person it was addressed to |
| `audit_log` | `id`, `at`, `actor_id`, `entity_type`, `entity_id`, `action`, `request_id`, `reason`, `changes` | `entity_type` in D-067's nine; `action` in D-067's eleven plus `export`, `import`, `enrollment_issued`, `enrolled`, `join_ticket_opened`, `join_ticket_revoked` `self_registered`, `sign_in_requested` and `signed_in` — twenty in all (§16.34 rule 8); `actor_id` foreign key `RESTRICT`; **no** foreign key on `entity_id`; `UPDATE` and `DELETE` revoked from the application role | insert-only is a privilege, not a promise (D-067 rule 3); the entity id is polymorphic, so no key can hold it |
| `sessions` | as §16.23 sketched them | `user_id` foreign key `RESTRICT`; `revoked_at` as a tombstone; no membership check | a session outlives nothing and ends its own way; whether the membership is still active is a per-request check, not a column |
| `enrollment_grants` | `id`, `user_id`, `issued_by_user_id`, `code_hash`, `created_at`, `expires_at`, `consumed_at`, `attempt_count`, `redeemed_device_label`, `redeemed_issued` | unique `code_hash`; both user columns foreign key `RESTRICT`; `expires_at > created_at`; `attempt_count` between 0 and 5; `redeemed_device_label` only where `consumed_at` is set | the row is a credential in transit (§16.45, D-078), so the engine holds its shape: a hash cannot repeat, the window must run forwards, and a grant cannot claim more attempts than the five that void it. What it cannot hold — that redemption consumes the row exactly once, and that an expired grant is refused — belongs to the redeeming statement, which does both in one transaction. **Added 1 December 2026 (§16.45 rule 4):** the session body a redemption produced is kept in `redeemed_issued` beside the label that asked for it, for the 120 seconds in which a lost reply may be retried; `consumed_at` is the clock that bounds them and no index reads either column, so the inventory is unchanged |
| `join_tickets` | `id`, `purpose`, `issued_by_user_id`, `code_hash`, `created_at`, `expires_at`, `max_uses`, `used_count`, `revoked_at`, `admitted_address`, `admitted_issued`, `admitted_at` | `purpose IN ('join','sign_in')`; unique `code_hash`; `issued_by_user_id` foreign key `RESTRICT`; `expires_at > created_at`; `max_uses` between 1 and 100; `used_count` between 0 and `max_uses`; `revoked_at` only ever set forwards; `admitted_issued` only where `admitted_at` is set | the row is a door, not a credential (§16.46, D-079): a hash cannot repeat, the window must run forwards, and the counter cannot claim more admissions than the headcount. What it cannot hold — that a use is counted in the statement that mints the person — belongs to the claim transaction. **Added 2 December 2026 (§16.46 rule 4):** the session body an admission produced is kept in `admitted_issued` beside the address that asked for it in `admitted_address`, for the 120 seconds in which a lost reply may be retried; `admitted_at` is the clock that bounds them and no index reads any of the three, so the inventory is unchanged |
| `access_requests` | `id`, `intent`, `ticket_id`, `user_id`, `email`, `device_label`, `request_token_hash`, `match_code`, `created_at`, `expires_at`, `decided_at`, `decided_by_user_id`, `status`, `completed_issued`, `completed_at` | `intent IN ('sign_in','rejoin','sign_up')`; unique `request_token_hash`; `ticket_id` and `user_id` foreign key `RESTRICT`; `status IN ('pending','approved','denied')`; `decided_at` and `decided_by_user_id` set together; `match_code` four digits; `ticket_id` and `match_code` null together; `completed_issued` only where `completed_at` is set | the row is a request, not a session (§16.47, D-080; §16.49, D-082): the token names one phone, the match code names one row to a human **and exists exactly where there is a room to compare it in**, and a decision cannot be undated or attributed to nobody. **Added 2 December 2026 (§16.49 rule 6):** `completed_issued` holds the session body a completed collection or registration produced, for the 120 seconds in which a lost reply may be retried; `completed_at` is the commit's clock, which is not `decided_at`; the spend does not clear `request_token_hash`, which stays the row's lookup for its poll and its replay until rule 7 deletes the row, and no index reads either new column, so the inventory is unchanged. **Added 16 December 2026:** The `GET` request will carry the request token as a query parameter. This is explicitly not covered by or prohibited by §16.23 rule 1. |

**Amended 28 November 2026 (D-082, §16.49):** `sign_in_requests` is renamed
`access_requests`, its `intent` gains `sign_up`, and it gains `email` and
`device_label`; `ticket_id` and `match_code` become nullable and go null together,
because a request born from an address has no door and no face to tie it to. The
unique index on `request_token_hash` is unchanged, so the inventory is unchanged.
**Amended 28 November 2026 (D-080, §16.47):** `join_tickets` gains `purpose` and
`sign_in_requests` joins the table. The purpose is a column rather than a second
table because every other property of a ticket — window, headcount, hash,
revocation — is identical for both, and two tables would drift apart the first
time one of them gained a column.

**Amended 28 November 2026 (D-079, §16.46):** `join_tickets` joins the table,
and `memberships.status` gains `pending` — set by a registration, left by an
approval, and otherwise an ordinary status: every predicate that grants access
tests `active`, so a pending row is a member who can see their own waiting state
and nothing else.

**Amended 28 November 2026 (§16.45, D-078):** `enrollment_grants` joins the
table. It is the one row here that is itself a credential in transit, and the
one whose emptiness is the normal state — a live instance usually holds none.

**Amended 30 November 2026 (§16.57, D-090):** `project_creation_requests` joins
the table — the request an approval turns into a project — and `notifications`
now counts D-068's thirteen types and `audit_log` D-067's nine entity types with
it. No index moves: the table is read by one filtered list.
**Amended 30 November 2026 (§16.58, D-091):** that same filtered list is what the
fourth counter of `GET /v1/me/counts` counts, so the count adds no index either
and the inventory stays at eight.

`instance_state` (§16.36) keeps the single-row check D-069 gave it and needs
nothing further: its three columns are the schema version, the change counter
and the cursor epoch, and no other table references them.

**The five groups of checks on `time_entries`**, which is where the record's
rules actually meet:

1. **The claim is one claim.** Exactly one of `activity_id` and
   `activity_description` is set.
2. **The shape of an entry is one of two shapes.** `started_at` and `ended_at`
   are either both set or both null; `duration_seconds > 0`; `local_anchor` is
   `NOT NULL` (D-069).
3. **The decision fields agree with the status.** At most one of `approved_at`
   and `rejected_at`. `approved` requires `approved_at` and `reviewed_by`;
   `rejected` requires `rejected_at` and `reviewed_by`; `pending` and
   `not_required` carry neither timestamp and no reviewer, because D-059 clears
   both when a material edit reopens approval and D-058 clears them on
   resubmission. `rejection_reason` is allowed only on `rejected` and
   `pending` — it survives a resubmission (D-058 rule 7) and is cleared by an
   approval.
4. **Deletion is all three fields or none.** `deleted_at`, `deleted_by` and
   `delete_reason` are set together (D-063 rule 2), and `approval_status` is
   untouched by deletion.
5. **Nothing about the author.** No check forbids `reviewed_by = volunteer_id`:
   D-051 amended lets an administrator approve their own entry, and the
   database cannot tell a role from a column in the same row anyway. That rule
   lives in the authorization layer, with the rest of the role logic.

**The shapes.** Illustrative in naming, exact in intent: the constraints the
table above compresses, written where a migration author will look for them.

```sql
-- One live membership per person; a removed one stays, and a rejoin adds a row.
CREATE TABLE memberships (
  id          uuid PRIMARY KEY,
  user_id     uuid NOT NULL REFERENCES users(id),
  role        text NOT NULL CHECK (role IN ('volunteer','administrator')),
  status      text NOT NULL CHECK (status IN ('active','inactive','removed')),
  joined_at   timestamptz NOT NULL,
  removed_at  timestamptz,
  CHECK ((status = 'removed') = (removed_at IS NOT NULL))
);

CREATE UNIQUE INDEX memberships_one_live
  ON memberships (user_id) WHERE status <> 'removed';

-- D-052's placeholder address must not block a real one.
CREATE UNIQUE INDEX users_email_live
  ON users (lower(email)) WHERE anonymised_at IS NULL;

-- The entry. No project_id: the activity is the project claim (answer 5).
CREATE TABLE time_entries (
  id                   uuid PRIMARY KEY,
  volunteer_id         uuid NOT NULL REFERENCES users(id),
  activity_id          uuid REFERENCES activities(id),
  activity_description text,
  started_at           timestamptz,
  ended_at             timestamptz,
  duration_seconds     integer NOT NULL CHECK (duration_seconds > 0),
  local_anchor         timestamp NOT NULL,
  notes                text,
  approval_status      text NOT NULL
                         CHECK (approval_status IN
                           ('pending','approved','rejected','not_required')),
  submitted_at         timestamptz NOT NULL,
  approved_at          timestamptz,
  rejected_at          timestamptz,
  reviewed_by          uuid REFERENCES users(id),
  rejection_reason     text,
  deleted_at           timestamptz,
  deleted_by           uuid REFERENCES users(id),
  delete_reason        text,
  change_seq           bigint  NOT NULL,
  version              integer NOT NULL CHECK (version >= 1),

  -- 1. one claim
  CHECK (num_nonnulls(activity_id, activity_description) = 1),
  -- 2. two shapes, and a positive length
  CHECK (num_nonnulls(started_at, ended_at) IN (0, 2)),
  -- 3. the decision fields
  CHECK (num_nonnulls(approved_at, rejected_at) <= 1),
  CHECK (approval_status <> 'pending'
         OR num_nonnulls(approved_at, rejected_at, reviewed_by) = 0),
  CHECK (approval_status <> 'not_required'
         OR num_nonnulls(approved_at, rejected_at, reviewed_by) = 0),
  CHECK (approval_status <> 'approved'
         OR (approved_at IS NOT NULL AND reviewed_by IS NOT NULL)),
  CHECK (approval_status <> 'rejected'
         OR (rejected_at IS NOT NULL AND reviewed_by IS NOT NULL)),
  CHECK (rejection_reason IS NULL OR approval_status IN ('rejected','pending')),
  -- 4. deletion is the three fields or none
  CHECK (num_nonnulls(deleted_at, deleted_by, delete_reason) IN (0, 3))
);

-- One pending request per person per project (answer 7).
CREATE UNIQUE INDEX assignment_requests_one_pending
  ON assignment_requests (volunteer_id, project_id) WHERE status = 'pending';

-- Insert-only by privilege, not by trigger (D-067 rule 3).
REVOKE UPDATE, DELETE ON audit_log FROM app_role;
```

**What is deliberately not a constraint.** These are the rules the database
cannot hold, and pretending otherwise would be worse than saying so:

- **Overlap.** No exclusion constraint and no range type: an overlap is derived
  on read, advisory and never stored (D-062), and two concurrent inserts can
  both pass the application's pair check. That race is accepted, because the
  answer is a warning rather than a refusal (D-060).
- **Eligibility.** Whether a work date falls inside an assignment and outside
  an archived interval is an arithmetic join against two other tables over
  time; it stays in the API layer, where `409 DATE_NOT_ELIGIBLE` already
  lives (D-057).
- **Self-approval for coordinators.** A check cannot read the approver's role
  or grant. D-051's rule stays where the authority is computed.
- **The last administrator.** `COUNT(*)` over memberships is not a row check,
  and a constraint that counted rows would need a trigger and a lock. It stays
  an API rule inside the transaction that demotes (D-051).
- **Notification fan-out.** Who is told is resolved at write time from grants
  and roles (D-068); no column can state it.
- **Audit immutability by trigger.** A trigger is code in the database that
  the next migration must carry; revoking `UPDATE` and `DELETE` from the
  application role is smaller, and a row is equally unchangeable either way.
- **Project-name uniqueness.** Answer 3, above.
- **Withdrawal rules.** That an approved or rejected request cannot be
  withdrawn (§15.3.5) is a transition rule, not a shape; the check would have to
  know what the row used to be.

**Rejected alternatives.**

| Option | What it buys | What it costs |
|---|---|---|
| **The constraints above, per table, with the unenforceable ones named (recommended)** | Every state the engine can refuse, it refuses; the rest are written down with their owner | Twelve tables to constrain, and a migration must be written and tested for each |
| No constraints beyond primary and foreign keys | Nothing to maintain, and every rule lives in one layer | Every rule depends on every route remembering it; an import, a fix in a console or a new route breaches it silently |
| Keep `project_id` on `time_entries` beside `activity_id` | The project filter needs no join | Two columns that can disagree, and a composite foreign key to stop them; answer 5 removes the class instead |
| Enforce coordinator/activity agreement with a composite `(project_id, activity_id)` key | The activity must belong to the stated project | Needs a redundant column and a redundant unique key, to prevent an inconsistency that dropping the column prevents outright |
| Unqualified `UNIQUE (user_id)` on memberships | One row per person, simply | A person who is removed and rejoins cannot be represented, contradicting D-052 |
| A status lookup table | Values editable without a migration | Values are contract enums; a lookup makes them data the API must validate anyway, and a typo becomes a row |
| Uniqueness on project names | No two "Saturday Pantry" rows | Renames fail for a collision nobody minded, and the organisation cannot record what it actually calls its projects |
| A trigger for audit immutability | The rule is visible in the schema | Database code to maintain and migrate, for a guarantee a privilege already gives |
| An exclusion constraint on entry intervals | Overlap impossible at the storage layer | A range type, an extension, and a refusal where D-062 chose a warning; plus a migration cost on the hottest table |
| Defaulting the coordinator switch on | Fewer settings to find | Answer 6: the powerful act is the one that must be asked for |

**Accepted costs.**

- **Two joins for one field.** `projectId` in every entry read and every
  `projectId` filter is `activities.project_id`, so the list pays a lookup on
  the activity's primary key. The filter is unindexed on the entry side
  (D-069 rule 11), which is the same "measure it first" position the
  coordinator queue already occupies.
- **A status value with no route.** `inactive` exists so that a join awaiting
  approval has a representation (§3.2) and a future suspension has a value;
  §15.2.1 defers the feature, so an MVP instance will hold `inactive` rows and
  have no screen that produces them.
- **The database does not see everything.** Six named rules live in the API,
  and an import or a console can still write an overlapping entry or demote the
  last administrator.
- **A default that hides a capability.** An organisation that wants
  coordinators to correct entries must find a setting, and until it does, its
  coordinators meet a `403` that names it.
- **Twelve tables of constraints to keep in step with the contract.** Every
  future field joins one of the five groups above or is deliberately left out,
  and a constraint that outlives its decision becomes a migration.

**Left open.** ~~The assignment interval's column types and effective-time
semantics (§13 item 4)~~ — **settled 29 November 2026 (§16.51, D-084)**; ~~whether
a removed membership may be restored and how (§15.12 item 18)~~ — **settled
28 November 2026 (§16.48, D-081), and the removal act itself 29 November 2026
(§16.53, D-086)**; the required
and optional profile fields (§15.12 item 23), of which only `email`,
`display_name` and `anonymised_at` are fixed here; whether an entry's anchor
also keeps the zone name it was written under (D-069); whether a suspension
route ever ships (§15.2.1); ~~the retention period and legal basis the record names nowhere, which §16.38
proposed to hand back to the operator (D-071)~~ — **settled 28 November 2026
(§16.39, D-072):** the record and the trail have no period, and the
jurisdiction and lawful basis stay the operator's; and ~~whether
an import (D-036) writes rows through these constraints or beside them~~ —
**answered 28 November 2026 (§16.42, D-075):** through them. Every imported
row is checked by the same constraints and the same routes' rules, which is
what lets a file be refused rather than a rule be bypassed.

**Handed over, and handed back: the anonymisation review (§16.38).** D-052 was
taken up on its own terms on 28 November 2026, as D-071. It answers the
questions this section could not answer without re-opening a decision: the
replacement display name is "Former member" in both sections; a placeholder
address in a column that kept its uniqueness was the wrong shape, and one
sentinel in a column the partial index no longer enforces is the right one;
what remains identifying after erasure — the notes, older `changes` pairs, the
pattern of hours and grants — is named rather than denied; the mailbox is
emptied under the erasure's single row; and the act stays in the trail as an
auditable row that records no destroyed value.

**Resolves:** §15.12 item 28, in full — schema, constraints and transaction
requirements. D-069 fixed the engine, the anchor, the migrations, the indexes
and the transaction boundaries; this fixes the tables and the rules the engine
holds, and names each rule it cannot with the layer that does. It amends
§16.36 rule 10 and the inventory beneath it (four uniqueness constraints
rather than one; the performance indexes then numbered five, raised to seven by
§16.40, D-073), and its "left open" note
that the table-by-table DDL was not enumerated. It amends §16.32 rule 6 and its
rejected table, and settles the default its own organisation read already
displayed. It corrects §5.1 and
§15.3.6, which still described a coordinator as an assignment type. It fixes
the entry's create body and the materiality table to match answer 5, and the
field name in D-049's example to match answer 8. It gives D-052's partial email
uniqueness an index, D-068's mailbox its recipient key, D-067's trail its
privilege instead of a trigger, and D-051's grant its two-pair
`ended_at`/`ended_by` check. §17's B15 row records that the table-by-table half
landed here.

## 16.38 Anonymisation revisited: pseudonymisation, the tombstone, and the law the record cannot supply

**Confirmed decision (D-071) — 28 November 2026.**

D-052 was taken in a day, as a trade rather than an argument: keep the hours,
destroy the identity. It has been load-bearing ever since — the membership
status, the audit trail, the mailbox, the lists and the export all depend on
it — and it was never argued against its alternatives. D-070 handed it over
rather than half-fixing it, because the record showed two signs of a decision
taken quickly: the anonymised person was called "Former volunteer" in §16.19
and "Former member" in §16.34, and the address replacement was written for a
uniqueness rule that a later partial index made unnecessary.

There is a third sign, and it is not a contradiction to be tidied. The record
talks about erasure as though the obligation were settled — "an erasure
request", "the organisation's terms" — while naming no jurisdiction, no
lawful basis and no retention period anywhere in it. D-052's own
rejected-alternatives table admits as much: a retention period is "defensible
only with a stated period and a legal basis, and the MVP has neither." That is
not an omission from a table. It is the ground the whole section stands on,
and this decision writes it down rather than papering over it.

**The case this protects.** Sam volunteered for two years, coordinated the
Tuesday kitchen for five months, and asks in March to be forgotten — three
weeks before a funder samples the Tuesday kitchen's hours. A year later three
people read the record. An administrator opens the users list and sees a row
reading "Former member": no address, a join date, a removal date, a stable
`id`. A coordinator opens the audit log on an entry Sam approved and finds
`actorId` resolving to the same tombstone. A funder opens a report and sees
340 hours and 61 approvals, attributed to nobody in the document. That is
what erasure bought: none of the three can *name* Sam. It is not what people
hear. None of the three is prevented from *recognising* Sam — the `notes` on
her entries are still her own words, the grant rows still say which project
she coordinated, and a breach of the instance still hands over the pattern of
her hours. The record must say "pseudonymised" where it now says
"anonymous", and say what survives.

**Decision in one line: erasure stays, as one administrator's act against one
person at a time, recorded as one row — the user row pseudonymised in place
as "Former member" at the address `erased@invalid`, the work and its
attributions intact, the claim corrected from anonymity to pseudonymisation,
and the jurisdiction, lawful basis and retention period the software cannot
supply named as the operator's to decide.**

**The five answers.**

1. **The replacement name is "Former member", one constant, everywhere.** The
   role lives on the membership (§16.18, D-070 answer 1), so the user row
   does not know whether the person was a volunteer or an administrator, and
   "Former volunteer" is false for an erased administrator or coordinator.
   "Member" is the umbrella §3 already uses for a person in an organisation.
   D-067 rule 4 already says "Former member" and its rows outlive the user
   row, so the other spelling would have meant amending §16.34 as well as
   §16.19 and shipping two strings where the app shows one. The string is
   fixed in three places at once: the user row, the resolved `actorId` in the
   audit log, and the users list (§16.21 rule 7).

2. **The address is one constant sentinel, `erased@invalid`, and `email`
   stays `NOT NULL`.** The partial index on `lower(email) WHERE
   anonymised_at IS NULL` already removes the erased row from the unique set,
   so uniqueness was never the value's job and no per-row placeholder is
   needed. A single constant serves every erased row. `.invalid` is reserved
   by RFC 2606, so a mailer that ever reaches for the column fails rather
   than delivering to a stranger, and the value still passes a naive format
   check, so no response contract breaks. Keeping the column `NOT NULL`
   avoids teaching authentication and every lookup a null branch. The rule
   that travels with it: **any query that resolves a person by address
   carries `anonymised_at IS NULL`**, the same predicate as the index. With a
   constant, `WHERE email = …` without it can match many rows and return the
   wrong person.

   **The sentinel never leaves storage.** A read of an erased user renders
   `email` as `null`, never as `erased@invalid`, on every route that can see
   one: the users list, a single-user read and the erasure's own response. The
   erasure answers `200` with the anonymised user resource and no body of its
   own (D-055 — erasure changes a resource, it is not one of D-055's
   deletions), so that answer is simply the user's read shape: `id`,
   `displayName: "Former member"`, `anonymisedAt` and `email: null`. A client
   therefore cannot display the filler as an address or write it back as one.
   This is a rendering rule, not a nullable column: `email` stays `NOT NULL`,
   and no write path accepts a null address.

   Two places sit outside the rule and must stay outside it. The audit trail's
   `changes` pair is a record of what was written, not a rendering of a field,
   and D-071 requires the erasure's own row to name the destroyed field — so
   the trail is not a route that "renders `email`" and must not be nulled to
   match this paragraph. And `GET /v1/me/export` builds its profile from the
   caller's credentials, which an erased person no longer has, so that route
   never renders an erased address either.

3. **The claim is pseudonymisation, and three limits are named.**
   §16.19's case paragraph promises that "nothing left in the instance says
   who Marisol was". That is not true and cannot be made true without
   destroying the record, so the claim is corrected. Erasure destroys the
   person's identity fields and nothing else, and three things survive it
   deliberately:

   - **The entry's `notes`.** It is the volunteer's own free text stored as
     part of the organisation's record of work, and it is the likeliest route
     back to a name. Scrubbing it would rewrite the record of what was done
     and could destroy a third party's details with it. It stays, exactly as
     written.
   - **`changes` pairs written before the erasure.** D-067's accepted cost
     already says a former display name can sit in the trail, because the
     trail records what the record said at the time. Erasure does not rewrite
     history; the erasure's own row is the one exception, and it records no
     values (answer 4).
   - **The pattern.** Dates, durations, projects and grant intervals identify
     a person in a small organisation without any name at all. An `actorId`
     with a distinct history is a pseudonym, and a pseudonym is not an
     anonymity.

   What the organisation tells its volunteers therefore has three sentences,
   not one: hours are the organisation's record and are kept; your name is
   removed on request and cannot be recovered; and what you wrote on your
   entries, what the audit trail recorded before you left, and the shape of
   your hours remain. The API cannot enforce any of this against the
   organisation's own terms, but it must not contradict them either — which
   is why §16.19 rule 7's promise that the API never promises deletion of
   hours still stands.

4. **The erasure's own row names the fields it destroyed, and none of their
   values.** Taken literally, D-067 rule 2 would have the erasure record
   `{"email": {"before": "m.vega@…", "after": …}}` — the address the
   erasure exists to remove, preserved in the one table nothing purges. The
   exception is one sentence: **on `erased`, `changes` carries each destroyed
   field with `before` and `after` both `null`.** The shape is unchanged, and
   it reads as "these moved, values withheld". The row keeps the
   administrator as `actorId` and the erased user as `entityId`, so the act
   is attributable and the person is a tombstone. Its optional `reason` is
   administrator free text and cannot be scrubbed: it must not repeat the
   person's name, address or anything else the erasure removes, and the
   section says so rather than pretending the column is safe.

5. **The mailbox is emptied under that one row, and not audited row by row.**
   D-068 rule 9 deletes the person's notifications with the rest of their
   personal data, and D-068 rule 8 already says a notification delete leaves
   no trail. One special case for erasure would make erasure a different kind
   of delete, and one row per deleted notification would copy a personal
   record — what she was told, about which entry — into the permanent trail,
   which is the opposite of erasing her. There is no `notification` entity
   type and no schema change: the erasure's single row is the record that the
   act happened, and the number of rows it removed is not recorded anywhere.

**Who performs it.** Erasure is an administrator's act: one person, one
request, no bulk form, no schedule and no self-service route. The person asks
the organisation, the organisation's administrator performs the act, and the
trail records who did. A caller cannot erase themselves, because the act is
irreversible and holding a session is not evidence that a request was
considered. A second erasure of the same person is refused rather than
repeated, and the refusal leaves no row (D-067 rule 7). The route's path and
body belong to §15.12 item 29; the authority, the act and its record are
fixed here.

**What erasure removes, and what survives it.**

| Removed by the erasure | Survives it, deliberately |
|---|---|
| The address, replaced by `erased@invalid` | The user `id`, and every row that points at it |
| The display name, replaced by "Former member" | `time_entries.volunteer_id` and `reviewed_by` |
| Refresh tokens, sessions, and any live enrollment grant | `project_coordinators` grants and their `granted_by` |
| The mailbox, row by row | Audit rows, including `changes` written before the erasure |
| Profile fields, present and future | Entry `notes`, the person's own words as record |
| | The pattern: dates, durations, projects, intervals |

**The legal gap.** Three absences, named so that no reader mistakes silence
for a decision, and so that no future section inherits an obligation it
cannot see.

- **No jurisdiction.** The record is written for an instance one organisation
  runs (D-050). Nothing in it says where that instance runs, and the answer
  changes the obligation: a GDPR or UK GDPR organisation owes a right to
  erasure with narrow exceptions (Art. 17(3) — compliance with a legal
  obligation, and the establishment, exercise or defence of legal claims);
  several US state laws give residents comparable deletion and access rights;
  Brazil's LGPD has an elimination right; Canada's PIPEDA gives withdrawal of
  consent without an absolute erasure right; and Australia's APP 11 requires
  destroying or de-identifying personal information once it is no longer
  needed, which is nearer to D-052 than to any alternative considered here.
  The design can therefore satisfy one regime and fail another, and its own
  record cannot say which applies. This section's answer is that the software
  must keep every answer available — destroy the identity, keep the record,
  answer the export, record the act — and that naming the regime is the
  operator's act, not a schema decision.

- **No lawful basis.** Nothing in the record names the basis on which a
  volunteer's personal data is processed, and Art. 6 asks for one. If an
  organisation relies on consent, withdrawal must be as easy as giving it,
  and there is no consent record in the schema. The rights the contract does
  serve are access (the export, §16.19 rule 5), rectification (ordinary
  editing) and erasure (this section). Objection (Art. 21) and restriction
  (Art. 18) are not implemented — restriction is named in the rejected table
  below, not smuggled in as a feature. The basis is the operator's to choose
  and to record in its own terms; the contract's job is not to make the
  choice for it.

- **No retention period.** Archived projects never expire (§16.19 rule 4),
  audit rows are never purged (D-067 rule 3), notifications age out only when
  their owner deletes them (D-068 rule 9), and after this decision an erased
  user row lives as long as the instance does. That is a retention-first
  posture, which the design has chosen consistently — funding audits want
  records kept, not purged — and it is also the posture a supervisory
  authority examines first, because "no period" and "for ever" are the same
  finding. §15.12 item 25 queued a notification period and never set one;
  the §16 head now carries a retention item of its own. Until a period is
  chosen, the position is stated rather than implied: the record is kept
  indefinitely, and the organisation's terms must say so.

  **Amended 28 November 2026 (D-072, §16.39).** The absence this bullet names
  is now a decision, and two of its instances change. Notifications no longer
  age out only when their owner deletes them: they are deleted a month after
  being read and, unread, at the organisation's mailbox window, which caps
  both clocks and is never longer than 24 months. Sessions, not part of the record and so not named here, are
  deleted 30 days after they end. The record itself, the audit trail included,
  still has no period, which is the retention-first posture the rest of this
  bullet defends; the retention item at the head of §16 is therefore decided
  by §16.39, not left to the operator.

**On the exception people reach for.** A funder's audit justifies keeping the
hours; it does not justify keeping the name attached to them, because the
audit samples work rather than workers. Where an agreement genuinely names
volunteers — a grant schedule, an insurance roster — that is an argument for a
documented exception with a period, not for indefinite identity retention.
Volunteer status cuts the same way: the record-keeping duties that force an
employer to keep a named person's records (tax, social security, employment)
mostly do not attach to volunteers, though some jurisdictions bring them under
labour, insurance or in-kind-contribution rules, and safeguarding records are
their own category. And `notes` is free text that can carry health or
safeguarding detail: special-category data with a name attached, and
unattributable without one.

**Not legal advice.** This section is a design record, not a legal opinion,
and nothing in it is addressed to a particular organisation. The operator's
counsel decides the jurisdiction, the basis and the period; the software's job
is to make any of the lawful answers available and to stop promising more than
it delivers.

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **Keep erasure, as one administrator act, with these five answers (recommended)** | The only lawful answer to a request stays available; the record gets simpler at every point it touches | Pseudonymisation, not anonymity: the pattern and the notes survive, and the record must say so |
| Eliminate erasure and keep the identity for ever | The simplest schema there is: no `anonymised_at`, no partial index, no tombstone, no mailbox hole, no erasure route | The only lawful answer becomes manual SQL — unaudited, unreviewed and likely to break the foreign keys — and the name stays in every export, list and breach |
| Replace erasure with restriction (`status = removed` plus a hidden name) | Reversible, auditable, and a recognised measure where retention is justified | Cannot answer someone who wants the record gone; fails an erasure request in the jurisdictions that have one |
| Record the destroyed values in the erasure row | A recoverable copy, and a trail that reads like every other row | Ekes out the erasure: the address lives for ever in the one table nothing purges |
| Scrub `notes` on the erased person's entries | Removes the likeliest route back to a name | Rewrites the organisation's record of work, and can destroy a third party's details with it |
| Scrub `changes` pairs written before the erasure | Closes the leak D-067 concedes | Makes "insert-only" false the first time anyone is erased, which is the trail's whole premise |
| A per-row placeholder, `erased+<id>@invalid` | Unique by construction | Claims a uniqueness nothing needs, and puts the stable id in the field D-052 wanted emptied |
| `NULL` instead of a sentinel | The cleanest semantics | Makes `email` nullable and gives authentication and every lookup a branch to forget |
| A role-shaped tombstone ("Former volunteer", "Former coordinator") | More informative to a reader | Needs a role the user row does not have, and changes if a removed membership is ever restored |
| A keyed hash of the destroyed address | Support can spot a return with the same address | De-anonymisation under subpoena, and it contradicts D-052's "no link to the old record" |
| Audit each notification the erasure deletes | A count in the trail | Copies what she was told into the permanent record, and makes one delete two rules |
| Keep the mailbox and anonymise `recipientId` | Nothing is destroyed | Personal messages outlive the erasure and the recipient id survives, so D-068 rule 9's reasoning collapses |

**Accepted costs.**

- **Two erased people are indistinguishable by name.** They share a display
  name, an address and a status, and the `id` is the only handle — which is
  the intent, and reads badly in a directory of two hundred former members.
- **The sentinel looks like an address.** One forgotten predicate in a future
  lookup can resolve an erased row by accident; the index and the query have
  to carry the same `anonymised_at IS NULL`, and this section says so in one
  place because it cannot enforce it in every handler.
- **The notes and old `changes` pairs still identify.** The organisation's
  terms cannot promise more than this section protects, and a volunteer who
  reads them may reasonably want more than the system offers.
- **The mailbox deletion leaves no per-row trace.** Whether it actually
  emptied is a claim about a procedure, not a fact in the trail; D-068's
  "who was told what" stays unanswerable, now with a reason attached.
- **The legal gap is written down, not closed.** An operator must still decide
  a jurisdiction, a basis and a period before a real volunteer's data is in
  the instance, and this record cannot make that decision for it.
- **Erasure is one person at a time.** No bulk path, no script, no scheduled
  cleanup; a hundred departures in a week are a hundred administrator acts,
  which is the cost of an irreversible operation having no fast lane.

**Left open.** The retention period for the audit trail, erased user rows and
archived records — now a decision to have none rather than an omission
(§16.39, D-072) — and the growth answer a never-deleted trail eventually
needs; the jurisdiction and lawful basis, which belong to the operator; the
mechanism that enforces the periods §16.39 sets — decided 28 November 2026 by
§16.40 (D-073); whether restriction ships as its own feature rather than as a
rejected alternative; whether an erased membership's `joined_at`/`removed_at`
interval should be coarsened, since an employment-shaped interval is a
pseudonym in its own right; and whether the personal export should carry the
fact of a future erasure, which it currently cannot because an erased person
cannot call it.

**Resolves and amends.** It closes §16.37 answer 2's handover and the
"Anonymisation, revisited" item at the head of §16, and it answers the
questions D-070 could not answer without reopening a decision. It amends
§16.19 rules 2, 5 and the case paragraph, its first accepted cost and its
"left open" list; §16.34 rule 2 (the `erased` exception), rule 4 (the constant
name, the row's shape) and its accepted cost about `changes`; §16.35 rule 9 and
its "left open" list; §16.21 rule 7; and §16.36's `users` row. It reviews
D-052 without reversing it — the trade stands, and now it has an argument
behind it. §17's B7 row records the review, and the §16 head carries a new
retention item that this section deliberately does not decide.

------------------------------------------------------------------------

## 16.39 Retention: what the instance deletes, and what an organisation may set

**Confirmed decision (D-072) — 28 November 2026.**

A retention period is a ceiling and a floor at the same time. Grant agreements
and audit rules are *minimums* — a funder sampling three years later is the case
this whole design serves — while minimisation is a maximum. One number cannot
satisfy both, and a single setting called "retention" invites an organisation
to satisfy the wrong one. So the schema splits in two: **the record has no
period**, because its purpose justifies keeping it, and **the husks have short
ones**, because nothing does. Two classes are the organisation's own to set;
everything else is fixed by the software.

1. **What a retention period means here.** A maximum age after which the
   instance deletes a row by itself. It is not expiry — D-056's limits make a
   token unusable while its row stays until rule 4 — not soft deletion, which
   D-063 uses for entries, and not erasure, which is one person's request
   (D-071). Any later use of the word says which of the four it means.

2. **The organisational record has no period.** Time entries, projects,
   activities, memberships, assignment records, coordinator grants and user
   rows — erased rows included — live as long as the instance. §5.1 already
   says that ending an assignment must not delete its history; D-052 rules 3
   and 4 keep entries and archived projects; deleting any one of these breaks
   a foreign key, an approval chain or a total that someone reports.

3. **The audit trail has no period.** D-067 rule 3 stands: `audit_log` is
   insert-only and never purged, and its growth is answered later by
   partitioning or an archival tier, not by deletion. A trail with holes is
   not evidence, and it is the trail that makes keeping the record defensible
   at all (§16.38). It is also the most personal table here — actor ids and
   before/after values, names included — and it is kept anyway, deliberately.

4. **Sessions are pruned 30 days after they end.** A session row is deleted 30
   days after the instant it ended: revoked from the device list, ended by the
   180-day idle limit, or ended by the 400-day absolute limit. Its refresh-token hashes go with it. The gap exists so the
   device list can still show a phone that signed out last week and so "was
   that you?" has an answer; after 30 days there is no purpose left, only
   device-level personal data.

5. **A notification lives one month after it is read, capped by the mailbox
   window; an unread one lives the window itself.** The read clock does not
   depend on the setting and no organisation extends it, but **the window
   caps both clocks, not the unread one alone**: a notification read on day
   364 of a twelve-month window dies at the window, not four weeks later, and
   reading late never buys time past the window. Deleting a notification by
   hand (D-068 rule 9) is unchanged and unaffected — the row is gone before
   any clock matters — and the sweep never deletes a row its owner can see as
   unread unless the clock says so.

6. **Two classes are the organisation's to set, within floors.** The mailbox
   window, from 1 to 24 months after `created_at`, default 12. The window for
   assignment requests that are no longer pending — approved, rejected or
   withdrawn — from 6 months after `decided_at` to never, default never. Both
   are organisation settings alongside the ones §16.18 and §16.37 already list, changed by
   an administrator only, each range enforced by validation, each change
   written to the audit trail like any other setting. **Amended 29 November
   2026 (§16.55, D-088):** this is one instance of the general rule — a
   settings change is one administrator's audited act, and it governs
   behaviour only from the instant it is accepted. The field names and the
   settings route stay with §15.12 item 29; this decision fixes the ranges,
   not the spelling.

7. **Nothing else is configurable.** Entries, projects, activities,
   memberships, assignments, coordinator grants, user rows and the audit trail
   are absent from the catalogue — not "configurable within a range", absent.
   An organisation asking to purge a project from 2019 is asking to delete the
   record its own funding claim rests on; the answer stays no until an
   archival tier exists, which is the question §16.10 leaves deferred.

8. **Shortening takes effect at the next sweep, after a confirmation.** An
   administrator who shortens a window confirms the change first, and the
   first sweep afterwards deletes everything already past the new period:
   irreversibly, and including rows the organisation previously said it would
   keep. Lengthening restores nothing — a window that was six months for a
   year leaves a year of gaps, and no setting fills them.

9. **The mechanism is decided in §16.40.** This rule left it open by name when
   D-072 was written; D-073 closes it: an in-process run at boot and daily at
   03:00 in the organisation's time zone, bounded batches, one runner at a time
   under its own advisory lock. The arithmetic this rule named stands, and is
   now exact rather than unknown: a row can outlive its period by up to one run
   interval, and longer if runs fail.

10. **Deletions by retention are not acts.** The sweep writes no `audit_log`
    row and no `changeSeq` entry, because the trail records what people did
    and this is not a person. It emits one operational log line per run, with
    counts per class. Lists show live state (§16.1), so a swept row simply
    stops appearing; no list implied completeness over time to begin with,
    since D-054's bodies carry no total.

11. **Erasure and the sweep do not overlap.** Erasure empties a mailbox at the
    instant of the act (§16.38, D-071); the sweep deletes rows that have
    reached a period. Neither depends on the other and neither is a reason to
    postpone the other.

**What is deleted, and when.**

| Class | Period | Set by |
|---|---|---|
| Time entries, projects, activities, memberships, assignments, coordinator grants, user rows (erased included) | Never | Fixed |
| `audit_log` | Never | Fixed |
| Sessions, with their refresh-token hashes | 30 days after the session ended | Fixed |
| Notifications that have been read | 1 month after `read_at`, and never beyond the mailbox window | Fixed |
| Notifications never read | The mailbox window after `created_at` | Organisation |
| Assignment requests that are no longer pending | 6 months after `decided_at` to never, default never | Organisation |
| Assignment requests still pending | Never — they do not expire | Fixed |

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **Split: record and trail kept, husks short, two classes the organisation's (recommended)** | Each table gets the period its purpose supports, and the one period that can be shortened safely is the one an organisation owns | Two eras of policy in one schema — most tables never delete, a few do — and a catalogue that will be asked to grow |
| One period for every table | One number, one sentence, no catalogue | It is either short, and the funding claim and the audit defence go with the record, or long, and a decade of dead sessions and read notifications sits in the instance |
| No organisation setting at all | The smallest surface: two fixed constants, nothing to validate, nothing to confirm | An organisation with a stricter policy waits for a release, and the only period it can meaningfully want is the mailbox |
| A general per-table policy engine with floors and cascades | Every class adjustable | A project of its own — FK-aware cascades, an archival tier, a confirmation flow — and the first thing every organisation sets is "keep for ever" on entries, so it buys little for its size |
| Delete a session the moment it ends | Nothing lingers at all | The device list forgets a phone that signed out this morning, and "was that you?" has no answer |
| Audit each deletion the sweep makes | A count in the trail | Floods the one table that is never purged with rows about rows that are, and makes a scheduled cleanup look like an act |
| A purge endpoint for archived projects (D-052 rule 6) | The one deletion organisations actually ask for | Deletes the record through a button, with no undo, for data that entries and assignments still point at |

12. **A closed join ticket and an unapproved application are husks.** A join
    ticket is deleted a day after it closed — at its expiry or its revocation,
    whichever came first — because the only thing a closed ticket could still do
    is admit someone, or answer a retry of an admission it already made, and what
    it holds for that retry is a session body cleared after 120 seconds (§16.46
    rule 4); a revoked ticket that lingers is a door with the lock painted on. An
    application neither approved nor rejected within 30 days is deleted in one
    transaction: its session is revoked at once, so the device
    learns to re-scan rather than waiting for ever; then the refresh-token
    hashes, the session rows, the membership and the user row go, which releases
    the address for the person to register again. Neither class is configurable,
    neither carries the record, and both are deleted by the sweep §16.40 runs.

13. **A request lives no longer than what admitted it.** A ticket-born request is
    deleted when it is denied, when the ticket that admitted it closes, and when
    the ticket is swept (§16.40 rule 4's ticket predicate), in that order of
    likelihood — except that a collected row is never deleted by any of them
    before 120 seconds have passed since `completed_at`, so a sweep cannot take
    it out from under the replay §16.47 rule 6 owes it. Collection is not one of
    the cases, and the reason is
    §16.49 rule 6's on the register door: **a spend is a state, not a deletion**,
    recorded in `completed_at`, so the row and its hash outlive the successful
    answer, and the body that answer returned is kept in `completed_issued` for
    those 120 seconds. What the answered request leaves behind is the session, a
    row of its own; what it must keep is the row and the body the retry reads. An
    address-born request (§16.49) has no ticket, so it lives 48 hours — the
    enrollment grant's window, because the wait is the same wait — and is deleted
    by the sweep when it expires; a decided one is deleted a day after the
    decision, because the audit keeps the decision and the grant is a row of its
    own. Either way the token is stored only as a hash and dies with the request;
    the audit keeps `sign_in_requested` and the decision that followed, which is
    the whole of what should outlive it.

**Accepted costs.**

- **A year is a guess.** The default mailbox window is the shortest defensible
  number, not a derived one; the first organisation to disagree will ask for a
  release rather than a setting, because nothing else is configurable.
- **A notification can vanish unseen.** An unread row that reaches the window
  leaves no trace and no notice, which is D-068's accepted shape extended: the
  mailbox is a courtesy, the act is in the audit trail.
- **Shortening destroys.** One confirmed setting change can delete years of
  history that the organisation previously promised to keep, and no restore
  brings back what the sweep removed.
- **Lengthening cannot repair.** After a short window, a longer one leaves a
  hole in the record that is indistinguishable from activity that never
  happened.
- **A failing sweep is silent.** A job that stops running looks exactly like
  nothing to delete until someone reads the operational log; no route reports
  it, because no route reports the mechanism at all.
- **The catalogue will be asked to grow.** Archived projects are the request
  every organisation makes, and the answer is a later decision, not this one's
  range.
- **A dormant application is retained.** A membership applied for and never
  approved holds an address and a name for as long as the instance runs, and
  nothing in this decision ages it out — **amended 28 November 2026 (D-079,
  §16.46):** it now ages out at thirty days, deleted with its account and its
  session.

**Left open.** Whether the sweep's schedule and caps should ever be
configurable, which D-073 decides as constants; the growth answer for a trail
that is never deleted, and
whether an archival tier is the same work as an archived-project purge; whether
the catalogue grows beyond two classes, archived projects being the one
organisations will name; whether a membership that is never approved should age
out, which this decision deliberately does not settle and D-079 answers at
thirty days (§16.46); whether the two
organisation-set periods appear in any response beyond the settings resource;
and the jurisdiction and lawful basis, which remain the operator's (§16.38).

**Resolves and amends.** It closes the retention item at the head of §16 and
the retention half of §15.12 item 25, open since 22 November, and answers §15.3.8's retention question. It amends §16.38's "no retention period" paragraph and its
"left open" list without reversing D-071 — erasure still keeps the record and
pseudonymises the person — and it amends D-052's rejection of configurable
retention in part: two classes, with floors, and nothing that carries the
record. It amends §16.19's matching rejected alternative and its "left open"
list, §16.35's "left open" list and its B10 note, §16.23 rule 9's device list,
and the B7 row in §17.

------------------------------------------------------------------------

## 16.40 The retention sweep: one runner, bounded batches, a log line

**Confirmed decision (D-073) — 28 November 2026.**

D-072 set the periods and left the mechanism open by name, because a period
nobody enforces is a promise about a procedure rather than a fact about the
data. This decides the procedure: a housekeeping run inside the API server that
catches up at boot, runs once a day, deletes in bounded batches and cannot run
twice at once. It adds no deployment unit, no endpoint and no setting — only the
two indexes its deletes need.

1. **It runs in the API server, at boot and once a day.** Started with the
   process, after the schema guard and after migrations; it runs once at
   startup, then every 24 hours at 03:00 in the organisation's time zone
   (D-050's row carries it). The boot run is the point: a week of downtime
   costs a week of delay, not a week of retention. Nothing else in the
   deployment changes — no worker, no cron entry, no second container.

2. **One run at a time, by lock, never by waiting.** A non-blocking
   `pg_try_advisory_lock` on a key of its own — not D-069's migration key, so a
   migration and a sweep can never be mistaken for each other — is held for
   the duration. A second process, or a replica restarting mid-run, fails the
   try, logs `skipped, lock held` at warn level and keeps serving; a blocking
   lock would queue request handling behind a delete.

3. **Bounded batches, committed as they go.** 500 rows per transaction,
   committed between batches, at most 10,000 rows per class per run. A
   neglected instance therefore converges over a few runs instead of holding
   one long transaction over its largest table. Rows beyond the cap wait for
   the next run, and there is no "run now" button to add without reopening
   this.

4. **Five predicates, no new columns.** A session is deleted when its end
   instant — the earliest of its revocation and its two limits, computed per
   row from the columns §16.37 already defines — is 30 days past; sessions are
   one row per enrollment, so that class is a scan and gets no index. A
   notification is deleted when `now()` has reached
   `LEAST(read_at + interval '1 month', created_at + interval 'N months')`,
   with the second term alone for a row never read. An access request is deleted
   when it has been decided for a day — `decided_at + interval '1 day'`, the day
   §16.39 rule 13 and §16.49 rule 7 both set, and not the retention window's
   months, because the audit keeps the decision and this row is a door rather
   than a record — and an undecided one at `expires_at`, which is 48 hours out for
   an address-born request (§16.49 rule 7) and the ticket's own expiry, copied at
   creation, for a ticket-born one (§16.47 rule 3) — or sooner if the ticket that
   admitted it is deleted, at which point its requests go with it. Neither clause
   ever reaches a row whose
   `status` is `pending`: the column is `status` (§16.37), and there is no
   `decision` on it to test. A join ticket is deleted when
it closed more than a day ago, at `COALESCE(revoked_at, expires_at) + interval '1
day'`; a pending membership is deleted when its application is 30 days old,
taking its user row and any session still pointing at it in the same transaction
(§16.39 rule 12). Neither class wants an index: a ticket lives an hour and an
application a month, so both tables are small enough for the predicate to be a
scan.

5. **Month arithmetic is absolute, not local.** Periods are `timestamptz`
   arithmetic from the stored instants, so a month is 30 or 31 days in its
   turn and no row's death depends on a daylight-saving transition. The
   organisation's time zone decides only the 03:00 trigger.

6. **The settings are read at the start of each run.** The organisation's two
   windows and the deployment's session limits are read when the run begins,
   not cached at boot, so a confirmed change takes effect at the next sweep by
   construction, and a shortened session limit cannot leave rows the sweep
   would never look for. The confirmation text for a shortened window
   therefore says "by this time tomorrow", never "immediately".

7. **Failures never block startup.** A failed batch logs at error level and
   abandons that class for the run; the rows remain for the next one, and the
   boot run's failure is logged and skipped rather than fatal. A delete bug
   must not become an outage, and the cost is that a permanently failing sweep
   is indistinguishable from a quiet one until someone reads the log.

8. **Two indexes, and the inventory grows to seven.** `notifications
   (created_at)` and a partial `notifications (read_at) WHERE read_at IS NOT
   NULL`. The sweep reads the whole of the largest growing table on every run,
   so this is not a guess about a filter — it is the difference between a
   daily full scan and a daily range read at any instance size. §16.36 rule 10
   is amended to admit them. No session index is added: that table grows by
   one row per enrollment.

9. **One log line per run, and nothing else reports it.** Started at, counts
   per class, duration, rows left over the cap, and whether the lock was held —
   info on a clean run, warn when skipped, error when a class failed. There is
   no metric endpoint, no administrator screen and no route that reports on
   housekeeping: retention is an operational fact of the instance, not part of
   its API.

10. **No contract surface at all.** No setting beyond the two windows D-072
    already adds, no endpoint, no audit row, no `changeSeq` entry (D-072 rule
    10). The only visible effect is that rows stop appearing in live lists, and
    a list never claimed completeness over time to begin with.

11. **It converges; it does not run on time.** A restore resurrects rows the
    sweep had deleted, and the next run deletes them again. Downtime delays
    every period by its length, and a row can outlive its period by up to one
    run interval — more if runs keep failing. The guarantee is eventual
    enforcement, and the record says so rather than pretending to a timer.

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **In-process run at boot and daily, one runner by lock, bounded batches (recommended)** | No new deployment unit, a boot catch-up that repairs downtime for free, and deletes that never hold a long transaction | Housekeeping that dies with the server, and a stalled ticker visible only in the log |
| A separate worker, cron entry or systemd timer | The sweep never competes with request traffic, and can be restarted independently | A second thing for every operator to run, and a job that stops is invisible with no boot catch-up |
| Lazy deletion: filter expired rows out of reads, delete when touched | No job and the least code | Data never leaves storage unless someone touches it, so the periods are cosmetic, and the retention predicate leaks into every session check and notification list |
| `pg_cron` | The database runs it without the application | An extension on the operator's PostgreSQL that D-069 never promised, and a schedule that becomes database configuration |
| A blocking advisory lock | The run is guaranteed to happen | A request-serving process queues behind a delete, and a crashed holder stalls startup |
| One transaction for the whole run | The simplest code | A long lock over the largest table on a live instance, and a failure deletes nothing rather than most of it |
| A "run now" endpoint | An operator can force convergence | A second path into the same deletes, with its own authorization, rate limit and audit question, for a job that runs tomorrow anyway |

**Accepted costs.**

- **An in-process sweep dies with the server.** An instance that never restarts
  never notices a ticker that stopped, and nothing alerts on it.
- **The caps cannot be hurried.** A neglected instance converges over days, and
  the absence of a forced run is a decision, not an omission.
- **03:00 is a guess about quiet hours**, and an organisation that changes time
  zone moves its own schedule silently.
- **A failed sweep looks exactly like nothing to delete.** The log line is the
  only witness, and nobody is paged for it.
- **Deleted requests leave dangling audit references.** The trail keeps rows
  whose `entity_id` names a request that is gone — already the trail's accepted
  shape, since `entity_id` has no foreign key, now happening every day.
- **The first run competes with the boot it shares**, working through the
  largest table while the instance serves its first requests.
- **The two indexes cost every notification insert** so that one daily read can
  be a range instead of a scan.

**Left open.** Whether the schedule and the caps should ever be configurable,
which this decides as constants; whether an administrator should ever see "last
ran, deleted N", which would be a contract surface this decision does not
create; the exact SQL and column names, which are implementation; and whether
the archival tier D-072 left open needs a runner of its own, which is that
decision's question rather than this one.

**Resolves and amends.** It closes the sweep item at the head of §16 and the
deferral in §16.39 rule 9. It amends §16.36 rule 10 and its inventory, from
five performance indexes to seven; §16.39's "left open" list, whose first item
is this decision; the B10 row in §17; and the §12 register. It leaves D-072's
periods untouched: nothing here decides how long anything lives, only who
deletes it and when.

------------------------------------------------------------------------

## 16.41 Export: one read, two serialisations — and the import the MVP now needs

**Confirmed decision (D-074) — 28 November 2026.**

B19 asked how an exported hour is rounded; §16.33 answered what a reported
hour is and left CSV to "the deferred import/export decision"; and §16.7 had
carried six questions since 15 November without an answer. This takes up the
export half in full, and puts the import half back into the MVP's scope on the
owner's instruction — required, recorded, and not yet designed.

**The case this protects.** Nadia closes October for a funder and needs a
file, not a screen. If the file is assembled by a second query after the
totals, an approval landing between the two reads makes the CSV and the report
disagree, and the auditor holds two documents both signed by her. If the file
is a job she queues and collects, it exists somewhere afterwards with its own
retention question, and she has to remember it. And when the auditor asks how
the file left the instance, the request log answers "someone read a report" —
which is true of every administrator on every Tuesday.

**Decision in one line: the report route serialises as JSON or CSV from one
consistent read, administrator only, synchronous and streamed under a row and
time cap, with one audit row per started export — and an import, required in
the MVP, whose design is a decision still to be taken.**

**The rules.**

1. **One route, two serialisations.** `GET /v1/reports/hours` gains
   `format=json|csv`, defaulting to `json` when absent. Filters, scope checks,
   the four-hundreds and the 366-day cap are the route's existing ones and do
   not vary by format; the JSON body stays §16.33's, unchanged for every
   client that never sends the parameter. CSV is not a second route: a
   separate endpoint would drift from the predicate the totals are computed
   with, and the drift would stay invisible until two numbers disagreed.

2. **One read, one transaction.** Both serialisations come from a single
   read-only transaction at `REPEATABLE READ`: the grouped sums and the detail
   rows are taken from the same result set, so the CSV's rows add up to the
   JSON's `seconds` for the same range and filters. No second query after the
   stream begins, no snapshot materialised across requests (§16.1), and no
   `asOf` watermark dressed up as one.

3. **Synchronous, streamed, and bounded.** The response is produced in the
   request that asked for it and streamed as it is generated: no job, no
   queue, no stored artifact, no delivery by email — and therefore nothing to
   retain or expire. Before the first byte, the counted set is established
   with a `LIMIT 100001` probe; more than 100,000 rows is `413
   EXPORT_TOO_LARGE` with the count in `details`, and nothing is written to the
   response. A stream still running at 60 seconds is aborted rather than left
   to finish unobserved, and the client sees a truncated transfer, which is how
   it knows not to use the file. A client that needs more than the cap narrows
   the range, exactly as §16.33 answers a 367-day request.

4. **What a CSV row holds.** A header row and then one line per counted entry
   — precisely the entries §16.33 rule 1 counts, in the report's order:
   `workDate`, `memberName`, `memberId`, `project`, `activity`, `startedAt`,
   `durationSeconds`, `hours`, `approvalStatus`. `hours` is
   `durationSeconds / 3600` to two decimals, rounded half-up, computed once
   here and nowhere else — which settles B19. `memberName` is the display name,
   so an erased member's rows read "Former member" at the `id` that still marks
   one person's work (§16.38, D-071). No address and no `notes`: the file is a
   payroll input, not a second copy of the record. Instants are ISO 8601 in
   UTC; the file is UTF-8, comma-separated, quoted per RFC 4180, with the
   header naming each column as above.

5. **Administrators only.** The CSV is the bulk exit from the instance and is
   administrator-only even for a coordinator's own projects. A coordinator
   reports through the JSON route, scoped to their projects as §16.33 already
   scopes it; the file that can reconstruct the whole ledger in one request is
   one rule to state, test and audit, not one per grant.

6. **An import is required in the MVP, and is not designed here.** The
   recommendation was that the MVP ship without one; the owner set that aside
   on 28 November 2026. Import is in scope, is recorded as open, and takes the
   next numbered decision. It is registered as **B20 in §17 and flagged
   *contract*:** a route the MVP must ship cannot be written out of the
   contract. **Resolved 28 November 2026 (§16.42, D-075)** — every question
   below is answered there. This rule fixes only the questions that decision
   must answer, so that it is taken up against the record rather than beside
   it:

   - **Who may import.** The authority is the export's mirror or narrower: an
     administrator, with the act named in the audit trail.
   - **What may be imported.** Members, assignments and time entries are the
     plausible set. The decision says which, and refuses the rest rather than
     accepting a file whose rows have nowhere to land.
   - **Validation through the same rules.** Imported rows pass §16.37's
     constraints and the routes' validation, or the decision names the subset
     that does not apply and why. A second write path that skips an overlap
     check, an eligibility rule or a state transition is the silent breach
     §16.37's rejected alternative warned about.
   - **Attribution.** Whose work it is, and which administrator imported it —
     without inventing a session for somebody who never signed in and without
     making the importer the author of the hours.
   - **Anchors.** §16.36's left-open question stands: whether the source's
     local anchors are preserved or re-derived in the target's zone. The
     default there is preserving, and the import decides it rather than a
     script.
   - **The install epoch.** §16.36 rule 12 bumps `e` when the database is
     "replaced by an import". The import decides whether every import does;
     an import that rewrites history must, because a client's cursor into the
     old record is then meaningless.
   - **Re-running it.** D-049's identity rules apply: a re-uploaded file, or a
     retry after a timeout, must not double the record. The decision chooses
     between a client-supplied batch id and content-derived identity, and says
     what happens to rows that already exist.
   - **Audit.** One row per import, with `import` joining §16.34's vocabulary,
     naming the uploader, the counts and whatever identifies the file.
     Whether that is one row per file or one per row is the decision's.

   Until then, no import route, script or console procedure is specified by
   this record, and no existing constraint is relaxed to make room for one.

7. **One audit row per started export, written before the stream.** The row is
   `action = "export"`, `entity_type = "user"`, `entity_id` = the caller, with
   `changes` holding the filters (`from`, `to`, `groupBy`, `format`) and
   `before: null`, carrying the request's own `requestId`. It is written after
   the cap check and before the first byte, so a refused or over-cap request
   leaves none and a file that reached a client always has one. This amends
   §16.34 rule 7, which said a report leaves no row, and adds `export` to rule
   8's vocabulary. The grouped JSON remains an unaudited read, because it never
   leaves the instance as a document.

8. **What does not change.** `GET /v1/me/export` (§16.19 rule 5) stays the
   synchronous, self-service JSON of a person's own data, and it is not
   audited: it is the caller's own copy. No PDF, no scheduled or emailed
   export, no stored file, no per-project coordinator CSV, and no change to the
   report's predicate, grouping or 366-day cap.

**The shapes.**

```http
GET /v1/reports/hours?from=2026-10-01&to=2026-11-01&groupBy=project&format=csv
Authorization: Bearer eyJhbGciOi…
Accept: text/csv
Content-Disposition: attachment; filename="hours-2026-10-01-2026-11-01.csv"
```

```csv
workDate,memberName,memberId,project,activity,startedAt,durationSeconds,hours,approvalStatus
2026-10-31,Dee Okafor,8c2a…,Saturday Pantry,Sorting,2026-10-31T09:00:00Z,14400,4.00,approved
2026-10-31,Dee Okafor,8c2a…,Saturday Pantry,Sorting,2026-10-31T14:30:00Z,10800,3.00,approved
2026-10-30,Former member,4f19…,,Outreach,2026-10-30T10:00:00Z,7200,2.00,not_required
```

A range over the cap, refused before any output:

```json
{
  "error": {
    "code": "EXPORT_TOO_LARGE",
    "message": "This export has 148,213 rows; the limit is 100,000. Narrow the range.",
    "details": { "rowCount": 148213, "limit": 100000 },
    "requestId": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a63"
  }
}
```

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **`format` on the report route, one `REPEATABLE READ` read, streamed, capped (recommended)** | The file cannot disagree with the report it came from, and there is nothing to store, deliver or expire | A stream that hits the time cap arrives truncated, and a big range is refused rather than queued |
| A separate `/v1/reports/hours.csv` route | A clean `Accept`-less contract for file clients | Two routes over one predicate, which drift the first time one is edited; the totals and the file then disagree with no error anywhere |
| Assemble the CSV from the JSON response client-side | No server work at all | The client needs every page of a route that does not return entries, and JSON grouping cannot reconstruct per-entry rows |
| An asynchronous job with a download URL | No request lives long, and a 500,000-row export becomes possible | A stored artifact that needs retention, expiry, access control and a cleanup nobody scheduled; the sweep in §16.40 is not extended by this decision |
| No row cap, only a timeout | Every honest range succeeds | One careless `from=2020` streams a year of entries through a request worker, and the timeout punishes the big customer, not the accidental one |
| `/v1/me/export` reused with a member filter | No new route | It is a person's own data by construction (D-052); widening it to other people's hours turns a self-service right into an administrator's bulk read with no separate rule |
| Coordinator CSV for their own projects | Coordinators prepare funder files themselves | A second authorization rule per file, and the JSON report already answers the scoped case |
| An `audit_log` row per exported row | The trail names every row that left | The trail becomes a copy of the export, grows by 100,000 rows a request, and answers a question nobody asks |

**Accepted costs.**

- **The caps refuse a whole year in one file.** 100,000 rows is months for a
  small organisation and a season for a large one; beyond it, the answer is
  several exports and a spreadsheet that adds them up.
- **A truncated stream is a real failure mode.** The client learns from a
  broken transfer, not from an error body, and a file that looks complete but
  was cut at 59.9 seconds would be worse than one that fails loudly.
- **The audit row counts exports, not readers.** An administrator who exports
  the same range weekly leaves a row every time, and the trail's growth is now
  driven partly by a read.
- **One file can reconstruct the ledger.** Administrator-only is a boundary,
  not a safeguard: anyone with that role gets everything the reports count, in
  one request, and no per-project logging distinguishes the file from the
  screen.
- **The import is a promise, not a mechanism.** Until its decision lands, a
  migration from another system is a script somebody writes, and the record's
  constraints are the only thing it has to respect.

**Left open.** ~~The import, in full (§16.7's remaining half, registered as B20
and contract-blocking)~~ — decided 28 November 2026 (§16.42, D-075). Whether a
coordinator may ever receive a CSV for their own projects, which is an
administrative widening if it happens. Whether the row and time caps become
configuration (`100,000` and `60 s` are constants here), and whether a capped
range should offer a "split into months" affordance instead of a refusal — a
client's business, and the contract's error already says the count. Whether
`hours` should also appear in the JSON body, which would duplicate `seconds`
in a second unit for clients that already divide. Whether an export of the
audit trail itself (§16.34's left-open item) reuses this decision's format
parameter or is a separate route. And the CSV's exact dialect beyond RFC 4180
— byte-order mark, line ending, decimal separator under a non-English locale —
which is implementation, not contract.

**Resolves and amends.** It resolves B19 (§17), settling exported hours at two
decimals half-up, and closes the export half of §16.7 (D-036), whose six
questions are answered there in place. It amends §16.33 rule 13 (the CSV is
no longer a pure read) and its "left open" list, which is why B19 leaves the
list; §16.34 rule 7 (one read is audited) and rule 8 (`export` joins the
vocabulary); §16.19 rule 5 (which export is which); §16.36 rule 12 (an import
is now in scope, and the epoch question is its own); §16.37's left-open list
(whether an import goes through the constraints); §16 head item 1 and the
resolved list beside it; the B19 row in §17; the new B20 row there, which it registers as contract-blocking and D-075 later resolves; and the §12 register. It reverses
the recommendation it was presented with on one point only: the import is in
the MVP, and this record says so rather than leaving the absence to be
inferred.

------------------------------------------------------------------------

## 16.42 Import: one CSV of entries, checked by the routes' rules — and what a valid file must contain

**Confirmed decision (D-075) — 28 November 2026.**

§16.41 put the import back into the MVP's scope and listed eight questions it
would have to answer without answering them; B20 recorded it as the one item
blocking the contract. This decides it — the route, the file, the checks, the
attribution, the audit — and writes the file's requirements in the language of
whoever prepares the spreadsheet rather than in the language of the schema,
because an import is only as good as the file it is handed.

**The case this protects.** Hearth & Hands has run for three years on a
spreadsheet: forty volunteers, six projects, nine thousand rows of hours.
Nobody will re-key them. The administrator uploading the file is not a
developer — she needs to know what each column means, why a row was refused,
and that a half-imported file cannot happen. And afterwards the record has to
say what arrived, from which file and through whose hands, without pretending
that nine thousand creates each happened one at a time.

**Decision in one line: one `POST /v1/imports` takes a CSV of time entries
against members, projects, activities and assignments that already exist;
every row is checked by the routes' own rules; the whole file applies or none
of it does; duplicates are refused by the file's fingerprint and by content;
one `import` audit row records the file and no per-entry rows are written; and
the import does not bump the install epoch.**

**The rules.**

1. **Entries only, against references that already exist.** The import creates
   no members — people are created by an administrator and credentials are not
   an import's to invent — and no projects, activities or assignments. Every row names a
   member by address, a project and activity by name, or a project-less
   description; each must already exist, and an unknown or ambiguous reference
   is a row error. The assignment history therefore has to be in place first,
   through the ordinary routes or a script driving them, because §16.24's
   eligibility is what makes an imported hour mean anything. Rejected: letting
   the file create one assignment per person and project spanning the imported
   dates, which fabricates periods nobody entered, widens eligibility for
   later backdated submissions, and would have to settle §13 item 4 first.

2. **One CSV, the export's dialect, an exact header.** RFC 4180, UTF-8, ISO
   8601 instants in UTC, `workDate` as the local date the hours belong to. A
   header row is required and must carry exactly the nine column names listed
   under *The columns* below, in any order; a missing, extra or renamed column refuses the file,
   because a shifted column imports the wrong thing silently. `local_anchor` is
   derived in the organisation's time zone: a CSV carries no source zone, so
   §16.36's left-open anchor question is answered for imports by re-deriving.
   JSON is rejected — a second shape to validate for no user.

3. **The routes' rules, the whole file or none of it, and a dry run.** Every
   row is validated by the same rules `POST /v1/time-entries` applies: the
   60–86,400 second bounds (§16.13), the five-minute future tolerance and the
   one-day tolerance on a duration-only work date (§16.24), assignment
   eligibility, the activity belonging to the stated project, and §16.37's
   decision fields. Overlap stays advisory and non-blocking (§16.14). One
   transaction covers the file: any row error applies nothing, the response is
   D-039's `400 VALIDATION_FAILED` — never a second validation status — with
   up to 100 `details.errors` entries of `{path, code, message}` where `path`
   is `rows[118].memberEmail`, and `truncated` when there were more. A dry run
   (`?dryRun=true`) returns the same report, writes nothing and leaves no audit
   row.

4. **The member is the author, the administrator is the actor, and only
   accepted history imports.** `volunteer` is the matched member; `submittedAt`
   is the import instant; the importer is never the author of an entry.
   `approvalStatus` must be `approved` or `not_required`; `pending` and
   `rejected` are row errors, because a migration carries what was accepted and
   an unaccepted claim belongs in the app. An imported approval sets
   `reviewedBy` to the importing administrator and `approvedAt` to the import
   instant, satisfying §16.37, and the audit row records the approval as
   asserted with the file rather than performed in the app.

5. **Duplicates are refused, never skipped.** The SHA-256 of the body is
   recorded with the import, and re-uploading an applied file returns `409
   IMPORT_ALREADY_APPLIED` naming when it was applied. Within the file and
   against the record, two rows describing the same session — same member, work
   date, start instant and duration — are a row error. There is no silent
   skip: a skipped row looks exactly like a successful import.

6. **Synchronous and bounded by the route's own cap.** `POST /v1/imports` takes
   the body streamed and applies it in the request; no job, no queue, no stored
   file, nothing to retain. The limits are 10,000 rows, 1 MiB — D-053's existing
   body cap, which is not raised for this route — and 60 seconds; over a limit
   is `413 IMPORT_TOO_LARGE` before the file is parsed. A larger history is
   several imports, each complete.

7. **No install-epoch bump.** §16.36 rule 12 assumed an import might bump `e`.
   It should not: this import only inserts, and inserted rows take new
   `change_seq` values, so an existing cursor picks them up rather than missing
   them. Only a restore rewinds the counter. **Amended 28 November 2026 (§16.36
   rule 12):** the bump follows a restore, or a future import that rewrites or
   deletes, which this one never does.

8. **Administrators only, one audit row for the file, and none per entry.**
   Instance-wide, mirroring the export (§16.41 rule 5). The applied import
   leaves one row: `action = "import"` (joining §16.34's vocabulary),
   `entity_type = "user"`, `entity_id` = the caller, and `changes` holding
   `{ kind, fileName, sha256, rowCount, firstWorkDate, lastWorkDate }` with
   `before: null`. It is written in the import's transaction, so a refused or
   dry-run file leaves nothing. Imported entries get **no** `created` row of
   their own: one file is one act, and ten thousand rows would state one fact
   ten thousand times. This amends §16.34 rule 1, and §16.42's accepted costs
   own what it gives up.

**What a valid import file must look like.** Written for the person preparing
it, because this is the part an organisation will read.

*The file itself.*

- One plain CSV — the format Excel, Numbers and Google Sheets all save as
  "CSV" (in Excel, choose **CSV UTF-8**). One row is one time entry.
- The first line is the header. It must contain exactly these nine names, in
  any order, spelled as shown: `memberEmail`, `workDate`, `startedAt`,
  `durationSeconds`, `project`, `activity`, `description`, `approvalStatus`,
  `notes`. A missing, extra or misspelled column is refused.
- One entry per row. No blank rows in the middle, no totals row, no empty
  trailing columns.
- At most 10,000 rows and 1 MiB, and it must upload within 60 seconds. A bigger
  history is several files — by year, by project — each one complete.
- Dates are `YYYY-MM-DD`. Times are ISO 8601 in UTC and end in `Z`, for example
  `2026-10-31T09:00:00Z`.
- A cell containing a comma must be in quotes (`"Saturday Pantry, main hall"`);
  a quote inside a cell is written twice. Leave an optional cell empty rather
  than writing `NULL`, `-` or `n/a`.

*The columns.*

| Column | When it is required | What goes in it |
|---|---|---|
| `memberEmail` | Always | The volunteer's email address as it appears on their account; case does not matter. The person must be a current member — not someone whose membership was removed, and not an erased account. |
| `workDate` | Always | The calendar date the hours belong to, in the organisation's time zone. For a night shift this is the date the work is attributed to, not the date it ended. |
| `durationSeconds` | Always | How long the work lasted, in whole seconds, from 60 (one minute) to 86,400 (24 hours). Four hours is `14400`. |
| `approvalStatus` | Always | `approved` if the hours were checked and accepted, or `not_required` if no approval was needed when they were recorded. `pending` and `rejected` cannot be imported. |
| `project` | When `activity` is filled | The project's name as it appears in the app. If the project has since been archived, the work date must fall before the day it was archived. |
| `activity` | When `description` is empty | The activity's name within that project, as it appears in the app. |
| `description` | When `activity` is empty | What the work was, for an entry with no project — the same free text the app asks for on a project-less entry. |
| `startedAt` | Optional | When the work began, as an ISO 8601 UTC time. Leave it empty when the spreadsheet only has a date and a length; the entry then sits at the bottom of its day. If filled, it may be at most five minutes ahead of the current time. |
| `notes` | Optional | The note the app will show on the entry. |

*Rules the whole file must satisfy.*

- The person must have been assigned to that project on that work date. An
  assignment that has since ended still counts for the dates it covered.
- The activity must belong to the stated project, and both must exist under
  exactly that name. Two projects with the same name are reported, not guessed
  between.
- A work date may be at most one day ahead when no start time is given.
- Overlapping entries are allowed. The app flags overlaps for a reviewer and
  never refuses them, and the import behaves the same way.
- No two rows — and no row against hours already recorded — may describe the
  same session: same person, same work date, same start time, same length.
  Such a row is reported, never skipped.
- Everything or nothing: one bad row means nothing from the file is imported.

*What happens when something is wrong.*

- The file is not imported. The response lists up to 100 problems, each naming
  the row number (the header is row 1), the column and what to fix. Fix the
  file and upload the whole thing again.
- A dry run — the same upload marked `dryRun=true` — returns that list and
  imports nothing, so a large file can be checked before it counts.
- Uploading a file that has already been imported is refused, with a message
  saying when it was applied.

*A worked file, three valid rows.*

```csv
memberEmail,workDate,startedAt,durationSeconds,project,activity,description,approvalStatus,notes
"dee.okafor@example.org",2026-10-31,2026-10-31T09:00:00Z,14400,Saturday Pantry,Sorting,,approved,Morning shift
"dee.okafor@example.org",2026-10-31,2026-10-31T14:30:00Z,10800,Saturday Pantry,Sorting,,approved,Afternoon shift
"marisol.vega@example.org",2026-10-30,,7200,,,Outreach at the market,not_required,No project code on the sheet
```

*A file that cannot be imported.*

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "The file could not be imported: 2 problems found.",
    "details": {
      "errors": [
        { "path": "rows[118].memberEmail", "code": "IMPORT_MEMBER_UNKNOWN",
          "message": "No current member has this email address." },
        { "path": "rows[118].workDate", "code": "DATE_NOT_ELIGIBLE",
          "message": "This person was not assigned to Saturday Pantry on 31 October 2026." }
      ],
      "truncated": false
    },
    "requestId": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a63"
  }
}
```

*What an import never does.*

- It creates no accounts, projects, activities or assignments. Everything it
  names must already be there.
- It never changes or deletes an existing entry. A wrong import is corrected by
  deleting its entries in the app, or by importing the right file after those
  deletions.
- It does not read `.xlsx`, `.ods`, PDFs or a spreadsheet link. Save as CSV
  first.
- It keeps no copy of the file: nothing is stored after the request ends.

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **One CSV of entries, whole file or nothing, one audit row (recommended)** | A migration that either lands complete or not at all, with one clear account of what arrived | A single typo refuses the file, and the trail cannot show one imported entry being created |
| A partial import that keeps the good rows | One upload gets most of the way | A half-applied migration is indistinguishable from a complete one, and the operator must work out which half landed |
| Import that creates members and assignments too | A whole migration in one file | Fabricated credentials, fabricated assignment periods, and eligibility that no longer means anything |
| JSON or a spreadsheet file accepted as well | No "save as CSV" step | Three parsers, three sets of errors, one contract |
| Per-entry `created` audit rows | Every imported entry has a history like any other | 10,000 extra inserts in the import's transaction to restate one fact, and a trail that looks like a burst of activity nobody performed |
| Silent skipping of duplicates | A re-run "just works" | A skipped row is indistinguishable from an imported one, which is the failure mode the whole file refused to have |
| An asynchronous import job | No request lives long, and files could be larger | A stored file, a progress surface, an expiry and a worker — for a one-time migration that fits in a minute |

**Accepted costs.**

- **An imported entry's history starts empty.** `GET /v1/audit-log` filtered
  to one imported entry returns nothing, because the batch row names the file
  and not the row. The entry's `submittedAt` marks it as imported, and the batch
  row is the trail's only account of it.
- **The whole file is hostage to its worst row.** Ten thousand good rows wait
  for one bad address, and a large migration is several rounds of fix-and-retry.
- **`reviewedBy` overstates what happened.** An imported `approved` row names
  the administrator who uploaded the file, not the person who once checked the
  hours; only the audit row's wording tells them apart.
- **The 1 MiB cap is the route's, not the import's.** A file of very long notes
  reaches the body cap before the row cap, and the answer is a smaller file.
- **Duplicates depend on the file being honest about times.** Two genuinely
  separate sessions with the same start and length need a distinguishing note,
  and a spreadsheet with rounded start times will trip the check.
- **No undo.** A file imported into the wrong organisation period is corrected
  one deletion at a time.

**Left open.** Whether a second file kind ever ships — members, projects,
activities or assignments — which would settle §13 item 4 first; whether an
import may ever update or delete an existing entry, which is also what would
make the install epoch bump; whether the 10,000-row and 60-second limits become
configuration (`1 MiB` is not ours to change while D-053 stands); whether a
failed import should be downloadable as a file of just its bad rows, which
would be a second output format; whether the batch row should carry the list of
entry ids it created, which would make the trail complete at the price of a row
that grows with the file; and the exact `notes` length limit, which remains the
entry route's own rule rather than this decision's.

**Resolves and amends.** It resolves B20 (§17) — the last open item on the
contract's critical path — and answers the import half of §16.7 in place. It
amends §16.34 rule 1 (the import is the one accepted write that leaves a batch
row rather than one per row) and rule 8 (`import` joins the vocabulary);
§16.36 rule 12 (no epoch bump for an insert-only import); §16.37's left-open
question (imports write *through* the constraints); §16.4's 409 and 413 rows
(`IMPORT_ALREADY_APPLIED`, `IMPORT_TOO_LARGE`); §16.41 rule 6 and its left-open
list; §16 head item 1 and its resolved list; the B20 row in §17; and the §12
register.

------------------------------------------------------------------------

## 16.43 Counting for UI elements: one caller-scoped route, three integers, no new index

**Confirmed decision (D-076) — 28 November 2026.**

§16.5 deferred counting out of the list envelope, §16.21's accepted costs said
the unread badge "needs its own small endpoint", and §16.35 said that endpoint
was still deferred. It was the last open item at the head of §16, and three
sections were contradicting nothing while pointing at it.

**The case this protects.** A coordinator with four projects opens the app and
sees one number over the approvals tab. If that number came from paging the
queue, it would be right only after the client had read every page — and a
badge of "40" on a queue of 43 is worse than no badge. If each project card
carried its own count, the four numbers would add up to a fifth number nobody
computes, and an approval landing between two card reads would make them
disagree. And if the counter lived in the list body, every scroll page of every
collection would pay for an aggregate the screen does not show.

**Decision in one line: `GET /v1/me/counts` returns three caller-scoped
integers — unread notifications, approvals awaiting the caller, and assignment
requests awaiting the caller — computed at read time from the same predicates
as the lists they summarise, on existing indexes or on §16.36 rule 11's
accepted scan, adding no index; the coordinator's badge is one number across
all their projects; and no list, resource or mutation gains a count.**

**The rules.**

1. **One dedicated route, caller-scoped.** `GET /v1/me/counts`, authenticated,
   returns the badges for the caller's own scope and nothing else. It sits
   beside `/v1/me/export` (§16.19 rule 5), so the namespace already exists. It
   is not a resource field, not list metadata, and not a general aggregate
   query: each of those would put a counter in a shape that other decisions
   have already fixed.

2. **Three counters, each the size of a list the caller can open.**

   | Key | What it counts | The list it summarises |
   |---|---|---|
   | `unreadNotifications` | the caller's own unread mailbox rows | `GET /v1/notifications?unreadOnly=true` (§16.35) |
   | `pendingApprovals` | pending entries in the caller's approval scope | `GET /v1/time-entries?approvalStatus=pending` (§16.21, §16.25) |
   | `pendingAssignmentRequests` | pending requests awaiting the caller's decision | the coordinator's request queue (§16.21) |
   | `pendingProjectCreationRequests` | pending project-creation requests awaiting the caller's decision — administrators only, and only while `projectCreationRequiresApproval` is on (§16.58, D-091) | `GET /v1/project-creation-requests?status=pending` (§16.57) |

   Each is defined by the **same predicate as its list**, not by a separate
   definition; a badge that counts one thing above a list that shows another is
   the failure this rule exists to prevent. **The coordinator's badge is one
   number across all their projects** — exactly the queue the route opens,
   which a coordinator then filters by project if they want to. There are no
   per-project counts in the MVP: a second surface would need a second
   authorization rule, and its numbers would have to agree with this one.

   **Amended 30 November 2026 (§16.58, D-091):** a fourth row —
   `pendingProjectCreationRequests`, the queue §16.57 created — so an
   administrator's badge set is the project-creation queue as well. It is
   present only for an administrator and only while the setting is on, and the
   restriction on per-project counts is unchanged.

3. **A flat body, `computedAt`, and absence rather than zero.**

```http
GET /v1/me/counts
Authorization: Bearer eyJhbGciOi…
```

```json
{
  "unreadNotifications": 3,
  "pendingApprovals": 12,
  "pendingAssignmentRequests": 2,
  "computedAt": "2026-11-28T10:14:00Z"
}
```

   A volunteer has no approval queue, so the key is **absent**, not `0`:

```json
{
  "unreadNotifications": 0,
  "pendingAssignmentRequests": 1,
  "computedAt": "2026-11-28T10:14:03Z"
}
```

   Present means "this is your queue and this is its size", including zero.
   Absent means "there is no such queue for you". `computedAt` follows
   `GET /v1/projects/{id}/archival-impact` (§16.22 rule 7) and says when the
   figures were true.

   **Amended 30 November 2026 (§16.58, D-091):** an administrator's body carries
   a fourth key, `pendingProjectCreationRequests`, and for that one key absence
   has a second cause as well as a role: the setting is off, so the list it
   summarises answers `403` and there is no queue to open. The branch a client
   makes is unchanged — present, draw the screen and its badge; absent, do not —
   so no client has to read the setting to interpret the body.

4. **One statement, one snapshot, nothing stored.** The three counts are three
   scalar subqueries in a single SQL statement, so they are all as of one
   instant without a transaction wrapper or a `REPEATABLE READ` the route does
   not need. Nothing is cached, rolled up or written: no counter table, no
   `changeSeq` entry, no audit row, no notification, no `ETag`. A read that
   produces an integer has nothing to invalidate.

   **Amended 30 November 2026 (§16.58, D-091):** a fourth scalar subquery joins
   them for an administrator — `pendingProjectCreationRequests` — so the
   statement is four subqueries for that caller and three for everyone else, and
   still one statement and one instant.

5. **No new index — stated plainly, because this is the rule the record left
   open.** All three counters run on indexes that already exist, or on the scan
   §16.36 rule 11 already accepts. Specifically:

   - `unreadNotifications` reads one person's mailbox rows filtered on
     `read_at IS NULL`. The mailbox index
     `notifications (recipient_id, created_at DESC, id DESC)` narrows to that
     person's rows first, and the filter runs over tens of them. D-073 already
     rejected a partial index on `read_at IS NULL` for the retention sweep for
     exactly this reason.
   - `pendingApprovals` has **no** index that serves it and this decision adds
     none. It is a count of pending entries across the projects the caller
     coordinates or administers — the same query the approval queue runs, over
     the same rows — and §16.36 rule 11's sentence applies to it verbatim: "a
     filter over rows already scoped to a handful of projects, and an index now
     would be a guess carrying a write cost on the busiest table".
   - `pendingAssignmentRequests` is the same case. The existing
     `assignment_requests (volunteer_id, project_id)` partial unique index is
     per person, not per coordinator, so it does not serve this count; the
     count scans the pending rows and filters by project, as the queue does.
   - `pendingProjectCreationRequests` (§16.58, D-091) filters
     `project_creation_requests` on `status = 'pending'`. D-090 left that table
     unindexed on purpose, because "the table is read by one filtered list"
     (§16.37), and this count reads that same list — the smallest scan in the
     route, over a table that gains a row only when somebody asks for a
     project.

   **Therefore the performance inventory stays at seven** (§16.36 rule 10's
   list, as amended by §16.40) and this decision creates no index.
   **Amended 30 November 2026 (§16.58, D-091):** the inventory is **eight**, not
   seven — §16.51 (D-084) added
   `volunteer_assignments (volunteer_id, project_id, starts_on)` — and the fourth
   counter adds none either. If the
   pending sets ever grow past rule 11's measurement, the candidate indexes are
   a partial `time_entries` on the pending rows and a partial
   `assignment_requests` on the pending rows, ordered for the queues — but they
   are a later decision's to admit by measurement, not this one's to guess at.

6. **Staleness is stated, not papered over.** The badge is as fresh as the last
   ask: no push (D-068), no long-poll, no server-side refresh, no promise that
   a count matches a list read a second later. `computedAt` is the whole
   freshness story, and it is the client's business how often to ask. **A
   count never gates an act**: approve, reject, decide and archive each
   validate their own preconditions, so a stale twelve cannot approve a
   thirteenth.

7. **Nothing else gains a count, and a fourth counter is a decision.** List
   bodies keep `items`/`nextCursor`/`pageSize` (D-040, D-054); mutations return
   no counts (D-055); `archival-impact` remains the one purpose-built count
   route, because it names an act's consequences rather than a badge; the
   report's `entryCount` (§16.33) is untouched. A fourth key, a per-project
   count, or a count on a resource is a contract change recorded in §16, not a
   field a screen adds.

   **Amended 30 November 2026 (§16.58, D-091):** the fourth counter is decided
   in the way this rule required — `pendingProjectCreationRequests`, an
   administrator's project-creation queue while `projectCreationRequiresApproval`
   is on, with no per-project count and no count on a resource. A fifth key is
   now the reservation this rule carries.

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **One `GET /v1/me/counts`, three caller-scoped integers, no new index (recommended)** | One authorization rule, one place to add a key, and a badge that counts the list it sits above | A second request per screen, and three aggregates on instances large enough to notice |
| `total` in every list body | The figure arrives with the page it describes | An aggregate on every scroll page of every collection, and a number that implies a snapshot the design does not promise |
| Counts as fields on the profile, project and organisation resources | No new route | Each field carries its own authorization question, so an entity's shape changes whenever a screen wants a number |
| A counter table maintained by writers | Constant-time reads | Every writer must invalidate it, including a coordinator approving someone else's row — the argument §16.33 rule 3 makes against a rollup |
| Per-project badge counts on the project list | A badge per card | A second surface and a second authorization rule, and the cards cannot add up to the queue's number without a third count |
| Admit the two partial indexes now | The counts and their queues become range reads at any size | The inventory goes to nine on a guess, against the measurement rule that has kept it at seven |
| A generic `/v1/counts?of=unread` | One route for every future figure | An ad-hoc query surface with an authorization matrix and a contract entry per counter — the same work, spread thinner |
| Caching with `ETag`/`If-None-Match` | Cheaper polling | The conditional request still computes the count, and the validator then needs storing to save the one thing that was cheap |

**Accepted costs.**

- **Two requests where a screen shows a count and a list.** The badge and the
  rows can differ by a second, and nothing reconciles them.
- **Three aggregates per poll.** On an instance with a large pending set the
  route and the queue it summarises are equally slow, by §16.36 rule 11's
  deliberate choice.
- **A missing key is a contract detail.** Clients branch on presence, and a
  backend that starts sending `pendingApprovals: 0` to volunteers would change
  what the field means without breaking a status code.
- **No number on a project card.** A coordinator running four projects sees one
  badge and filters after opening the queue, which is fewer taps on a good day
  and one more on a bad one.
- **A volunteer cannot see how many of their requests are pending.** They know
  what they asked for; the badge counts what someone else must act on.
- **A fourth key whose absence has two causes.** Not an administrator, or the
  setting off, look the same in the body (§16.58, D-091).

**Left open.** Whether per-project counts ever appear (a second surface, and
its numbers would have to agree with this one); whether the two queue
candidates in rule 5 are admitted once §16.36 rule 11's measurement is met;
whether a fourth key — the caller's own outgoing pending requests — is worth a
badge, which no index would forbid; whether an `ETag`/`If-None-Match` pair ever
replaces `computedAt` polling; whether project cards should carry member or
hours figures, which are counts of something other than a caller's queue; and
whether push ever moves a badge without a fetch (D-068 rejected push for the
MVP).

**Amended 30 November 2026 (§16.58, D-091):** a fourth key exists, but it is the
administrator's project-creation queue, not the caller's outgoing requests; that
question remains open, and pending memberships join it as the next queue with
the same argument.

**Resolves and amends.** It resolves the counting item at the head of §16 — the
last one open there — and the deferral each of three sections was carrying:
§16.5's deliberately-absent paragraph ("deferred rather than rejected"),
§16.21's accepted cost about the unread badge and its left-open "counting
endpoints", and §16.35's note that the counting endpoint was still deferred. It
leaves §16.36 rule 11's index reasoning intact and records that these counters
run on the scan it accepts; it does not touch D-040, D-054, D-055 or §16.22,
and it adds no index — the inventory stays at seven. It also amends the §12
register. **Amended 30 November 2026 (§16.58, D-091):** the fourth counter this
section reserved is spent — `pendingProjectCreationRequests`, an administrator's
project-creation queue while the setting is on — and the inventory it left at
seven is eight since §16.51 (D-084); the fourth count adds no index either.

------------------------------------------------------------------------

## 16.44 The first administrator: one installation command, no route, no audit row

**Confirmed decision (D-077) — 28 November 2026.**

§3.2 has carried one open implementation issue since it was written — "a
trusted initial setup/bootstrap process is needed so that an organization has
its first administrator" — and §15.12 item 27 has carried it with a
conditional flag: Launch, and Contract "if it turns out to be a route rather
than an installation step". §16.17 then made it a per-instance problem by
making the deployment the tenant. Every instance needs its own first
administrator, and none can be inherited, imported, discovered from a
directory, or shared with another organisation's server.

**The case this protects.** A food bank's new server comes up with an empty
database. Three answers are available, and each of them fails in a way that
is invisible until it matters.

- *The first person to create an account becomes the administrator.* That
  needs an open registration route, which §3.2 no longer has (D-078, §16.45);
  while it existed, the first person to find the host owned the organisation's
  records before anyone at the food bank had typed a setting.
- *A setup page, reachable until it is used.* The route has to exist on every
  installation and refuse for ever after the first use. It guards exactly one
  act, it is unauthenticated by necessity, and a weakness in it is a
  takeover of the instance.
- *A migration that seeds a default organisation and a default account.*
  One install step, and the values are guessed: a name nobody chose, a zone
  that misfiles every hour recorded before anyone notices, and a well-known
  address and credential on every instance in the world.

None of the three needs the one thing that actually authorises the act: the
person who holds the server. The bootstrap is that person, at that shell.

**Decision in one line: `hourly bootstrap` is a command run at the instance's
own shell before the server first serves — it writes the organisation row, one
user and one active `administrator` membership in one transaction, refuses
when the instance already has an administrator, lets migrations and the
credential stay where their own decisions put them, and leaves no audit row,
because an installation has no authenticated caller.**

**The shape.** The command name is illustrative and not contract surface;
the arguments are.

```console
$ hourly bootstrap --organisation "Saturday Pantry" --timezone Europe/London \
    --email nadia@example.org --name "Nadia Osei" --submission-policy explicit
  schema 1 (up to date, 4 migrations)
  ✓ organisation "Saturday Pantry" — Europe/London
  ✓ administrator nadia@example.org
  This instance holds no credential yet. Issue an enrollment grant with:
  hourly enroll grant nadia@example.org
```

A second run, and the refusal is the guard rather than a failure:

```console
$ hourly bootstrap --organisation "Saturday Pantry" --timezone Europe/London \
    --email other@example.org --name "Other Person" --submission-policy explicit
error: this instance is already initialised — 1 active administrator exists.
       Nothing was written. The bootstrap creates the first administrator
       only; later ones are promoted through the membership route (§16.18).
```

**The rules.**

1. **An installation command, never a route, and never run at boot.** It is
   executed from the instance's own shell against its own database. No
   endpoint performs it, no request can trigger it, and the server never calls
   it on its own. This is item 27's own condition answered: the bootstrap is
   an installation step rather than a route, so its flag is **Launch** and the
   contract's list of blockers is unchanged by this decision.

2. **Three rows in one transaction, and no seed data in migrations.** The
   command inserts the single `organisation` row (`name`, `timezone` and the
   settings below), one `users` row and one `memberships` row with
   `role = 'administrator'` and `status = 'active'`. Committed together or not
   at all, so a failed run leaves a database indistinguishable from an
   unbootstrapped one. It creates no projects, activities, assignments, entries,
   notifications, grants or sessions. **A migration never writes the
   organisation row:** a fresh database holds none until an operator names one,
   because a seeded row would put a guess into the two columns every anchor
   (§16.36 rule 2), every report and the retention sweep's 03:00 run (§16.40)
   read.

3. **Five facts from the operator, and no prompt for anything else.** The
   email address, the person's display name, the organisation's display name,
   its IANA time zone, and the submission policy (§16.17, D-045). The address
   is compared and stored case-folded, which is how `users`' partial unique
   index already treats it (§16.37). The zone is required with no default:
   §16.36 rule 4 applies a zone at write time and never reinterprets history,
   so a wrong default silently misfiles hours that are already filed. The
   submission policy is asked for because no decision fixes its default and a
   null would be a state the schema refuses elsewhere. Everything else takes
   the value its own decision fixes — both switches `false` (§16.37 answer 6),
   the mailbox window `12` months and the resolved-request window `never`
   (§16.39, D-072) — and changing any of them afterwards is an ordinary
   settings act, not a re-installation.

4. **An existing address is adopted; an anonymised one is refused.** If a
   `users` row already holds the address — an account created by hand and
   awaiting approval, or one that predates the command — its membership is
   activated with `role = 'administrator'` rather than a
   second user being inserted. If that row has `anonymised_at` set, the command
   refuses: §16.38 says an erased person has no credential and their identity
   is not resurrected, and the `erased@invalid` sentinel must never become an
   administrator. The address is therefore the whole authorisation, which is
   why the operator types it and nothing infers it from "the first row in the
   table".

5. **The guard: refuse while any active administrator exists, and no
   `--force`.** The precondition is *no active `administrator` membership and
   no `organisation` row*; failing either, the command writes nothing, exits
   non-zero, and says which condition it found and that later administrators
   are promoted through §16.18's route. A `--force` flag would put the one
   guard against replacing a live instance's administrator a typo away from
   doing it. The legitimate second run is a restore of a backup taken before
   the bootstrap, which produces exactly the state the guard permits.

6. **It migrates first, under boot's own migrator and boot's own lock, and the
   server will not serve before the row exists.** The command applies pending
   migrations through the same code path and the same `pg_advisory_lock` as
   §16.36 rule 8, and refuses against a database newer than itself exactly as
   boot does (§16.36 rule 7). It therefore works whether or not the server is
   running, and cannot race a deployment. Correspondingly the server refuses
   to start when the `organisation` row is absent, with one log line naming
   the command, so there is no window in which the instance answers requests
   and holds no organisation. The install order is
   therefore fixed: configure the database, run the command, start the server.

7. **Credential-agnostic: it creates the identity, not the way in.** No
   credential of any kind is created here, and there is no special first
   sign-in. **Amended 28 November 2026 (D-078, §16.45):** the credential
   decision has landed and it needs nothing at install time — the
   administrator's first enrollment grant is issued afterwards by `hourly enroll
   grant`, a separate console command. This command therefore never handles a
   secret at all, and the paragraph about `argv` and environment variables has
   nothing left to guard.

8. **No audit row and no `changeSeq` entry.** The bootstrap is the one
   accepted write with no authenticated caller. An `audit_log` row must name
   an `actor_id`, and the only candidate is the new administrator — which
   would record them as having appointed themselves, a statement the trail
   would then assert as fact for ever. `action` therefore gains no word for
   it, and the evidence is the operator's own install log, the existence of
   the organisation row and the membership's `joined_at`. Every later act,
   including the first administrator's first approval, is audited normally, so
   the trail begins where a signed-in person begins.

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **One installation command at the instance's shell, refusing once an administrator exists (recommended)** | The act needs the server's own access; no route, no window, no known account | The operator needs shell access and the database URL |
| An unauthenticated first-run route, "claim this instance" | Installable from a browser | The route must exist on every instance and refuse for ever after one use, and anyone who reaches the host can attempt a takeover |
| "The first account to register becomes administrator" | No operator work at all | Whoever finds a fresh instance first owns the organisation's records, and the organisation has no say in who that is — with no self-registration (D-078, §16.45) the row would still be created by a stranger |
| Seeding the organisation row and a default administrator in a migration | One step, and every instance ends up in the same shape | A guessed name, a guessed zone in the column every anchor depends on, and a well-known account on every instance |
| A `--force` that rewrites the administrator | Recovery without a backup | The one guard against replacing a live instance's administrator becomes a typo away from removing its authority |
| An enrollment grant minted at install | The administrator could enroll before running a second command | A credential nobody asked for, left in an install log or the process list, and one more place a fresh instance can leak — which is why §16.45 puts the first grant behind a separate command |

**Accepted costs.**

- **Installation needs the shell.** An organisation that cannot reach its own
  server cannot bootstrap it. D-050 already assumes an operator who installs,
  backs up and monitors the instance, so this adds no new role — but it does
  mean there is no hosted path to a first administrator.
- **A bootstrapped instance is not yet usable by its administrator** until the
  first enrollment grant is issued. This decision provisions the person, not the
  way in, and does not pretend otherwise in its output. **Amended 28 November
  2026 (D-078, §16.45):** that is now one more command, not an undecided
  question.
- **The trail has no first entry explaining the first administrator.**
  "Who made this person an administrator?" is answerable only by whoever held
  the shell, which the application cannot attest and must not guess at.
- **A partial install is an error, not a state.** A server started before the
  command exits with one line rather than serving a degraded instance, so an
  operator who skips a step sees a failure instead of a working-looking
  service.
- **No supported recovery from a wrong first administrator.** Correcting the
  row means a console edit outside the contract or a restore; a lost credential
  is now a console-grant matter (§16.45), and the only supported repair for a
  wrong identity is the backup. **Amended 1 December 2026:** the
  lost-credential half is a rule now (§16.45 rule 9) rather than an aside; the
  wrong-identity half is still the backup, and that is the half this cost is
  about.

**Resolves and amends.** It resolves §3.2's open implementation issue in
place, §13 item 16 and §15.12 item 27 — the last with its conditional flag
answered as **Launch**, leaving the count of Contract items unchanged. It
extends §16.17's per-instance bootstrap sentence and its note about items 26,
27 and 31. It amends §16.34 rule 1 with a second, narrower exception than the
import's, §16.36 rule 8 with the installation's use of the same migrator and
lock and the server's refusal to start without an organisation row, and
§16.37's `organisation` row with the fact that the installation writes it. It
moves §15.12 item 27 out of the open list in §16's head and records itself in
the §12 register. It does not touch §16.18's promotion route, §16.42's import,
§16.23's sessions, or the credential.

**Left open, and not this decision's.** ~~The credential itself (§3.1, §15.12
item 26), which is what makes a bootstrapped administrator able to sign in~~ —
**resolved 28 November 2026 (D-078, §16.45):** it is an enrollment grant, and
the first one comes from `hourly enroll grant`;
the onboarding handshake and version negotiation (§16.17's own left-open
list); ~~email verification and the profile fields (item 23), for which no
column exists to set~~ — **settled 29 November 2026 (§16.54, D-087):** two fields,
self-service, and no verification; ~~whether an operator may recover a
locked-out instance without a backup~~ — **resolved 1 December 2026 (§16.45 rule
9):** by the same console command that issues the first administrator's grant,
which is a standing route rather than a `--force` on this command; and adding
further administrators, which is
§16.18's promotion route and never this command.

------------------------------------------------------------------------

## 16.45 The credential: an administrator issues an enrollment grant, and there is no password

**Confirmed decision (D-078) — 28 November 2026.**

§3.1 asked one question — password, one-time code, sign-in link or external
provider — and D-056 settled everything around it without answering it. The
owner then set four requirements for whatever would: nothing to remember, a
simple sign-in, the lowest possible cost, and no third party where avoidable.
None of §3.1's four options survives them, and this decides the fifth: **there
is no credential at all.** An administrator issues a single-use enrollment grant
for a named person; the person redeems it on a device, once, and receives a
session. Neither side ever holds a shared secret, and nothing has to be
remembered, mailed or bought.

D-077 (§16.44) deliberately left this open: its installation command creates
the first administrator and "creates no credential". This supplies the part it
withheld, and it does so without giving installation a credential to leak —
the first grant comes from a second console command, run by whoever already has
shell access, and no grant exists on a fresh instance until somebody asks.

**The case this protects.** Dee joins the Saturday Pantry in September. Priya
opens the app on 8 June, her last shift having been 12 March. Marcus's phone
falls in a puddle in October. Nadia, who coordinates, has no IT support and no
email server.

- Dee is enrolled at the same table where her membership is approved. Nadia
  shows her a QR on the induction sheet, with her name printed above the code;
  Dee scans it with the app she has just installed, confirms the host, taps once,
  and the phone answers "Signed in as Dee Okafor". She never sets a password,
  never receives an email, and never thinks about it again.
- Priya's app has been closed for three months. Nothing has expired, because
  the idle limit is 180 days and no credential was ever stored anywhere but her
  phone's keystore. She opens the app and the queue drains.
- Marcus's replacement phone has no session. Nadia reads him twelve characters
  down the phone, or he scans the QR in the photograph she took of his card. One
  device, one grant, spent on first use.
- Nadia's instance has no SMTP server, no domain verification, no vendor
  account and no monthly bill, because the design has no outbound mail and no
  third party in it.

Each of those is the same act seen from a different side: **one grant, one
device, one use.**

**Rules.**

1. **One grant, bound to the person it is for.** `enrollment_grants` holds
   `id`, `user_id`, `issued_by_user_id`, `code_hash`, `created_at`,
   `expires_at`, `consumed_at` and `attempt_count`. The grant names the person
   who will receive the session, never the issuer: a grant that carried the
   administrator's identity would enroll every volunteer as its issuer, which is
   the one thing Tailscale's auth keys warn about. `user_id` is `RESTRICT`
   like every other foreign key, and erasure destroys any live grant (§16.19).
   **Amended 28 November 2026 (D-082, §16.49):** a grant may also be issued for an
   identity whose membership was removed — a rejoin grant — and redeeming it
   creates the active membership in the same transaction that mints the session,
   so the one membership a rejoin produces is written by the act that admits the
   device (§16.49 rule 4).
2. **One token, two presentations.** Twelve characters of Crockford base32 —
   60 bits — written in three groups of four (`K7M2-QX4B-9RTD`). The alphabet
   omits I, L, O and U, input is case-insensitive and normalises the classic
   confusions, and both the QR and the spoken form carry the same twelve
   characters, so the server has one validation path. Stored only as
   HMAC-SHA256 with a server-side pepper: a code this short has few enough
   values that a bare hash would be brute-forced offline from a database dump.
   Unique on `code_hash`, which is §16.36 rule 10's fifth uniqueness rule and,
   being the lookup, no new performance index.
3. **A grant lives 48 hours by default.** Deployment configuration, 1 hour to 7
   days, read at issue time and stored on the row. Long enough to be printed on
   an induction sheet and used at the next session; short enough that a sheet
   left on a table stops being an account by the weekend.
4. **Single use, five attempts, then void.** Redemption is one statement: the
   row is consumed in the same transaction that mints the session, so a dropped
   connection cannot spend a grant without producing a token. A fifth wrong
   attempt voids the row outright rather than allowing a sixth. **Amended
   1 December 2026 — a spent grant is replayed for 120 seconds, not punished.**
   Single use is a statement about the write, and the write and the answer are
   not the same event: the transaction commits and the reply is then lost to a
   tunnel, a killed app, or a phone that changed networks between send and
   receive. The row is spent, the session exists, and the person holds neither —
   so the grant is used up and nobody can sign in, which is the one outcome the
   design cannot leave standing. The grace is §16.23 rule 6's, applied to the
   credential that has the same failure: a second `POST /v1/auth/enroll` carrying
   **the same code and the same `deviceLabel`**, arriving within 120 seconds of
   `consumed_at`, is not a redemption attempt. It increments no counter, voids
   nothing, writes no second `enrolled` row (rule 13), and answers `200 OK` with
   `Idempotency-Replay: true` and **the first redemption's session body** — the
   same session, the same access and refresh tokens, the same expiries — with
   D-055's signal reused here as §16.23 rule 6 reuses it there. The body is held
   in two columns beside the grant, `redeemed_device_label` for the label that
   asked and `redeemed_issued` for the body, bounded by `consumed_at`, for those
   120 seconds and cleared after them, under the at-rest treatment §16.23 already
   accepts for `previous_issued`: a live token exists in a second column for two
   minutes, and that column is treated as a secret. Any other arrival — outside
   the window, or with a different `deviceLabel` — is rule 5's ordinary `401`.
   **Reused 1 December 2026 (§16.46 rule 4):** the room door has the same failure
   and takes the same window — a repeated `POST /v1/auth/join` inside 120 seconds
   of the commit returns the admission's session body — but its key is the ticket
   code with the **address**, not a label, because at a door the identity is the
   address the person typed and a new label is the same person on a phone whose
   name nobody has chosen yet. The reasoning is otherwise this rule's: a lost
   answer is a lost answer, and a second appearance of a printed door is evidence
   of reading rather than of theft.
   **Reused 2 December 2026 (§16.49 rule 6):** the address door takes the same
   window and the same `200 OK` with `Idempotency-Replay: true` for its
   registration, keyed on the request token rather than on a body field, because
   that token is what the door already binds to one phone for one request.
   **A spent grant is not a spent refresh token, and its replay revokes
   nothing.** A refresh token is a secret whose second appearance is evidence of
   theft; a grant is printed above a name and photographed at a table, so its
   second appearance is evidence that somebody read the card. The session the
   first redemption minted belongs to the device that redeemed it and is ended
   from the device list (§16.23 rule 9), never by a stranger who has the card.
   Binding the replay to the label is what keeps one grant on one device: the
   honest retry is the same phone resending the label it already typed, a reader
   of the card has the code and not the label, and a reader who has both would
   have had the code before the person did and could have redeemed it first. The
   residual is stated rather than hidden: two devices sending the same twelve
   characters with the same label inside those two minutes share one session,
   and ending it from the device list ends both.
5. **Every failure is the same `401`.** Spent, expired, unknown and
   wrong-therefore-void all return `401 UNAUTHENTICATED` with no detail, under
   §16.23 rule 8. There is no address to look up, so the uniform answer is a
   property of the route rather than a mitigation inside it, and there is no
   dummy hash to compare. **Amended 1 December 2026:** rule 4's replay is the
   one answer to a spent code that is not a `401`, and it is not a failure — it
   returns the result of a redemption that has already happened, so it discloses
   nothing the code itself did not carry. Everything that is not a replay keeps
   the single answer: spent beyond the window, spent under another label,
   expired, unknown and voided by the fifth wrong attempt remain
   indistinguishable, in one envelope, at one status.
6. **The QR carries the address as well as the code, and the name travels on the
   card.** `hourly-enroll:1?host=pantry.example&code=K7M2QX4B9RTD`. §16.17 requires
   the app to show the host before any credential is sent, so scanning pre-fills
   the address and the app displays it for confirmation before the code leaves the
   device. The display name cannot stand beside it there: no route answers "whose
   grant is this code" without spending the grant, and none should be added —
   rule 4's five-attempt void bounds guessing at redemption, and a lookup that
   answered before spending would be an enumeration oracle that void does not
   cover. The name is therefore shown twice, either side of the request, and
   neither showing costs a route. **Before** it, on the artifact (CLIENT_REQS
   §3.3): the issue response already carries `user`, so the QR card, its
   photograph and its printout read "Dee Okafor · pantry.example", and the mix-up
   the old confirmation was for — two cards on one table — is caught by reading
   them. **After** it, on the phone (CLIENT_REQS §2.2): redemption answers with
   the session, the app calls `GET /v1/me`, and the first screen reads "Signed in
   as Dee Okafor at pantry.example" with a sign-out offered there, so a code taken
   from the wrong card is named and undone within seconds rather than discovered
   at the first entry. Neither is a proof of identity — the grant's binding is
   `user_id` (rule 1), and rule 8 is what keeps it on a membership that exists here — and
   the confirmation is a check on a mistake, not on an attacker.
7. **Four routes, and only one of them is unauthenticated.**
   `POST /v1/auth/enroll` takes `{code, deviceLabel}` and returns D-056's session
   response. `POST /v1/enrollment-grants` takes `{userId}` and returns
   `{code, expiresAt, user}` for an administrator to present. `DELETE
   /v1/enrollment-grants/{id}` cancels a grant that has not been redeemed; once
   redeemed it is a spent credential rather than a missing one, and cancelling it
   answers `409 INVALID_TRANSITION`.
   `POST /v1/me/enrollment-grants` lets a signed-in volunteer issue one for
   their own additional device, so a second phone never needs a coordinator. **Amended 28 November 2026 (D-080,
§16.47):** this route is the first thing a returning volunteer should be offered,
and the administrator's issue route above is the fallback at a room door. **Amended 28 November 2026
(D-079, §16.46):** these are the four *grant* routes, and the claim that only one
of them is unauthenticated is a claim about them. §16.46 adds two
unauthenticated routes of its own for people who have no account yet, §16.47 two
more for a sign-in ticket, and §16.49 three for an address-only request, so §16.23
rule 1 now counts nine in the whole API.
8. **Only a membership that exists may receive a grant: active, or removed for a
   rejoin.** A request naming a user with no membership here, or with a `pending`
   one, is refused with `409 INVALID_TRANSITION` rather than quietly turned into a
   grant nobody can use. **Amended 1 December 2026:** `removed` is admitted because
   the rejoin grant §16.49 rule 4 mints is bound to that identity and recreates the
   membership in the transaction that redeems it (rule 1); `pending` is not, because
   a pending application already holds a pending session (§16.46 rule 5) and a
   stranger has no `user_id` for rule 1 to bind. Approval and issue are
   one act, which is why §3.2's security requirement — that a pending
   membership must not provide access merely because the person can
   authenticate — holds by construction rather than by a route-level exception.
9. **The console is the operator's way to a grant — at installation, and after
   any later lock-out.** D-077's command creates the account and stops; a second
   command, `hourly enroll grant <email>`, prints a grant for it. The separation
   is the point: an installed instance that is never finished holds no
   credential at all, and the only person who can mint the first one is someone
   who already has the shell.

   **Amended 1 December 2026 — the same command is the recovery path, and the
   only one.** An administrator with no live session cannot be issued a grant by
   an administrator: rule 7's issue route needs a session, the volunteer's
   own-device route needs a session, and both room paths (§16.46, §16.47) end on
   a roll that only an administrator can approve. When the administrator is the
   only one, that loop has no exit — which is why §16.44's left-open question
   about recovering a locked-out instance without a backup is closed here rather
   than carried. The command therefore takes any address that already exists and
   holds an **active** membership — the check rule 8 makes at the route — and
   prints a grant under rules 2 to 4: twelve characters, the configured life,
   five attempts. It is the standing answer at installation and after a lost or
   replaced phone, a reinstall, a session ended from the device list, or the
   absolute limit. Two differences follow from the shell having no caller:
   `issued_by_user_id` has no authenticated person to name, so the command
   records **the person the grant is for** — a self-issued grant that confers
   nothing they do not already hold and keeps the column's `RESTRICT` foreign key
   honest; and the act writes no `enrollment_issued` row (rule 13), because that
   row must name an actor and the only candidate would be the recipient. The
   evidence is the operator's shell log, as it is for the bootstrap (§16.44
   rule 8). What the command does not do: create or promote an administrator
   (D-077's guard stands), issue for an `inactive` or removed membership, or
   change any limit in rule 3. Recovery belongs to whoever holds the server,
   which §16.44 already requires for installation.
10. **Redemption mints a session, and that is the whole of sign-in.** The
    response is D-056's, `201` with `Location`, through the same token pipeline
    as any refresh, so the client has one token path rather than two.
11. **No email anywhere.** The address is an identifier the organisation
    records, or that a person types at registration (§16.46), never a delivery channel; §15's "email notifications are out of
    scope" stays literally true, and no decision has to carve an exception into
    it.
12. **The session outlives the credential by design.** Idle limit 180 days,
    absolute limit 400 (§16.23 rule 5, amended). Re-enrollment is therefore a
    device event — a new phone, or a restore that loses the keystore entry —
    rather than an annual ritual. This is the trade the design makes: no secret
    to remember, and a person to ask when the device changes.
13. **Both acts are audited; neither is notified.** `enrollment_issued` records
    who handed access to whom, and `enrolled` records the redemption with the
    device label (§16.34, vocabulary extended). No notification type is added:
    D-068's thirteen stand, because the person is holding the phone when it
    happens. **Amended 1 December 2026:** *both* is true of every grant but one,
    and the exception is disclosed rather than implied — a grant minted at the
    shell by `hourly enroll grant` (rule 9) has no authenticated issuer, so it
    writes no `enrollment_issued` row, and its redemption's `enrolled` row is the
    first entry the trail carries for it. That is §16.44 rule 8's exception for
    the bootstrap, applied to the same absence of a caller.
14. **The client's storage obligations are part of the contract.** Tokens go in
    the Keychain with
    `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` and in Android
    Keystore-backed storage (§16.23 rule 11: `AfterFirstUnlock` rather than
    `WhenUnlocked`, because a refresh fired on a background wake cannot read a
    `WhenUnlocked` item, and `ThisDeviceOnly` is what keeps it off a backup and
    off another phone); Android's backup rules exclude them, and
    iOS clears them on a detected fresh install, because a restored or
    reinstalled phone that quietly resumes a session defeats the point of
    enrolling it. Scanning happens inside the app, never through a deep link: a
    URL scheme is squattable and a universal link would need associated domains
    on a hostname the app cannot know in advance. CLIENT_REQS.md carries the
    detail; this rule is what makes it contract rather than advice.

**The shapes.**

```http
POST /v1/auth/enroll HTTP/1.1
Content-Type: application/json

{ "code": "K7M2-QX4B-9RTD", "deviceLabel": "Pixel 8 — Dee" }
```

```json
{
  "session": {
    "id": "8a41c2d7-…",
    "deviceLabel": "Pixel 8 — Dee",
    "createdAt": "2026-11-28T09:12:00Z",
    "lastRefreshedAt": "2026-11-28T09:12:00Z",
    "current": true
  },
  "accessToken": "eyJhbGciOi…",
  "accessTokenExpiresAt": "2026-11-28T09:42:00Z",
  "refreshToken": "rt_9f2c7a1e5b…",
  "refreshTokenExpiresAt": "2027-12-31T09:12:00Z"
}
```

An administrator issuing one:

```http
POST /v1/enrollment-grants HTTP/1.1
Authorization: Bearer eyJhbGciOi…
Content-Type: application/json

{ "userId": "n4d1…" }
```

```json
{
  "grant": {
    "id": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a71",
    "code": "K7M2-QX4B-9RTD",
    "expiresAt": "2026-11-30T09:12:00Z",
    "user": { "id": "n4d1…", "displayName": "Dee Okafor" }
  }
}
```

**Accepted costs.**

- **A live grant is an account for 48 hours.** Whoever scans it first is that
  person. Single use, a 48-hour life, the cancel route, the name on the
  confirmation screen, an audit row and the session list are the whole defence,
  and they are adequate rather than strong.
- **A lost phone is a 400-day session.** Revocation lands on the next request
  because `sid` is checked on every one, but somebody has to notice and revoke.
- **No self-service recovery.** A locked-out volunteer waits for a coordinator.
  For an organisation that already gates access on a coordinator's approval,
  that is the same conversation rather than a new one, and 400 days makes it
  rare. **Amended 1 December 2026:** the last administrator has one way out and
  it is not self-service either — `hourly enroll grant` at the instance's shell
  (rule 9). A one-person organisation usually *is* its operator, which makes that
  a two-minute fix at a terminal; where it is not, the administrator waits for
  whoever installed the instance, and an instance whose operator has vanished is
  a backup question rather than a credential one.
- **Possession only, single factor.** The same assurance class as a password and
  no better in kind; the device lock is doing the real work, as §16.23 already
  says. A copied refresh token is caught by rotation and reuse detection, not by
  the grant.
- **Twelve characters to read aloud.** Over a bad line this will sometimes be
  mistyped; Crockford's alphabet and five attempts absorb it, and the QR is the
  default path for a reason.
- **A camera permission in a time tracker.** It is used for one screen, it must
  be declared in the store listing, and a volunteer who denies it needs the
  typed path to work.
- **Client work the server does not need.** The scanner, the QR renderer, the
  confirmation screen and the storage hygiene are all app-side.
- **A console step after installation.** Two commands instead of one, and an
  operator who walks away after the first leaves an instance nobody can sign in
  to — which is the intended state rather than an accident.

**Rejected alternatives.** A password (a secret to remember, reused, reset by
phone, and the one thing an administrator can silently take over); passwordless
email (§15 has no outbound mail; the vendor, DNS records, abuse caps and NIST
deviation are all new costs, and NIST SP 800-63B-4 forbids email for
out-of-band authentication outright); passkeys (a per-instance RP ID needs
associated domains compiled into the app, and §16.17 says the hostname is not
knowable in advance); TOTP (a shared secret at rest, and six digits at every
sign-in); a hardware key (€20–30 per volunteer and one more thing to lose);
mTLS (provisioning needs the channel it is meant to establish, and there is no
recovery); a device key signing every refresh (the benefit overlaps D-056's
rotation and reuse detection, at the price of native cryptography in a
volunteer app); and a coordinator approving a code the new device displays
(the owner preferred issue-then-redeem, and it needs a coordinator present); and
a recovery route, or a set of pre-issued recovery codes, for an administrator who
has lost their session (an unauthenticated route guarding administrator access is
a takeover on every instance, and a second long-lived credential is the one thing
D-078's first line says does not exist — the shell the instance was installed
from already holds that authority, so rule 9 is where it is spent).

**Left open.** Whether the 48-hour life and the 1-hour-to-7-day range are an
organisation setting or deployment configuration (configuration here, as with
§16.23's limits); whether an administrator may issue a batch for an intake and
print them together, which D-079 answers as no — §16.46 opens a join ticket
instead; whether a grant may be issued to an `inactive` membership
as opposed to a removed one; whether the QR payload should be signed so the app
can verify the host without a request; and the exact wording a volunteer sees
when a grant is spent, which is the client's business.

**Resolves and amends.** It resolves §3.1 and the credential half of §15.12
item 26, and it supersedes §3.2's confirmed self-registration, which is a
confirmed decision rather than an open question and is therefore amended in
place. It amends §3.2's closing clause about the installation creating no
credential, because this decision is where that credential now comes from;
§16.23 rules 1, 5, 8 and 10, its multi-factor paragraph, its boundary with
§3.1, its "left open" list, one of its accepted costs, and its sign-in example;
§16.17's onboarding bullets and its open registration-scope question; §16.19
rule 2, where there is now no stored credential to destroy; §16.34 rule 8's
vocabulary; §16.36 rule 10's count; the §12 register; and the B14 row in §17.
It leaves §15.12 item 27 to D-077, which resolved it, and adds no notification
type, no performance index, no dependency and no third party.

------------------------------------------------------------------------

## 16.46 A room, one slide, twenty strangers

**Confirmed decision (D-079) — 28 November 2026.**

Every path in §16.45 begins with an administrator naming a person. A grant is
bound to `user_id`; rule 8 refuses anyone with no membership here or a pending one; the
console command takes an address that must already exist. That assumption is
right for a volunteer of a year who has changed phones, and for a coordinator
adding a second device. It is wrong at the door of an orientation, where the
organisation has never heard of the person asking to join.

**The case this protects.** Nadia runs an induction evening. Twenty people
arrive, most of whom have never worked at the pantry, and each has downloaded the
app, which has no address and no reason to know the pantry exists. Nadia opens a
join ticket and puts one slide on the projector. Twenty people scan it, each
types their own name and address, and each lands on a screen that says where they
are and who they are waiting for. Nadia approves them from her own phone while
the session runs. On the volunteer's next launch the pantry is simply there: no
second code, no second scan, no password invented on the spot.

**The case it must survive.** Someone photographs the slide and sends it to a
friend who was not in the room. The friend registers, names themselves, and
appears on Nadia's roll — a name she does not recognise beside a device label.
Approval is what stops them and the roll is what tells her. That is the whole
security model of an open door, and this decision states it rather than dressing
it in cryptography: **a join ticket proves you were in the room, not who you
are.** Who you are is attested by the administrator who approves you, which is
the attestation the paper sign-in sheet has always used.

**Rules.**

1. **A join ticket is a door, not a credential.** `join_tickets` holds `id`,
   `issued_by_user_id`, `code_hash`, `created_at`, `expires_at`, `max_uses`,
   `used_count` and `revoked_at`. It names no person and mints no session by
   itself: admitting someone is the claim transaction's work (rule 4). A ticket
   that could mint a session alone would be a credential, and would inherit every
   obligation §16.45 piles on one.

2. **One ticket, one room, one hour.** Life is 1 hour by default, deployment
   configuration from 10 minutes to 4 hours, read at open time and stored on the
   row. `max_uses` defaults to 20 — the size of an orientation — and is capped at
   100, because a hundred people in one room is an organisational event and a
   thousand is an open door with nobody watching. A ticket is opened for one
   sitting and never reopened: a second induction gets a second ticket, so a roll
   always belongs to one evening. Its purpose (§16.47, D-080) does not change its
   window or its ceiling: a sign-in door is open for the same hour and admits the
   same number of people. An administrator may revoke it at any
   moment with `DELETE /v1/join-tickets/{id}` — `204 No Content` under D-055, the
   same shape §16.45 rule 7 gives a grant — and revocation stops every further
   registration on the next request.

3. **The QR carries the host and the ticket.**
   `hourly-join:1?host=pantry.example&ticket=K7M2-QX4B-9RTD`. The scheme prefix
   differs from `hourly-enroll:1`, so the app always knows which of the two it is
   holding and never has to ask a server to find out. Twelve Crockford
   characters, HMAC-SHA256 with the same pepper, unique on `code_hash`; the
   alphabet, the normalisation and the validation path are §16.45 rule 2's,
   unchanged, because a second code format would be a second set of mistakes. The
   payload carries no row `id`, so the unauthenticated read is addressed by this
   code — `GET /v1/join-tickets/{code}`, answering the organisation's name, the
   host and the expiry — and the artifact is therefore sufficient on its own: a
   device that has just scanned can say where it is registering before an address
   is typed (§16.23 rule 1, CLIENT_REQS 9.1 and 9.3).

4. **Registration is one transaction, and it writes three rows.** Unauthenticated
   `POST /v1/auth/join` takes `{ticket, displayName, email, deviceLabel}`. It is a
   transaction, not one statement, and the lock is the difference: the ticket row
   is read `FOR UPDATE`, its window and headroom are re-checked under that lock —
   `now() < expires_at`, `revoked_at IS NULL`, `used_count < max_uses` — and
   `used_count` is incremented; the user and the `pending` membership are
   inserted; the session and its refresh-token hash are written; then the commit.
   Twenty simultaneous scans therefore serialize on one row rather than race on
   it, and a dropped connection cannot leave a counted admission with no account,
   because nothing is counted until the commit that writes the account. One
   data-modifying statement would be shorter and worse: it buries the lock and the
   order of the writes inside a `WITH` clause, where the next reader cannot check
   them. The response is D-056's session body, `201` with `Location`, through the
   same token pipeline as any refresh. **Amended 1 December 2026 — the admission
   is replayable for 120 seconds.** The commit above is not an acknowledgement: a
   reply lost after it would leave a counted place, an account, a pending session
   and a phone holding none of it, and every retry refused, because the address
   now has an identity (rule 8) and a full ticket is `403 JOIN_CLOSED`. So a
   repeat of the same request with the same `ticket` and the same `email`,
   arriving within 120 seconds of the commit recorded in `admitted_at`, is not a
   second admission: it consumes no use, writes no second account and no second
   session, and answers `200 OK` with `Idempotency-Replay: true` and **the first
   attempt's session body** — the same session, the same access and refresh
   tokens, the same expiries (§16.45 rule 4's grace, applied to the door as
   §16.23 rule 6 applies it to the refresh). The key is the code and the address,
   and deliberately not the `deviceLabel`: a grant is a personal
   credential, so a second label there is a second device, whereas a door admits
   an identity the person typed, so the same address on a new label is the same
   person recovering a phone that never landed. The body is held on the ticket
   row in `admitted_issued`, with the address that asked for it in
   `admitted_address` and the moment that bounds the window in `admitted_at`, and
   is cleared after those 120 seconds, under the treatment §16.23 already accepts
   for `previous_issued`; the sweep that removes a closed ticket (§16.39 rule 12)
   removes it too.

5. **The session exists before the approval and reaches nothing.** `GET /v1/me`
   and the session routes answer; every other authenticated route answers
   `403 MEMBERSHIP_PENDING` with the organisation's name in `details`. No list, no
   entry, no project, no report and no counter is reachable, because authorisation
   in this record tests an active membership and a pending one is not active.
   Approval changes one column: no new token, no re-login, no second scan. The app
   learns on its next foreground refresh, which is also when §16.23 rule 12
   already refreshes the access token.

6. **`pending` is the fourth membership status.** Set only by a registration,
   left by an approval that makes it `active`, or by a deletion that removes the
   row (rule 12, §16.39). It is deliberately not a flavour of `inactive`:
   `inactive` is a member the organisation knows and has paused, and treating an
   application as one would put people on the roll who were never on it. A
   rejected application is deleted rather than marked `removed`, because `removed`
   means a membership that ended and this one never began. `joined_at` records
   when the row was created and approval does not rewrite it.

7. **Approval is one act per person, and the loop belongs to the client.** It is
   `PATCH /v1/memberships/{id}` with `{ "status": "active" }`, one call per
   person. Its opposite is `DELETE /v1/memberships/{id}` answering `204`, because
   a pending application has no state called rejected: it has a row or it does not
   (rule 6), so a rejection deletes it and releases the address in the same
   transaction. That route is **pending-only**, and any other status answers `409
   INVALID_TRANSITION`: ending an active membership is a departure, which sets
   `removed` and keeps the row under D-052, and deleting it would be the one thing
   the retention model calls the record. **Amended 29 November 2026 (§16.53,
   D-086):** that departure now has its own route, `POST
   /v1/memberships/{id}/removal`; this one stays pending-only. Two refusals are worth naming. `409 INVALID_TRANSITION` when the
   membership is no longer `pending` — someone approved it from another device, or
   the sweep took it — and `404 NOT_FOUND` when the id is unknown or outside the
   caller's scope, which are indistinguishable by design (§15.8.9). There is no
   bulk approval endpoint: a partial failure would need a
   contract of its own — which of twenty succeeded, what the caller retries — and
   twenty sequential calls already have one: a call on a row that is no longer
   `pending` answers `409 INVALID_TRANSITION`, and an application has one state. An administrator's screen may offer "approve all
   shown" and issue twenty requests from it.

8. **The address is a claim, not a proof.** The person types it; the live unique
   index `users_email_live` (§16.37) refuses a second account for the same address
   with `409 EMAIL_IN_USE`, and the message tells them to ask an administrator.
   Nothing is sent to the address: no verification link, no welcome mail, no
   delivery channel of any kind (§16.45 rule 11). A typo therefore creates an
   account nobody can reach, and the recovery is the administrator in the room —
   the same recovery a lost phone has. Someone who types `dee@example.org` before
   Dee does leaves a pending row the administrator sees on the roll and deletes;
   the deletion releases the address and Dee registers with it. **Amended 28
   November 2026 (D-081, §16.48):** an address that already has an identity is
   refused here and belongs at the sign-in door, where a `removed` membership can
   be brought back and a live one can be given a device; neither is a dead end,
   and the message a person sees must say which door is theirs. **Amended
   1 December 2026:** a repeat of the same address on the same ticket inside rule
   4's 120-second window is not this refusal — it is that rule's replay — so the
   person whose reply was lost is never told that their own admission belongs to
   somebody else. Outside the window the refusal stands, and it is a route rather
   than a wall: their application is on the roll, approval makes them a member,
   and the code 7.14 offers then brings the phone in.

9. **A ticket's refusals may say what happened.** A closed, expired, revoked,
   exhausted or unknown ticket answers `403 JOIN_CLOSED` with one message, because
   there is no secret here whose state must be hidden: a door says it is locked.
   This is the opposite of §16.45 rule 5, and the difference is what the artifact
   is — a spent grant's state is the state of a credential, a closed ticket's is
   the state of a room.

10. **Wrong input never closes the door.** The ticket is not voided by mistakes:
    it carries no secret worth guessing, it lives an hour, and a mistyped ticket
    id is refused without consequence. Limits are §16.20's per-address bucket on
    unauthenticated routes, which covers this route by existing; no
    artifact-level strike counter is added, because the only thing one could do is
    let a clumsy room lock itself out.

11. **The ticket admits people, not devices.** **Amended 28 November 2026
    (D-080, §16.47):** a member who is refused here is not out of options — a
    sign-in ticket is the door for them, and §16.47 rule 10 says the app must
    offer it rather than a join ticket. Someone who already holds an
    active membership here is refused with `409 ALREADY_A_MEMBER` and told to ask
    an administrator; their second device is `POST /v1/me/enrollment-grants`
    (§16.45 rule 7), which is single-use and self-serve. One live membership per
    person is unchanged (§16.37 answer 1), and a `pending` row counts as live, so
    a double tap cannot create two applications.

12. **Both acts are audited; neither is notified.** `join_ticket_opened` and
    `join_ticket_revoked` record the door, `self_registered` records the account,
    and the decision records `approved` or `rejected` on the `user` entity, in the
    vocabulary §16.34 rule 8 already has. No notification type is added — D-068's
    thirteen, as amended by D-090 (§16.57), stand — because the person is holding
    the phone when they register, and an approval they did not witness is visible
    on the next launch.

13. **Nothing is emailed, and the instance still has no outbound channel.**
    §16.45 rule 11 survives in the half that mattered: no delivery, no
    verification, no third party, no SMTP configuration. The address is an
    identifier the organisation records — now typed by the person rather than by
    an administrator — and the reason to record it is unchanged: it is how a human
    tells two people called Dee apart.

**The shapes.**

```http
POST /v1/join-tickets HTTP/1.1
Authorization: Bearer <administrator access token>
Content-Type: application/json

{ "maxUses": 20, "expiresIn": "PT1H" }
```

```json
{
  "joinTicket": {
    "id": "...",
    "code": "K7M2-QX4B-9RTD",
    "host": "pantry.example",
    "expiresAt": "2026-11-28T20:30:00Z",
    "maxUses": 20,
    "usedCount": 0
  }
}
```

```http
GET /v1/join-tickets/K7M2-QX4B-9RTD HTTP/1.1

{ "organisation": "Riverside Food Bank", "host": "pantry.example",
  "expiresAt": "2026-11-28T20:30:00Z" }
```

```http
POST /v1/auth/join HTTP/1.1
Content-Type: application/json

{ "ticket": "K7M2QX4B9RTD", "displayName": "Dee Okafor",
  "email": "dee@example.org", "deviceLabel": "Pixel 8 — Dee" }
```

**Accepted costs.**

- **An open door is open for an hour.** A photographed slide admits people the
  organisation did not invite, and the only control is a roll a human reads. An
  organisation that cannot watch its own induction has no business opening a
  ticket for twenty.
- **Twenty approvals are twenty requests.** The loop is real work for the client
  and visible work for the administrator; there is no bulk endpoint to hide it
  behind.
- **A pending session is a session.** It occupies a row in the device list and can
  be revoked like any other — which is the point, but it means the device list
  shows people who are not yet members.
- **An abandoned registration holds an address for a month.** Until §16.39 rule
  12's thirty days elapse the address cannot be used by anyone else, and the
  person who mistyped it cannot correct it without an administrator.
- **Two more unauthenticated routes exist.** They are the price of admitting
  people who cannot yet authenticate; with §16.47's pair and §16.49's three,
  §16.23 rule 1 now counts nine, and each sits behind the per-address bucket.
- **Revocation does not reach a photograph.** Revocation stops the server, and a
  screenshot taken while the door was open still shows a QR that fails, because
  the row is closed. That is the one thing the model gets for free.

**Left open.** Whether an organisation should be able to open a ticket with no
expiry for a walk-in volunteer who arrives on a Tuesday, which the MVP refuses;
whether the roll should be shown to the volunteers themselves, which would let the
room police itself but publishes who is joining; whether a spoken PIN should sit
beside the slide for a room an organisation does not trust, which the design does
not need and does not forbid; whether approval may assign a role other than
`volunteer` in the same act; and the exact waiting-screen wording, which is the
client's (§16.46 is contract, CLIENT_REQS.md is its checklist).

**Resolves and amends.** It supersedes §3.2's "no self-registration" a second
time, restoring the flow's steps 1, 3 and 4 with step 2's verification deleted for
good. It amends §16.23 rule 1's unauthenticated route count from two to four, and
§16.47 takes it to six,
§16.34 rule 8's vocabulary from fifteen to eighteen, §16.36 rule 10's uniqueness
rules from five to six, §16.37's status set and table inventory, §16.39 with a
twelfth rule and its "left open" item about a dormant application, §16.40 rule
4's predicate count from three to five, §16.45 rules 7 and 11 and its "left open"
note about a batch for an intake, and §17's B14 and B15. It registers the four refusal codes it introduces —
`403 JOIN_CLOSED`, `403 MEMBERSHIP_PENDING`, `409 EMAIL_IN_USE` and
`409 ALREADY_A_MEMBER` — in the status and code mapping, and gives revocation a
route of its own. It answers the question
no earlier section could — a person with no identity anywhere — and leaves
§16.45's grant doing what it was designed for: a known person, one device, one
use.

------------------------------------------------------------------------
## 16.47 Two doors: joining, and coming back

**Confirmed decision (D-080) — 28 November 2026.**

§16.46 gave a room one door, and it answers one question: who is new. A volunteer
at day 401 of a session, or one whose phone was replaced last week, is refused at
that door with `409 ALREADY_A_MEMBER` — correct for a registration route, and
useless to the person standing in front of the projector. Nothing about
persistence was lost along the way: the session still runs 180 idle days and 400
absolute, and a device change is still the only thing that brings anyone back
(§16.45 rule 12). What the room lost is the way in.

**The case this protects.** Dee has volunteered since March and is on her second
phone. Nadia runs an orientation in November; Dee comes along to help and wants
the app on the new handset. The join ticket refuses her, correctly, and before
this decision that was the end of the road until Nadia found the time to search
for her and read out twelve characters.

**Rules.**

1. **A ticket has a purpose, and the purpose is a column.** `join_tickets` gains
   `purpose`, one of `join` or `sign_in`. Nothing else about a ticket changes: the
   same twelve Crockford characters, the same HMAC at rest, the same window (1
   hour, 10 minutes to 4 hours), the same headcount (20, ceiling 100), the same
   `DELETE /v1/join-tickets/{id}`. An evening may need one purpose or both, and
   the administrator opens what the room needs. A second table was rejected for
   the reason second tables always are: every property but one is shared, and the
   first column added to one of them drifts.

2. **The payload names the door, so a wrong scan is a client state.** `hourly-join:1`
   and `hourly-signin:1` keep the host-and-code shape and differ in prefix. The app
   routes on the prefix before any request exists; a `sign_in` payload sent to
   `POST /v1/auth/join` — or a join payload to the sign-in route — is answered as
   that route answers any code it cannot honour, because a refusal that named the
   purpose would tell a stranger which kind of slide they photographed.

3. **A sign-in ticket authorises a request, never a session.**
   `POST /v1/auth/sign-in` takes `{ticket, email, deviceLabel}` and answers `201`
   with `Location: /v1/auth/access-requests/{id}` and
   `{requestToken, matchCode, expiresAt}`. No token pair is minted here. The route
   is unauthenticated because the person has no session — that is the problem it
   exists to solve — and it is the second route in the API that returns a body
   which is neither a token nor an error. **Amended 2 December 2026 — `expiresAt`
   is the ticket's, copied at creation.** The row's `expires_at` is the
   `expires_at` of the ticket that was scanned, read in the transaction that
   writes the request, so the request cannot outlive the door it came through and
   the sweep can delete it on that column (§16.40 rule 4). A ticket revoked early
   closes its requests under rule 7 rather than by moving this column, and no
   ticket's window is ever extended (rule 1), so the copy cannot go stale. The
   response's `expiresAt` is that same instant, which is why the screen can show a
   countdown without guessing.

4. **Every address that cannot sign in gets one answer.** Unknown to the instance,
   never a member here, or already `pending` all answer `409 SIGN_IN_UNAVAILABLE`
   with one body, under §16.23 rule 8. **Amended 28 November 2026 (D-081, §16.48):**
   a `removed` membership is no longer one of them. A person who was removed may
   ask to come back at this door, and the roll decides — rule 4 of §16.48 says
   what approving such a request does, and why the address leak it costs is worth
   paying. An address that
   does not exist must be indistinguishable from one that does, or the route
   becomes a membership directory that any photographed slide unlocks. This does
   not widen what the registration route reveals: `409 EMAIL_IN_USE` and
   `409 ALREADY_A_MEMBER` remain answers to a *registration*, where the person has
   already told the server they are new.

5. **The match code names the row; it authorises nothing.** Four digits, minted
   with the request, shown on the volunteer's screen and in the administrator's
   roll, expiring with the ticket. The roll identifies people by a name and an
   address that whoever holds the phone typed; a number read from the phone in
   front of the administrator is a link between a row and a face that a name claim
   is not. It is compared, never entered, so its only job is to stop an
   administrator approving the wrong row in a queue of twenty.

6. **Approval is the administrator's act; the session arrives at the phone that
   asked.** `PATCH /v1/access-requests/{id}` takes `{ "decision": "approve" }` or
   `{ "decision": "deny" }`, one call per request, on the same roll as §16.46's
   applications. On a `rejoin` request it creates the membership as well (§16.48
   rule 4), because the administrator's tap is the approval in both cases. The volunteer's app collects with
   `POST /v1/auth/access-requests/{id}/session` and `{requestToken}`: `202` while
   pending, `201` with D-056's session body once approved, `403 SIGN_IN_CLOSED`
   once denied, expired or swept. The token is spent by the successful answer — a
   state recorded in `completed_at`, not a deletion of the row or of its hash —
   so a collector may be retried and still produce exactly one session: inside
   120 seconds of the commit the retry answers `200 OK` with
   `Idempotency-Replay: true` and the body held in `completed_issued`, which is
   §16.45 rule 4's grace on this door as §16.49 rule 6 applies it to the
   register, and past that window the answer is `403 SIGN_IN_CLOSED`, the closed
   door a denial, an expiry and a sweep already share, because the request's
   answer is over even though its row is not yet gone.

7. **A request lives no longer than its ticket, and its decided row a day past
   the decision.** While it is undecided it is deleted when its ticket closes or
   when the `expires_at` that rule 3 copied has passed — one instant, since the
   copy is the ticket's own — so a request can never outlive the door it came
   through. Once it is decided it is deleted a day after the decision (§16.39
   rule 13, §16.40 rule 4), which is longer than its ticket on purpose: the row is
   what the collector replays for two minutes and what an administrator's decision
   is read against until the sweep, and what should outlive both is the audit
   trail, which already holds the decision. "Denied, expired, or swept with the
   ticket" is therefore the undecided half of this rule, not the row's whole life
   (§16.39 rule 13). The request token is stored only as a hash and deleted with
   the row. Two audit actions record the whole thing —
   `sign_in_requested` and `signed_in` — and no notification type is added, for
   the reason §16.46 rule 12 gives: the person is holding the phone.

8. **A member with a working phone adds a device without a room and without an
   administrator.** The old device calls `POST /v1/me/enrollment-grants`, shows the
   QR or the twelve characters, and the new device redeems it at
   `POST /v1/auth/enroll`. It is an addition, not a move: the design cannot know
   which phone is being replaced, so the old session stays until its owner ends it
   in the device list. This is the first path the app offers, because it is the
   only one that costs nobody anything.

9. **The personal grant is the administrator's fallback, and it needs a person
   who already exists here.** Where a member has no working device and no time to
   wait for an approval, an administrator mints a single-use grant for them and
   reads it aloud (§16.45 rules 7 and 8). The roll offers it on every row whose
   person holds an **active** membership — the member on a new phone, and the
   member who is not in the room at all — and on a **removed** one, where it is the
   rejoin grant §16.49 rule 4 issues. Two rows carry no code, and the difference is
   the identity behind them. A **pending application** already holds a pending
   session (§16.46 rule 5) and approval is the unlock, so its typed path is the join
   ticket's own twelve characters (§16.46 rule 3, CLIENT_REQS 7.6) and the room
   path issues no grant at all. A **new volunteer** at the sign-in door has no
   account for a grant to be bound to — rule 1 binds one to `user_id` — and
   approval authorises the registration instead (§16.49 rule 4). That is the one
   place the two models meet cleanly: the room code finds the person, the grant
   admits the device.

10. **What the app offers depends on what it holds.** A live session offers
    transfer (rule 8); no session but a known identity offers a sign-in ticket
    (rule 6), including an identity whose membership was removed (§16.48); no
    identity at all offers a join ticket (§16.46). **Amended 28 November 2026
    (D-082, §16.49):** the same screen also offers an address, which is the one
    input that needs no credential and no room, and it is offered last because it
    is the slowest — an administrator must look at it (§16.49 rule 3). The order
    is not a preference. Offering a join ticket to a member produces the duplicate
    application rule 11 of §16.46 exists to refuse, and offering a grant to a
    newcomer mints a credential for an account that does not exist.

11. **Nothing here changes a session.** Lifetimes, rotation, the 120-second replay
    window, the `sid` check and the storage obligations are D-056 and §16.45 rule
    12, untouched. A sign-in produces exactly what an enrollment produces, because
    it is the same row minted by the same pipeline — which is the point of
    writing it down: persistence was never the thing that changed.

**The shapes.**

```http
POST /v1/join-tickets HTTP/1.1
Authorization: Bearer <administrator access token>
Content-Type: application/json

{ "purpose": "sign_in", "maxUses": 20, "expiresIn": "PT1H" }
```

```http
POST /v1/auth/sign-in HTTP/1.1
Content-Type: application/json

{ "ticket": "K7M2QX4B9RTD", "email": "dee@example.org",
  "deviceLabel": "iPhone 15 — Dee" }
```

```json
{
  "signInRequest": {
    "id": "...",
    "matchCode": "4172",
    "requestToken": "...",
    "expiresAt": "2026-11-28T20:30:00Z"
  }
}
```

```http
POST /v1/auth/access-requests/{id}/session HTTP/1.1
Content-Type: application/json

{ "requestToken": "..." }
```

**Accepted costs.**

- **The room now needs two slides, and the administrator must know which one is
  up.** A wrong-purpose scan is a client state rather than a helpful server error,
  and an administrator who puts the join slide up for returning volunteers will
  watch twenty people create duplicate applications before noticing.
- **`409 SIGN_IN_UNAVAILABLE` is uniform**, so a volunteer who mistyped her
  address learns no more than one who was never a member. The administrator
  resolves both, which is slower than a helpful message and safer than a
  directory.
- **A match code is only as good as the comparison.** It lowers the chance of
  approving the wrong row under time pressure; it does not remove it, and nothing
  here pretends the approval is a cryptographic check.
- **Four-digit collisions across a room are expected and harmless**, because the
  code names a row the administrator has already chosen, not a row the server
  looks up by number.
- **The poll is many `202`s over an hour.** It is bounded by the ticket's life and
  cheaper than the push channel the design does not have.
- **Device transfer needs the old phone**, which is exactly what a lost phone is
  not. That case is rule 9's, and it needs a person.

**Left open.** Whether an organisation may run a sign-in ticket that admits
without approval, which this decision refuses because an approval is the only
identity check the flow has; whether the match code should be six digits in a hall
of a hundred, which the 100 ceiling would justify; whether approving a sign-in
should end the member's other sessions, which rule 8 deliberately does not and
which a lost phone makes tempting; and whether the roll should show a member's
last device label beside a sign-in request, which would help an administrator
recognise one and leaks a little.

**Resolves and amends.** It answers the question §16.46 left at its own door —
what a member does when the room's only code is a join ticket — and amends
§16.23 rule 1's unauthenticated route count from four to six, §16.34 rule 8's
vocabulary from eighteen to twenty, §16.36 rule 10's uniqueness rules from six to
seven, §16.37's `join_tickets` row and its inventory, §16.39 with a thirteenth
rule, §16.45 rule 7 with the fallback it now names, §16.46 rules 2 and 11 and its
accepted costs, and §17's B14 and B15. It leaves persistence exactly as D-056 and
D-078 left it: 180 idle days, 400 absolute, and a device event as the only reason
to come back.

------------------------------------------------------------------------
## 16.48 Coming back after removal

**Confirmed decision (D-081) — 28 November 2026.**

A membership's status set has `removed` as its terminal value, and D-052 keeps the
row because the work behind it is the record. That combination leaves a person in
a state no door recognises: their `users` row is still live, so
`users (lower(email)) WHERE anonymised_at IS NULL` refuses a second account; their
only membership is `removed`, so the join ticket's `409 ALREADY_A_MEMBER` does not
apply and the sign-in ticket answers `409 SIGN_IN_UNAVAILABLE` like a stranger's
address. They cannot register, cannot rejoin, and cannot be told apart from
somebody who was never here. Every door answers as if they did not exist, while
the database remembers everything about them.

**The case this protects.** Marcus left the pantry in March when his shifts moved
to a weekday. In November he is back on Saturdays and stands in front of the slide.
Everything about him is already in the instance — his entries, his approvals, his
audit trail — and nothing in the design can give him a session.

**Rules.**

1. **Removal ends a membership, not an identity.** The `users` row survives with
   its address (`anonymised_at` null), the membership row survives as `removed`
   under D-052, and the history stays attributable. Anything else — anonymising a
   departed volunteer to free an address, or deleting the identity — trades the
   record for a convenience, which is the trade this design refuses everywhere
   else.

2. **The sign-in ticket gains a second intent.** A ticket whose purpose is
   `sign_in` accepts an address whose only membership here is `removed`. The
   request it creates carries `intent = 'rejoin'` instead of `'sign_in'`, and is
   otherwise the same row: the same four digits, the same single-use request
   token, the same expiry as the ticket. The response is the same `201` with the
   same shape plus `intent`, so the phone can say "we found your old membership"
   instead of "waiting to be let in". **Amended 28 November 2026 (D-082,
   §16.49):** a rejoin asked for by an address rather than at the door is answered
   the same way and changes nothing here until approval, which issues a rejoin
   grant instead of creating the membership itself, because there is no room in
   which to compare digits (§16.49 rule 4).

3. **The roll says which is which, because the acts differ.** A `sign_in` row
   gives an existing member a new device. A `rejoin` row gives a removed person a
   membership *and* a device, and the screen must show the date of the removal
   beside the name. An administrator approving twenty rows in a queue is the only
   check either one has; the difference between "her new phone" and "let her back
   in after we removed her" has to be visible without a tap.

4. **Approving a rejoin does two things in one transaction.** It creates a **new**
   `memberships` row with `status = 'active'`, and it mints the session for the
   device that asked. There is no second pending state and no second approval: the
   administrator's tap is the approval, exactly as it is for a device. The new row
   is what D-052 already requires of a rejoin, and it is why the partial unique
   index — `memberships (user_id) WHERE status <> 'removed'` — permits it: the old
   row is outside the predicate and stays as history.

5. **Denial leaves the person removed, and nothing is created.** The request is
   deleted under §16.39 rule 13, the identity is untouched, and the phone's next
   poll gets `403 SIGN_IN_CLOSED`. A denial on a rejoin is not a rejection of a
   registration — there is nothing to reject — and the audit records the decision
   against the person, not against an application.

6. **No room, no phone: an administrator rejoins from the member record.**
   `POST /v1/memberships` with `{userId, role?}` creates an active membership for
   an identity that has none here: `404 NOT_FOUND` for an identity the caller
   cannot see, `409 ALREADY_A_MEMBER` when one is already live, and `409
   INVALID_TRANSITION` for an anonymised user, whose identity the organisation has
   erased and cannot resurrect. The device's way in after that is the personal
   grant of §16.45 rule 7, unchanged.

7. **A rejoin restores nothing else.** The role is `volunteer` unless the
   administrator names another in the same act. Coordinator grants ended when the
   membership was removed and are not revived (D-051: a grant ends with
   departure); assignments ended then too; notifications were addressed to a
   membership that no longer existed and are not re-sent. The person comes back as
   a member of the organisation, not as a restored copy of their old account.

8. **The history is not reattributed.** Old entries keep the author they had, old
   approvals keep their reviewer, and the audit trail keeps both memberships as
   separate rows with their own dates. A rejoin is a new membership for the same
   person — which is only meaningful if the two rows are distinguishable, so
   nothing merges them.

9. **No notification, no email, and no new code.** The person is holding the phone
   when the session lands (D-068's thirteen stand); the approval writes `created` for
   the membership and `signed_in` for the session, both already in §16.34 rule 8's
   vocabulary, so the list of twenty stays twenty. The refusals are codes the
   table already carries.

**The shapes.**

```http
POST /v1/auth/sign-in HTTP/1.1
Content-Type: application/json

{ "ticket": "K7M2QX4B9RTD", "email": "marcus@example.org",
  "deviceLabel": "iPhone 13 — Marcus" }
```

```json
{
  "signInRequest": {
    "id": "...",
    "intent": "rejoin",
    "matchCode": "4172",
    "requestToken": "...",
    "expiresAt": "2026-11-28T20:30:00Z",
    "previousMembership": { "role": "volunteer", "removedAt": "2026-03-14T17:00:00Z" }
  }
}
```

```http
POST /v1/memberships HTTP/1.1
Authorization: Bearer <administrator access token>
Content-Type: application/json

{ "userId": "...", "role": "volunteer" }
```

**Accepted costs.**

- **An address with a history answers differently from a stranger's.** A `removed`
  membership produces a `201` where an unknown address produces
  `409 SIGN_IN_UNAVAILABLE`, so anyone with a photographed slide can learn that a
  given address once belonged to a member here. That is a real leak and it is the
  price of ever telling a returning volunteer that they may come back; the
  alternative — a uniform refusal — is what produced this dead end. It is bounded
  by the per-address bucket, by the ticket's life, and by the fact that it
  reveals only the past, never the present.
- **The roll gains a row an administrator can misread.** "Removed in March" and
  "new phone" sit in the same list, and approving the wrong one lets a person back
  into an organisation that removed them. The date is shown for that reason and it
  cannot think for the reader.
- **An administrator can rejoin someone a colleague removed for cause.** There is
  no second signature and no cooling-off period; the record's answer to a bad
  approval is the audit trail and a later removal, not a slower flow.
- **A rejoin is not a repair.** Nothing that ended is restored, so a returning
  coordinator finds their projects unstaffed and their grants gone, which is
  correct and will still be a support conversation.

**Left open.** Whether a rejoin should require a reason recorded on the audit row,
which this decision does not; whether an organisation should be able to mark a
removal as "not eligible to return", which would need a column and a policy this
record has no basis for; whether a rejoin through a room should restore the old
role automatically, which rule 7 refuses; and how long an identity with no live
membership is kept at all, which D-052 answers as indefinitely and this decision
does not revisit.

**Resolves and amends.** It closes the dead end §16.47 rule 4 created when it
grouped `removed` with `unknown`, and amends §16.47 rules 4, 6 and 10, §16.46 rule
8 with the door a known address belongs at, and §16.37's `sign_in_requests` row
with `intent`. It adds one authenticated route and no unauthenticated one, no
code, no audit action and no notification type, so every count in §16.36 rule 10
and §16.34 rule 8 stays where D-080 left it.

------------------------------------------------------------------------
## 16.49 One screen, three inputs, one answer

**Confirmed decision (D-082) — 28 November 2026.**

Three doors, two credentials and a member record are not a screen. A person
standing in front of the app knows one thing — they want in — and everything the
record built to admit them is currently something they have to know before they
can say it: which slide is theirs, whether they hold a code, whether they were ever
here. §16.47 rule 10 answered that with an order of offers, which is honest and
still assumes the person can classify themselves. This decision assumes they
cannot, and puts the scan, the code and the address on one screen.

The second half is the harder one. An address typed into a public screen either
tells the truth about the person — this one is a member, that one was removed, that
one is new — or it tells nothing, and the route answers the same way whichever is
true. Only the second is acceptable on an unauthenticated screen in a room whose
roster is its members' privacy, and it means the person is told nothing until an
administrator has looked.

**Rules.**

1. **The entry screen has three inputs and no fourth.** A scan, a twelve-character
   code, and an address with a device label. A device that already holds a session
   skips the screen entirely. There is no "log in" and no password field, because
   there is no password (§16.45, D-078): a scan and a code are credentials, an
   address is a request, and the screen's copy must not pretend the third is one of
   the first two.

2. **An address is a request, and the answer has the same type of response in every case.**
   `POST /v1/auth/access-requests` takes `{email, deviceLabel}` and answers `202
   Accepted` with `{requestId, requestToken, expiresAt}` whether the address is
   unknown, held by an active member, or held by a removed one. Same status, same
   body, same timing class. The route is unauthenticated, which is the whole
   reason: an answer that differed would be a roster of who volunteered here and
   who was removed, enumerable by anyone with a text field and a loop. §16.47 rule
   4 narrowed that leak; this makes it total.

3. **The kind is decided on the roll, and nowhere else.** The administrator's queue
   shows three sorts of row — *new volunteer*, *member needing a device*,
   *returning member* — each with the address, the device label its owner typed,
   and how long it has waited. There are no four digits on these rows, and that is
   deliberate: a match code exists to tie one row to one face at the door (§16.47
   rule 5), and a request that arrived by address has no door.

4. **Approval hands over a credential; it never mints a session.** This is the rule
   that makes the screen safe, and a correction to the shape first sketched for
   this decision. Nothing binds an address-born request to the person in front of
   the administrator; if approval minted a session collectable with the request
   token, then anyone who knew a member's address could request it and take the
   session the moment it was approved. So the three kinds approve differently, and
   none of them hands a session to whoever holds the token:

   - **New volunteer** — approval authorises the registration. The phone's poll
     turns to `204`, the form opens, and submitting it creates the person, the
     membership and the session (rule 6).
   - **Member needing a device** — approval issues an ordinary enrollment grant for
     that person (§16.45 rule 7), shown on the roll as a QR code and as twelve
     characters. The person redeems it in the code field they are already looking
     at. The session travels on the credential an administrator handed over, never
     on the request token.
   - **Returning member** — approval issues a **rejoin grant**: a single-use grant
     bound to the removed identity, and redeeming it creates the active membership
     in the same transaction that mints the session (§16.45 rule 1 as amended,
     §16.48 rule 4).

5. **Denial and expiry are one answer, and it is not the request's.** While the row
   is undecided the poll is `202`. A denial, an expiry and a swept row all answer
   `403 SIGN_IN_CLOSED` — the code the ticket path already uses for the same three
   facts — and the screen says the organiser could not let them in this time.
   Approval answers `204 No Content`: the request is finished, and what follows is
   either "enter the code you were given" or the form. Nothing at creation time
   differs, which is what rule 2 bought.

6. **A new volunteer registers after approval, not before.** The form asks for a
   name and nothing the request already holds; `POST
   /v1/auth/access-requests/{id}/register` with the request token creates the
   `users` row, an **active** `memberships` row and the session in one transaction,
   and spends the token. The administrator's approval *is* the membership approval,
   so there is no second pending state and no second tap. This inverts D-079's
   order for this door and leaves the ticket door exactly as it was, because there
   the administrator has not seen the person at all before the form exists, and
   here they have seen the address and said yes. **Amended 2 December 2026 — the
   register answer is replayed for 120 seconds.** The commit above is not an
   acknowledgement: a reply lost after it leaves an active member with a session
   nobody holds, the token spent, and the poll still answering `204`, so the phone
   is shown a form it can no longer submit and the one door that ends in a session
   ends in nothing. The failure is §16.45 rule 4's and §16.46 rule 4's, and it
   takes the same grace: a second `POST
   /v1/auth/access-requests/{id}/register` carrying **the same request token**,
   arriving within 120 seconds of the commit recorded in `completed_at`, is not a
   second registration. It writes no second person, no second membership and no
   second session, and answers `200 OK` with `Idempotency-Replay: true` and **the
   first attempt's session body** — the same session, the same access and refresh
   tokens, the same expiries — through the token path §16.23 rule 6 already
   defines. The key is the token alone, because it is the artifact this door
   already binds to one phone for one request (the unique `request_token_hash`),
   and `name` is a field a person may legitimately retype, so no second field can
   make the request a different identity. **Spending the token is a state, not a
   deletion.** `request_token_hash` stays on the row for as long as the row lives —
   rule 7's day after the decision — because it is the lookup that both the replay
   and the poll use, and §16.47 rule 6 already spends a sign-in token this way, so
   that a poll may be retried without producing a second session. What the commit
   spends is the right to register, and `completed_at` is where that is recorded;
   the column is not cleared, and a request whose hash had been would have nothing
   to replay against. Past the 120 seconds the same token still polls and still
   reads `204`, and its register call is answered `409 EMAIL_IN_USE` rather than
   being unrecognised. The body it returns is held on the row in
   `completed_issued`, bounded by `completed_at` — the commit's own
   moment, which is not `decided_at`, the approval's — for those 120 seconds,
   treated as a secret under the treatment §16.23 accepts for `previous_issued`,
   and it dies with the row under rule 7's one-day sweep.
   Outside the window the answer is `409 EMAIL_IN_USE`, which is §16.46 rule 8's
   refusal and now true — the address has an identity, because this door created
   it — and the way in is rule 4's grant for a member needing a device, issued by
   the administrator who approved them. No code, action, notification type or
   index is added, so the counts stay where they were.

7. **The request lives as long as the grant it will become.** 48 hours, the
   enrollment grant's window (§16.45 rule 1), because the wait is the same wait: an
   administrator looks when they look. An undecided request is deleted at 48 hours,
   a decided one a day after the decision, and the token is stored only as a hash
   (§16.39 rule 13). An approval that arrives after the window finds no row and
   answers `404`, which is the honest end of a request nobody answered.

8. **A repeat tap is not a second request.** While a request for that address is
   open, the route answers the same `202` and replaces the request token, so the
   phone that tapped last is the phone that can complete, and the roll does not
   grow a row per impatient tap. That is a service rule, not an index: the
   uniqueness inventory has no business holding it, and D-053's per-address bucket
   runs before the lookup, so a scripted enumeration meets `429` long before it
   reaches the queue.

9. **The scan and the code are unchanged by any of this.** `hourly-join:1` and
   `hourly-signin:1` still route by payload prefix (§16.47 rule 2), and the twelve
   characters still redeem at `POST /v1/auth/enroll` (§16.45). The screen holds all
   three inputs and offers the two credentials first because they cost nobody a
   wait; nothing about either credential is re-decided here.

10. **One table, generalised, not a second one.** `sign_in_requests` becomes
    `access_requests`: `intent` gains `sign_up`, `email` and `device_label` join
    it, and `ticket_id` and `match_code` become nullable and go null together,
    because a request born from an address has no ticket and no face. One queue,
    one approval route (`PATCH /v1/access-requests/{id}`), one deletion rule. A
    second table was rejected for the reason §16.47 rule 1 gives: every property
    but two is shared, and the first column added to one of them drifts.

11. **What a ticket-born request does is untouched.** A `sign_in` request collected
    by the phone still mints the session there (§16.47 rule 6), a `rejoin` from a
    ticket still creates the membership and the session in one transaction (§16.48
    rule 4), and the digits still tie the row to the person standing there. The
    email path is the slower, safer sibling of the same row, not a replacement.

12. **No new code, no new action, no notification, nothing emailed.** The decision
    writes `approved` or `rejected`, a grant writes `enrollment_issued`, a
    registration writes `created` and `signed_in`, and the ticket path keeps
    `sign_in_requested` and `signed_in` — every one already in §16.34 rule 8's
    vocabulary of twenty. The person is holding the phone (§16.46 rule 12), and the
    instance still has no outbound channel (§15).

**The shapes.**

```http
POST /v1/auth/access-requests HTTP/1.1
Content-Type: application/json

{ "email": "marcus@example.org", "deviceLabel": "iPhone 13 — Marcus" }
```

```json
{
  "requestId": "...",
  "requestToken": "...",
  "expiresAt": "2026-11-30T20:30:00Z"
}
```

The same `202` and the same body for an address nobody has used, an address whose
membership is live, and an address whose membership was removed.

```http
GET /v1/auth/access-requests/{id} HTTP/1.1

202 Accepted          undecided
204 No Content        decided in the person's favour
403 SIGN_IN_CLOSED    denied, expired or swept
```

```http
POST /v1/auth/access-requests/{id}/register HTTP/1.1
Content-Type: application/json

{ "name": "Marcus Oyelaran", "requestToken": "..." }
```

**Accepted costs.**

- **A member's address tap ends in a code, not a session.** The screen promises
  nothing, but the person hopes for what the person at the door gets, and what they
  receive is "your organiser will send you a code". If nobody is awake, that is
  tomorrow. The ticket stays the fast path precisely because it is the one that
  costs a human nothing.
- **Anyone can put a row on the roll for someone else's address.** They learn
  nothing (rule 2) and gain nothing (rule 4), but they can waste an administrator's
  attention and make a member's name appear in a queue they never joined. The
  bucket and rule 8 bound the volume; they do not make it impossible, and the record
  should not pretend otherwise.
- **A new volunteer's account is created by whoever holds the token after
  approval.** Someone who requested with a victim's address could complete a
  registration in that name first. Nothing is stolen — a new identity holds no
  history — but the address is then taken, and the answer is an administrator
  deleting the row (§16.46 rule 3), not a defence here.
- **The roll grows a decision it cannot verify.** Reading a device label somebody
  typed and concluding that `marcus@example.org` is Marcus is a social act with no
  evidence behind it, and the queue will sometimes be wrong.
- **Two orders now lead to a membership.** Ticket → form → pending → approved, and
  address → approved → form → active. Each is right for its door, and the difference
  is a paragraph every future reader of §16.46 and this section has to get through.

**Left open.** Whether an approval should keep the request open so a second device
can redeem the same grant, which rule 7 refuses by ending the row; whether a new
volunteer's form should leave the membership `pending` so the administrator sees the
name before the membership exists, restoring one order at the cost of two looks;
whether the request should carry the role the organiser intends; whether an
administrator should retype the address to confirm it, the only second check this
path could have; and how the roll should present an address that matches neither a
member nor a removal — today it is a *new volunteer*, and a typo is
indistinguishable from a newcomer.

**Resolves and amends.** It takes the third input §16.47 rule 10 left out, adds
three unauthenticated routes and renames the fourth (§16.23 rule 1: six to nine),
renames and generalises `sign_in_requests` (§16.37; §16.36 rule 10's inventory
unchanged), lets a grant be issued for a removed identity with redemption creating
the membership (§16.45 rule 1), extends an address-born request's life, while it
is undecided, to the grant's window (§16.39 rule 13, §16.40 rule 4), lets the
registration's answer be replayed for 120 seconds when its reply is lost (rule 6),
and notes the email form of a rejoin in §16.48 rule 2. No code, action,
notification type or index is added, so the counts in
§16.34 rule 8, §16.36 rule 10 and §16.35 stay where they were.

------------------------------------------------------------------------
## 16.50 Two promises: what a version keeps, and when it may be withdrawn

**Confirmed decision (D-083) — 29 November 2026.**

Item 31 left one question under its Contract flag: what an old client does against a
`/v2` instance, and for how long `/v1` is served. URL versioning was already settled —
every route is prefixed — and deployment is per instance (§16.17, D-050), which turns
version skew from a hypothetical into the normal state: the operator upgrades the server
on their own schedule, the app updates through a store on another, and a volunteer's
phone can sit in a drawer through both. §16.24's 147-day-old shift is the record's own
evidence that this happens. The question is therefore not whether to version, but what a
version promises while it is served and what happens when it is not.

**Rules.**

1. **Inside a major path, the contract only grows.** Allowed without a new version: a new
   route, an optional request member, a response member, a value in a field the contract
   declares open, a new code for a new condition, and a wider accepted range where the
   old range stays accepted. Breaking, and therefore a new major path: removing or
   renaming a member, changing a type or a format, tightening the validation of a value
   already accepted, removing an enum value, changing the meaning of an existing code or
   status, changing an ordering or a default a client can observe, and removing a route.
   `items`, `nextCursor`, `pageSize` and `error.code` are frozen by it (D-040).

2. **A value may be added to an open enum, never to a closed one.** §16.4's
   `details.errors[].code` is open by declaration, and so is any field whose definition
   says clients must tolerate a value they do not know. A set the client is expected to
   switch on — `approval_status`, a membership's `status` — grows only in a new major
   path, because an old client meeting an unknown value either fails or guesses, and a
   guess about whether hours were approved is the wrong kind of guess.

3. **Tolerance is asymmetric.** A client ignores response members it does not know; a
   server refuses request members it does not know, as `400 VALIDATION_FAILED` carrying
   the field code `UNKNOWN_FIELD`. Tolerance outwards is what lets an old app read a new
   response; refusal inwards is what stops a misspelled `startedAt` from writing an entry
   with no start and leaving a coordinator to notice. The price is in the costs below: a
   feature that sends a new member needs an instance that knows it, and the app hides that
   feature when the instance's version says it is older.

4. **A breaking change is a new major path on the same instance.** `/v2` sits beside
   `/v1` at the same origin, over the same database, served by the same process; `/v1`
   becomes an adapter over the newer schema. It need not reproduce every `/v1` concept —
   that is what makes it breaking. It may share sessions, because a session is a row and
   nothing in it names a version, unless authentication itself is what changes, in which
   case the session model is part of the change. No second deployment, no second address
   for the app to learn.

5. **Retirement is a project release, not an operator's timer.** `/v1` may be retired no
   earlier than 12 months after the app release that speaks its successor. The floor is
   the app's adoption lag, not the operator's upgrade schedule: an operator may keep an
   older release and serve `/v1` for as long as they choose, but nobody who upgrades is
   forced out sooner than a year after the app can speak the new path. Twelve is a
   judgement and is stated as one.

6. **The signal arrives before the retirement does.** From the first release that serves
   `/v2`, every `/v1` response carries `Deprecation` and, once a date is fixed, `Sunset`;
   every response of every version carries `Hourly-API-Version`; and the instance exposes
   its API version before a credential is spent, which obliges §16.17's still-open
   handshake without deciding its route or its body. A phone that has been off for five
   months must learn where it stands before it spends a grant or a photograph of a slide.

7. **After retirement, every `/v1` path answers `410 API_VERSION_RETIRED`.** Before
   authentication, with `details.supportedVersions`, so no credential is spent and the
   failure is not mistaken for a wrong address. Not `404`: that is what a mistyped address
   returns, and it sends a volunteer to retype an address that was correct. Not `426`:
   the client cannot upgrade the request; it has to upgrade the app.

8. **The client keeps the queue.** A version refusal never discards a queued submission,
   and the app must carry the queue across its own update. This is the one rule here the
   server cannot enforce and the one whose absence would lose real work — a volunteer's
   fortnight of shifts is not a cache to clear because the instance moved on.

9. **A newer app against an older instance is the same failure, gentler.** The app serves
   the oldest instance version it claims to support; where it cannot, it says so before a
   credential is spent and leaves the queue intact. Within one major path an old instance
   needs nothing from the app: rule 1 makes new members invisible to an old client, and
   rule 3 makes an unsupported new member an error the app can catch and retry without.

10. **One code keeps one meaning across versions.** A code may be absent from a
    successor; it is never reused with another meaning (D-039). The inventory is per major
    path, and `API_VERSION_RETIRED` belongs to every version, because it is what a retired
    path says.

**The shapes.**

```http
GET /v1/time-entries?pageSize=50 HTTP/1.1
Host: pantry.example.org
Authorization: Bearer <token>
```

```http
HTTP/1.1 410 Gone
Content-Type: application/json

{
  "error": {
    "code": "API_VERSION_RETIRED",
    "message": "This version of the API is no longer served. Update Hourly and try again.",
    "requestId": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a62",
    "details": { "supportedVersions": ["v2"] }
  }
}
```

**Considered and rejected.**

- **Per-request negotiation** — `Accept: application/vnd.hourly.v1+json`, or a version
  header on every call. One path forever, and a compatibility branch on every route for
  one client, with a matrix that is thorough on the day it is written and untested six
  months later.
- **A calendar date in the path** (`/2026-11/`). It reads as a version without being one,
  and it implies periodic churn the project does not have.
- **Serving `/v1` indefinitely with no successor mechanism.** It answers "for how long"
  with "forever", which is not an answer, and the schema accumulates the ghosts of shapes
  nobody will retire.
- **A hard cutover, app and server updated together.** The drawer phone, which §16.24 and
  §16.17 exist to protect, loses its queue in the one upgrade it did not see.
- **Ignoring unknown request members.** The tolerant variant, rejected because it makes a
  misspelt field a silent partial write in the record this system is made of.

**Accepted costs.**

- **Twelve months is a judgement.** It is long enough for an app's adoption and short
  enough that two code paths are not a permanent tax; it is not derived from any
  measurement the record has.
- **An adapter can outlive its feasibility.** `/v1` over a `/v2` schema holds while the
  data still expresses both; when it cannot, retirement arrives early or the schema keeps
  v1's ghost. The second is the worse outcome and the one a schedule invites.
- **Strict request members tie a feature to an upgrade.** A volunteer whose instance is
  older sees "your organiser needs to update" for something another organisation already
  has, and the app has to hide it cleanly rather than fail on submit.
- **Two inventories while both paths live.** Two error tables, two sets of route tests and
  two answer shapes for a year, and a client that can reach both by retrying the other
  path.
- **A dormant phone cannot submit until it updates.** The queue survives, but the person
  meets a store they may not be able to use, on a device the project does not control.
- **The retirement date is the app's promise, not the instance's.** An operator who stops
  applying releases will serve `/v1` forever and keep meeting inputs nobody tests any
  more; that is their choice, made visible.
- **`410` names the supported versions.** A stranger who probes a retired path learns
  which API version the instance runs — trivial, and the price of an actionable answer.

**Left open.** §16.17's handshake — whether the app confirms an address before asking for
credentials, and what an unauthenticated request to that address returns; this decision
requires only that the version is among the answers and that it arrives before a
credential is spent. Item 31's `Launch` half — security controls, deployment, backups and
monitoring — which is not a contract question and is not touched here. Whether the app
shows a notice ahead of a `Sunset` date, which is a client decision. And what `/v2` would
actually change: this decides the mechanism, and no breaking change is pending.

**Resolves and amends.** It closes §15.12 item 31's **Contract** half — the compatibility
and deprecation policy — and leaves the item open and `Launch`-flagged for its other
half, so the list of Contract gates falls from six to five. It amends §16.4's status and
code table with a `410` row and registers `API_VERSION_RETIRED`. It obliges §16.17's
handshake to expose the API version before a credential is spent, and decides nothing
else about that handshake. It confirms D-039's one-meaning rule per version and D-040's
frozen envelope names, and it follows D-069 rule 7's refusal-over-guess posture: an
instance that cannot serve a client says so in one line rather than half-answering. It
adds no route, audit action, notification type, index or unauthenticated route — §16.23's
nine and §16.36's seven stand — and it records itself in the §12 register.

## 16.51 Assignment boundaries: two instants, the days they fell on, and the arithmetic between them

**Confirmed decision (D-084) — 29 November 2026.**

Item 17 left one sentence to settle: §5.5's own open detail, that "the precise
meaning of 'effective end time' must be consistent with the assignment's time zone
and timestamp model". Three other places were waiting on it — §16.9 ends assignments
"with an effective end time equal to the archival instant", §16.24's eligibility rule
speaks of a work date inside a period, and §16.37 defers the assignment interval's
column types to §13 item 4. A date alone cannot answer it: archival happens at an
instant, and §5.5's example turns on 5:00 PM. An instant alone cannot either: an
entry's work date is frozen when it is written (D-069 rule 4), so a boundary derived
at read time would drift out of step with the dates it is compared against.

**The decision in one line: an assignment's interval is two instants plus the
organisation-zone dates those instants fell on, written once and never recomputed;
eligibility compares the entry's frozen work date to those frozen dates, and a
timestamped entry's end to the boundary instant.**

**Rules.**

1. **The columns.** `volunteer_assignments` carries `started_at timestamptz NOT
   NULL`, `ended_at timestamptz NULL`, `ended_by uuid NULL`, `starts_on date NOT
   NULL` and `ends_on date NULL`, in place of §16.37's "the interval's start and
   end". `ended_at` and `ended_by` are set together (D-070's rule, kept); `ends_on`
   is set exactly when `ended_at` is; `ends_on >= starts_on` and `ended_at >=
   started_at`.

2. **The dates are written once, in the organisation's zone, and never
   recomputed.** `starts_on` is the organisation-zone calendar date of
   `started_at`; `ends_on` that of `ended_at`. The server writes both in the same
   statement as the instants, never accepts them from a client, and never derives
   them at read. This is D-069 rule 4's discipline at the second place a local date
   is stored: an October boundary must not move when the zone is changed in
   December, exactly as an October entry's anchor does not. There is no periodic
   divergence job for them, unlike the anchor (§16.36 rule 3): after a zone change
   the comparison such a job would make is the wrong one, so the projection is
   validated at write and the constraints are the whole check.

3. **The boundary instant is whatever the ending act writes.** Under §5.4 an
   assignment ends at a self-service departure, at a coordinator's approval of a
   request, or at archival (§16.9); each already produces an instant, and that is
   the value written. The schema does not forbid an earlier value: if item 16's
   departure request later carries an agreed effective date, the approval writes
   that instant and `ends_on` stays its local date, with no column change.
   **Consequence, stated rather than left to be discovered:** because §5.4 keeps
   the assignment active until approval, an approval that lags the agreed last day
   by ten days leaves those ten days eligible. The volunteer was still assigned, so
   that is the correct reading, but it is not the reading "agreed departure date"
   invites.
   **Amended 29 November 2026 (§16.56, D-089):** the hypothesis above is closed
   rather than realised. §5.4's departure request and its approval mode are
   withdrawn, so the ending acts are the volunteer's own departure, an authorised
   removal and archival; each writes its own instant, there is no agreed last day,
   and the approval lag described here cannot arise. The rest of this rule stands
   unchanged.

4. **Date-level start, instant-level end for timestamped work.** An assignment
   covers work date `d` on its project when `starts_on <= d` and (`ends_on IS NULL`
   or `d <= ends_on`). A timestamped entry is additionally refused when its
   `endedAt` is after `ended_at`. A duration-only entry has no instant to test. The
   end asymmetry is §5.5's own: the departure date is inclusive for a date-only
   entry and bounded by the time for a timestamped one. The start is date-level for
   a different reason — an assignment's start is an approval, not a work boundary,
   so approving someone at 14:00 must not discard the shift they worked that
   morning — while its end is a revocation, after which the project no longer
   sanctions hours.

5. **The five-minute tolerance applies at the boundary too.** D-057 rule 4 accepts
   an instant up to five minutes ahead of the server clock, because refusing
   someone who submits the instant they stop costs more than three minutes of
   recorded time. The same tolerance is part of the end test, so a volunteer who
   stops the clock at 17:02 on the day an assignment ended at 17:00 is not refused
   for the two minutes that made the entry recordable. One number in both rules, or
   they disagree at the one moment they meet.

6. **Eligibility is the covering row, never a status.** Any one assignment row on
   the entry's project whose interval covers the work satisfies rule 4; overlapping
   assignments are permitted (D-070 holds no overlap rule), and a row that has
   ended still covers the dates it covered. Archival writes `ended_at =
   archived_at`, `ends_on` its local date and `ended_by` the archiving
   administrator (§16.9), and restoration revives nothing (D-042, D-043), so one
   row answers "why did this end" and "was this date eligible" without a status
   check or a second table.

7. **A duration-only entry on a boundary date gets the whole date, including after
   the boundary.** §5.5's owner decision made the departure date inclusive; §16.9's
   "work in the archival instant's future is refused" now carries the exception
   explicitly, because the same rule follows at archival. The exposure is real and
   is not argued away: a volunteer whose assignment ended at 17:00, or whose
   project was archived at noon, may record a duration-only entry for that whole
   date, up to D-046's 24-hour ceiling, and nothing in the shape can tell where in
   the day the work fell. It cannot be closed without reversing the owner's
   inclusive-date decision, and refusing the date outright would discard the
   ordinary "three hours that morning" entry the rule exists to keep. **Approval is
   the control:** a reviewer has the work date, the assignment's dates and
   `submittedAt` on the same decision, the same posture D-047 takes for an overlap.

8. **A correction is judged by the same arithmetic.** Moving an entry's work date,
   or either instant, re-runs rule 4 against the assignment history (D-057 rule 9);
   a date that leaves coverage is `409 DATE_NOT_ELIGIBLE`, and the import runs the
   same check per row (D-075). Nothing here is loosened for an administrator.

9. **A coordinator grant keeps a bare instant.** D-051's
   `project_coordinators.ended_at` gains no date projection: a grant is permission,
   and no eligibility is decided by the date it ended. The two tables look alike
   and are deliberately not the same.

10. **The read shape carries every field, and ending an assignment carries no date.**
    An assignment reads as `{ id, volunteerId, projectId, startedAt, startsOn, endedAt,
    endsOn, endedBy }` — the row's eight fields: instants for the audit line, dates for
    the boundary, and `endedBy` naming whoever wrote the end first (§16.56 rule 4).
    `endedAt`, `endsOn` and `endedBy` are present as `null` while the assignment is
    active. A client renders the stored date rather than converting the instant again.
    The ending act takes no date in its request, because today's acts produce their own
    instant (rule 3).

11. **One index is admitted, and the inventory becomes eight.** Eligibility is a
    lookup on `volunteer_assignments (volunteer_id, project_id, starts_on)`, run for
    every entry create, every edit that moves a date and every imported row;
    without it each of those scans the whole table. That is the full-table read
    D-073 admitted two `notifications` indexes for rather than a guess about a
    filter, and it is admitted on the same basis: the scan is certain, not
    hypothetical. Archival's fan-out by `project_id` still scans, and is accepted —
    one administrative act, not a hot path, and a second index for it would be the
    guess this rule refuses.

**The shape.**

```sql
ALTER TABLE volunteer_assignments
  ADD COLUMN started_at timestamptz NOT NULL,
  ADD COLUMN ended_at   timestamptz,
  ADD COLUMN ended_by   uuid REFERENCES users (id) ON DELETE RESTRICT,
  ADD COLUMN starts_on  date NOT NULL,
  ADD COLUMN ends_on    date,
  ADD CONSTRAINT assignment_end_pair
    CHECK ((ended_at IS NULL) = (ended_by IS NULL)),
  ADD CONSTRAINT assignment_end_date_pair
    CHECK ((ended_at IS NULL) = (ends_on IS NULL)),
  ADD CONSTRAINT assignment_interval_ordered
    CHECK (ended_at >= started_at AND ends_on >= starts_on);
```

An existing database adds the columns nullable, fills them from the rows it has,
and tightens the constraints in a later migration, in D-069's add-fill-remove
order.

```json
{
  "id": "3f9c2b41-…",
  "volunteerId": "9c21…",
  "projectId": "b7d2…",
  "startedAt": "2026-09-03T13:02:00Z",
  "startsOn": "2026-09-03",
  "endedAt": "2026-10-25T17:00:00Z",
  "endsOn": "2026-10-25",
  "endedBy": "4b7d…"
}
```

**Worked cases.** Dee's assignment on the pantry project started on 3 September and
ended at 5:00 PM on 25 October, organisation time:

| Case | Result |
|---|---|
| Timestamped entry 25 Oct, 13:00–16:30 | Eligible — it ends before the boundary |
| Timestamped entry 25 Oct, 13:00–17:30 | Refused `409 DATE_NOT_ELIGIBLE` — the work date is covered, the end instant is not |
| Timestamped entry 25 Oct, 17:00–17:30 | Refused — it starts at the boundary and ends after it |
| Timestamped entry 24 Oct, 23:00–01:00 | Eligible — it ends on the 25th at 01:00, before the boundary |
| Duration-only entry on 25 Oct, 3 hours | Eligible — the inclusive date (rule 7) |
| Duration-only entry on 26 Oct | Refused — after `ends_on` |
| Timestamped entry 3 Sep, 09:00–12:00, for an assignment approved at 14:00 that day | Eligible — the start is date-level (rule 4) |
| Ongoing assignment, `ends_on` null | No past bound from the assignment; D-057's five-minute future rule still applies |
| The zone changes from `Europe/London` to `Europe/Paris` in December | The October row still reads `endsOn` 25 Oct; an assignment created in December uses Paris |

**Considered and rejected:**

- **Instants only, the date derived at read.** One column per boundary and no
  projection to keep honest. But an entry's `workDate` is frozen (D-069), so after a
  zone change a frozen date is compared against a moving one: an entry that was
  eligible becomes ineligible when it is revalidated, months after it was approved.
  Two frozen facts stay consistent; one frozen and one derived cannot.
- **Local dates only.** The simplest row, and enough for eligibility. But §16.9 needs
  an instant to archive against, §5.5's own example turns on 5:00 PM, and a
  timestamped entry could claim the whole departure day — the rule the owner
  deliberately did not choose.
- **A local date and a wall-clock time, no zone or instant.** Matches how a departure
  is described out loud ("five o'clock on the 25th"). Ambiguous or non-existent
  twice a year, and it duplicates what the instants already fix.
- **A periodic divergence job over the dates.** Copying §16.36 rule 3's anchor check.
  It would compare stored dates against the zone currently configured, so after a
  zone change it reports every old row as a defect — the rows rule 2 exists to
  protect. Validation at write has no such failure mode.
- **Refusing duration-only entries on a boundary date.** Closes rule 7's exposure. It
  also discards the ordinary morning shift whose total the volunteer remembers and
  whose times they do not, which is the case the inclusive date was chosen for, and
  it contradicts §5.5's own example.
- **No index until a measurement.** D-069 rule 11 asks for a query plan showing a
  sequential scan at a named row count. Here the scan is not a filter that might be
  selective; it is the whole table on the write path, which is D-073's case in a
  sharper form. A cheap btree is the smaller decision.

**Accepted consequences:**

- Each boundary is stored twice, and the date cannot be recomputed: a zone change
  leaves old rows reading in the zone they were made in.
- With a date-level start and an inclusive end date, an assignment created and ended
  on the same local day covers that whole day for date-only work. Approval is the
  only check on a duration-only claim.
- Approval lag extends eligibility to the approval instant (rule 3), so a slow
  coordinator is a slow boundary.
- A volunteer abroad is judged by the organisation's calendar; "today" on their phone
  can be the organisation's yesterday.
- One more index on a table that gains a row per placement, and archival's fan-out
  still scans it.

**Left open:** who may end an assignment and by what route — item 18's act, and what a
 departure does to the volunteer's pending assignment requests (item 16). Whether item
16's approval ever carries an agreed effective date earlier than itself, which rule 3
allows without a column change. Whether a suspension pauses eligibility, which awaits
a route for `inactive` (§16.37's accepted costs). And a future-dated end, which would
need a rule for what eligibility means between the act and the date — not a column.

**Resolves and amends.** It closes §15.12 item 17 — the last Contract gap in the
assignment model — and §13 item 4, which asked the same question in the older list, so
the list of Contract gates falls from five to four. It closes §5.5's open detail,
§15.3.7's "remain to be specified" and §16.37's deferral of the interval's column
types, and replaces that row. It resolves §15.3.6's deferred note about recording who
ended an assignment, which D-070 had already overruled in the table. It amends §16.36
rule 10 with an eighth performance index and the inventory count that follows, and
§16.9's eligibility bullet with the duration-only exception at the archival date. It
adds no route, error code, audit action, notification type or unauthenticated route —
§16.23's nine and §16.36's eight stand — and it records itself in the §12 register.

## 16.52 A request outlives an assignment, not a membership

**Confirmed decision (D-085) — 29 November 2026.**

Item 16 had one question left after D-065 settled the entry half: what a
departure does to the volunteer's pending assignment requests. D-052 rule 1
already claimed the answer for the hardest case — when a membership ends, the
person's pending requests "cancel under the existing departure rules" — but
those rules were written for archival (§16.9), and no rule said what a departure
from a project does. Worse, §16.9 cancels requests "with outcome `cancelled:
project archived`" while §16.37's status set is `pending`, `approved`, `rejected`
and `withdrawn`: the table cannot store the outcome the record already promises.
A system cancellation cannot borrow `withdrawn` either, because §15.3.5 makes
withdrawal the volunteer's own act and D-070 requires `decided_by` with
`decided_at` — borrowing it would attribute an administrator's act to the person
whose membership it ended.

**The decision in one line: a pending request outlives the assignment it was
meant to feed, and ends with the membership — as `cancelled`, written by the
act that ends the membership in that act's own transaction.**

**Rules.**

1. **A project departure cancels nothing.** An assignment ending (§5.4,
   §16.51) ends an assignment; it does not withdraw a request. Requests to other
   projects stand, and one on the same project stands too — that state is
   reachable when a coordinator assigns someone directly while their request is
   open (§15.3.4; §15.3.5's rule binds the submission, not this), and resolving it is
   that coordinator's decision rather than a side effect of departure. The
   volunteer may withdraw it at any time (§15.3.5).

2. **A membership ending cancels every pending request the person holds.**
   Removal (D-052 rule 1), erasure (§16.38, D-071) and any later ending this
   record defines: every `pending` row for that volunteer becomes `cancelled` in
   the same transaction as the act that ends the membership. This is what makes
   D-052's sentence executable, and it means a coordinator's queue can never
   hold a request from someone who cannot act on it.

3. **`cancelled` is the fifth status.** `assignment_requests.status` becomes
   `pending`, `approved`, `rejected`, `withdrawn`, `cancelled`. `decided_at` is
   the instant of the ending act and `decided_by` the actor who performed it —
   the archiving coordinator or administrator for §16.9, the administrator who
   removed or erased the person for §16.38. D-070's paired-field rule, the
   `(status = 'pending') = (decided_at IS NULL)` rule and the partial unique
   index all hold unchanged; only the vocabulary grows.

4. **`cancelled` is not `withdrawn`.** Withdrawal is the volunteer's own act and
   names the volunteer (§15.3.5); cancellation is the response to another act and
   names its actor. Merging them would put a sentence in the volunteer's history
   they never wrote — that they gave up a request an administrator ended. §16.9's
   "outcome `cancelled: project archived`" was an outcome label, not a status
   value: the status is `cancelled`, and why it happened lives in the audit row
   of the act that caused it. A request carries no reason column.

5. **Archival notifies; a membership ending does not.** The archival
   cancellation writes `ASSIGNMENT_REQUEST_CANCELLED` to the requester, which
   D-042 already promises and D-068's vocabulary already names. A cancellation
   caused by removal or erasure writes none: the recipient can no longer
   authenticate, and on erasure the mailbox is emptied with the rest of the
   personal data (D-068 rule 9). Neither act notifies a coordinator — archival's
   confirmation names how many requests will be cancelled (§16.9), and a removal
   is an administrator act whose effect is the queue itself.

6. **One transaction, and only rows still `pending`.** The ending act updates
   rows whose status is `pending` and nothing else, so a decision that commits
   first is honoured and the ending still succeeds. Archival already is one
   transaction (D-042); removal and erasure join it. A membership cannot be
   removed with a live request left behind, and no badge can count one.

7. **No route.** Nobody cancels a request directly. Withdrawal is the
   volunteer's route; cancellation is a consequence of an act that ends
   something else. No new error code, notification type or audit action: the act
   writes its own row (D-067), and archival writes one row for the act rather
   than one per request, as the import does for its rows (D-075). The cancelled
   rows carry their attribution in `decided_by`.

8. **The counts and the history follow.** `pendingAssignmentRequests` (D-076)
   counts `status = 'pending'`, so a cancelled row leaves every badge and queue
   without a second predicate. The volunteer's own history keeps the row,
   showing `cancelled` with its date and actor, and the request list's status
   filter accepts the fifth value. A rejoin writes a new membership (D-081) and
   starts clean; a restored project does not revive its cancelled requests
   (§16.10); the volunteer may submit a new request under §15.3.5.

9. **This lands before the contract, so it is not a versioning event.**
   `assignment_requests.status` is one of D-083 rule 2's closed enums, where a
   new value is breaking and would need a new major path. No `/v1` contract has
   been drafted yet, so the value is added now; after the first release it could
   not be.

**The shape.**

```json
{
  "id": "9d41c2e0-…",
  "volunteerId": "3f9c2b41-…",
  "projectId": "b7d2…",
  "status": "cancelled",
  "requestedAt": "2026-11-02T09:14:00Z",
  "decidedAt": "2026-11-29T11:02:00Z",
  "decidedBy": "1a7e…"
}
```

**Worked cases.**

| Case | Result |
|---|---|
| Sal asks to join Pantry; a coordinator assigns them directly; that assignment ends | The request stays `pending`; the coordinator decides it, or Sal withdraws it |
| Sal leaves Pantry while holding a pending request to the kitchen | Untouched — a project departure cancels nothing |
| Nadia archives Pantry while three requests are pending | Three `cancelled` rows at the archival instant, `decidedBy` Nadia; each requester is notified |
| An administrator removes Sal, who holds two pending requests | Both `cancelled` in the removal's transaction, `decidedBy` the administrator; no notification |
| An administrator erases Sal, with the same two requests | The same, at the erasure's instant; the mailbox goes with the erasure |
| A coordinator decides a request while the removal commits | One wins on `status = 'pending'`; the ending act leaves a decided row alone |
| Pantry is restored after archival | The cancelled requests stay cancelled (§16.10) |

**Considered and rejected:**

- **Reusing `withdrawn` for system cancellations.** No schema change, and the
  queue empties the same way. But the history then says the volunteer withdrew,
  `decided_by` names the wrong actor, and the record contradicts the
  `ASSIGNMENT_REQUEST_CANCELLED` type D-068 already fixed.
- **Deleting the pending rows.** A clean queue with no fifth status. It destroys
  the person's record of what they asked for, which D-011 and D-052 exist to
  keep, and leaves a coordinator unable to tell a cancelled request from one
  never made.
- **Cancelling the volunteer's requests on a project departure too.** One rule
  for every departure. It strips requests the volunteer never withdrew, on
  projects they may still join, because they remain a member; the event does
  not justify the act.
- **Two cancellation statuses, `cancelled_archived` and `cancelled_removed`.**
  The reason is in the enum, so a client need not look further. It grows a
  closed enum by two, doubles every switch, and stores a fact the audit row
  already holds.
- **A `cancellation_reason` column.** The same information, beside the status.
  It duplicates the act's audit row and can disagree with it, which is the
  objection D-046 makes to a stored `backdated` flag.
- **A direct cancel route.** An administrator could tidy a queue. It adds an
  authority question the record has not answered, and a status change nobody
  asked for; withdrawal and the two ending acts cover every case.
- **Notifying a removed person.** One more row in the transaction. The
  recipient cannot authenticate, and on erasure the row would be deleted in the
  same act that wrote it.

**Accepted consequences:**

- The status set a client switches on grows to five, so every client decision
  about a request gains a branch — added before the contract exists, as rule 9
  says.
- A redundant pending request can outlive a project departure, and a
  coordinator's queue will show it until someone decides it.
- `decided_by` on an archival cancellation names the archivist rather than
  anyone who decided the request; the field means "who caused this to end",
  which is the same meaning it has for a removal.
- A removed volunteer is told nothing. The row is there if they return, and
  until then it is unreadable to them by design.
- The act writes one update per pending request the person holds — bounded by
  one person's own requests, not by the organisation's.

**Left open:** the removal act's route and authority (§15.12 item 18), which
rule 2 assumes but does not decide. Whether a future `inactive` suspension
cancels anything — I would say no, because a suspension is not a departure and
the person remains a member. And whether a direct assignment should resolve a
redundant pending request, which is additive and changes no shape here.

**Resolves and amends.** It closes §15.12 item 16 in full and with it D-052
rule 1's dangling reference, so the Contract gates fall from four to three. It
amends §16.37's `assignment_requests` row with the fifth status and its
attribution, records §15.3.5's three outcomes gaining the two ending events, and
corrects §16.9's outcome label to the status the table can hold. It confirms
D-068's `ASSIGNMENT_REQUEST_CANCELLED` type and D-076's count predicate rather
than adding to either. It adds no route, error code, notification type, audit
action, index or unauthenticated route — §16.23's nine and §16.36's eight stand
— and it records itself in the §12 register.

## 16.53 Removal: the act that ends a membership, and the four records it closes

**Confirmed decision (D-086) — 29 November 2026.**

Item 18 had its vocabulary, its restoration answer and most of its effects
settled, and no act. §16.46 rule 7 makes `DELETE /v1/memberships/{id}`
pending-only, answers `204`, and says in as many words that "ending an active
membership is a departure, which sets `removed` and keeps the row under D-052"
— while giving that departure no route and no authority. §15.2.2 has carried the
same four questions since November. And the effects were not quite complete:
D-052 rule 1 ends the role, the grants and the sessions, D-085 ends the pending
requests, but nothing ended the person's **assignments** — the one record that
would have outlived the membership and, through D-084's eligibility arithmetic,
come back to life on a rejoin.

**The decision in one line: `POST /v1/memberships/{id}/removal`, administrator
only, `200` with the membership, one transaction ending the membership, its
grants, its assignments and its pending requests, refused when it would leave
no active administrator.**

**Rules.**

1. **Route and authority.** `POST /v1/memberships/{id}/removal`,
   administrator only, with an optional body `{ "reason": "…" }`. It answers
   `200` with the membership's read shape, carrying `status: "removed"` and
   `removedAt`. A coordinator never holds this authority: coordination is
   authority over a project's assignments, never over a person's membership
   (§16.18). A caller without the role gets `403 FORBIDDEN`; an id outside the
   caller's scope and an unknown id are both `404 NOT_FOUND` (§15.8.9).

2. **`200`, not `204`.** The row survives as `removed` under D-052, so D-055's
   "deletion is the only `204`" holds and the caller receives the resource it
   changed. `removedAt` is the instant of the act.

3. **Idempotent by outcome.** A second call on a `removed` membership answers
   `200` with the same resource, because a lost response must not become a
   retry loop. A `pending` membership is `409 INVALID_TRANSITION` — its ending
   is the withdraw route §16.46 rule 7 already defines — and `PATCH` to `active`
   after a removal stays `INVALID_TRANSITION`, because D-081 restores nothing.

4. **`409 LAST_ADMINISTRATOR` when the act would leave none.** The count of
   active administrators is taken inside the transaction, for removal and
   demotion alike, and it covers the administrator acting on themselves as well
   as on someone else. §16.18's "by another administrator" is amended to that
   count: an instance must never be left with nobody able to administer it, and
   the installation command cannot be re-run while an administrator exists
   (§16.44).

5. **One transaction, five records.** The membership's status and `removed_at`;
   every open `project_coordinators` grant ended with `ended_at` and `ended_by`
   (D-051); **every active assignment ended** with D-084's `ended_at`,
   `ended_by` and `ends_on`; every pending assignment request `cancelled` with
   `decided_by` the administrator (D-085); and every pending project-creation
   request `cancelled` the same way, since §16.57 (D-090) gave creation a request
   object to leave behind. Time entries are untouched and keep their approval
   state (D-065 rule 13), and pending entries stay reviewable.

6. **Sessions stop through the check, not a write.** D-056's per-request
   membership test and the refresh route already make every session unusable at
   the next request; the act stamps no session and deletes none.

7. **No notification.** D-068's thirteen include no membership type, and the
   recipient can no longer authenticate; the audit row is the record, and a
   rejoin (D-081) is where the person learns what happened.

8. **One audit row: `revoked`, `entityType: "user"`.** The administrator is
   the actor, the person the entity, `changes` holds the status move and the
   counts of grants, assignments and requests closed, and the optional reason
   lands in `reason` — not in a membership column, which has none. No new
   action, no new notification type, no new index.

9. **Erasure is the same ending with D-071's act.** An erasure ends the
   membership through the same four records and then pseudonymises the user row;
   it does not call this route, and does not need to — both write the same
   transaction.

10. **No confirmation route, and no counts in the response.** The act returns
    its resource (D-055 rule 9), not an impact summary. An administrator's
    screen can read the person's assignments and requests before confirming,
    which is a client read of existing lists rather than a new route.

**The shapes.**

```http
POST /v1/memberships/5c1e…/removal HTTP/1.1
Authorization: Bearer eyJhbGciOi…
Content-Type: application/json

{ "reason": "Moved away in October" }
```

```json
{
  "id": "5c1e…",
  "userId": "3f9c…",
  "role": "volunteer",
  "status": "removed",
  "joinedAt": "2025-02-11T09:00:00Z",
  "removedAt": "2026-11-29T12:40:00Z"
}
```

**Worked cases.**

| Case | Result |
|---|---|
| An administrator removes a volunteer with two active assignments and one pending request | `200`; membership `removed`, both assignments ended at the instant, the request `cancelled`; entries untouched |
| The same call replayed after a lost response | `200` with the same membership; no second audit row |
| Removing a membership that is still `pending` | `409 INVALID_TRANSITION` — the withdraw route is the one for it |
| Removing the only active administrator | `409 LAST_ADMINISTRATOR`, nothing written |
| The last administrator calls it on themselves | The same refusal — the count, not the actor |
| An administrator removes another administrator while two remain | Allowed; that person's grants end and their sessions stop at the next request |
| A removed person rejoins in March | A new membership (D-081); the old assignments stay ended, so no date is eligible through them |
| A member is erased | The same four records, then the user row is pseudonymised (§16.38) |

**Considered and rejected:**

- **Widening `DELETE /v1/memberships/{id}` to active rows.** One route for
  "not a member any more". It gives one verb two meanings and two response
  shapes (`204` for a pending application, `200` for a person), reverses
  §16.46 rule 7's explicit refusal, and blurs the line D-055 draws around
  deletion.
- **`PATCH /v1/memberships/{id}` with `{ "status": "removed" }`.** It mirrors
  the approval's `PATCH` to `active`. It also makes a status field a back door
  into the terminal state and legalises the transition D-070's guard exists to
  refuse.
- **No removal; erasure is how a person leaves.** No new route. It destroys the
  identity in order to end a membership, which is the trade D-052 exists to
  refuse.
- **Self-removal at `DELETE /v1/me/membership`.** A volunteer could leave
  without asking. It needs its own confirmation, a decision about pending hours
  and an answer for the last administrator, and the MVP has never asked for it.
- **A bulk removal.** Twenty members, one call. It needs its own partial-failure
  contract — which succeeded, what is retried — which D-079 already declined
  for approvals.
- **Returning counts of what was closed.** Confirms the impact in the response.
  It restores the after-the-fact count D-042 removed and can disagree with the
  confirmation the administrator actually approved.

**Accepted consequences:**

- One more action route and one more registered code, so the error table grows
  from twenty-six codes to twenty-seven.
- The first route on which an administrator acts on another person's membership
  record; the audit row names both parties and the reason.
- The last-administrator count must be serialised with demotion, so two
  concurrent acts cannot each see two administrators. It stays an API rule
  inside the transaction (D-051, §16.37), not a trigger.
- An offline phone learns by failing to authenticate rather than by a message;
  the act is silent by design.
- Four writes in one transaction make a removal touch every table a person
  appears in — all-or-nothing, and slower on a long-serving member than on a
  new one.

**Left open:** a route for `inactive`, which stays deferred with suspension
(§15.2.1); self-removal; a bulk removal; and whether a member may ever ask to be
removed rather than asking an administrator.

**Resolves and amends.** It closes §15.12 item 18 and §15.2.2's four open
questions — the timer is moot (D-048), nothing is restored (D-081), an offline
write fails authorization when it syncs, and the pending requests are cancelled
(D-085) — so the Contract gates fall from three to two. It amends §16.18's
last-administrator bullet with the count rule and the code, §16.4's `409` row
with `LAST_ADMINISTRATOR`, §16.37 answer 1 and its left-open list with the
assignment effect, §16.46 rule 7 with the pointer to the new route, §15.2.2's
status, and D-052 rule 1 with the assignment it had left out. It adds one
route, one code, no notification type, no audit action and no index — §16.23's
nine, §16.36's eight and §16.34's twenty stand.

## 16.54 The profile: two fields, edited by their owner

**Confirmed decision (D-087) — 29 November 2026.**

Item 23 asked two things: which profile fields exist, and how an address or a
name changes. §16.37 had already fixed `users` as `id`, `email`,
`display_name`, `anonymised_at`, and the registration body carries exactly
`displayName` and `email` (§16.46 rule 13). §3.4 still proposes storing
`firstName` and `lastName` and deriving the display name — no table has them —
and §3.5 says an address change "should use a separate verification process",
a process that cannot exist here: the instance has no outbound channel and
never sends anything to an address (D-078 rule 11; D-079 rules 8 and 13).
Meanwhile nothing edits a user at all, so the unique index could refuse an
address and no legitimate change could be made. The remaining question was not
whether the address is verified — it is not — but who may write the profile,
and what the write means.

**The decision in one line: two fields, `displayName` and `email`; the person
edits both at `PATCH /v1/me`; nobody else edits them; and an address is a claim,
never a proof.**

**Rules.**

1. **Two fields, and only two.** `displayName` is required, trimmed, 1–100
   characters, not unique, and not validated against a naming convention
   (§3.4's own rule). `email` is required, case-folded, at most 254 characters,
   and unique among live accounts. `anonymisedAt` is not a profile field.
   There are no `first_name` or `last_name` columns: §16.37's single
   `display_name` supersedes §3.4's storage proposal, which was never carried
   into a table and which no route reads in parts.

2. **`PATCH /v1/me` is the route**, authenticated, answering `200` with
   `{ id, displayName, email, role, status, joinedAt }`. An unknown member in
   the body is `400 VALIDATION_FAILED` carrying `UNKNOWN_FIELD` (D-083 rule 3),
   so a misspelling is an error rather than a silent no-op.

3. **Self-service only.** An administrator cannot rewrite another person's
   name or address. Nothing verifies an address, so an administrator able to
   change one could move another person's sign-in door with no check on either
   side; the profile is the person's own data, which is D-052's split. Someone
   who cannot sign in is recovered with an enrollment grant (D-078), which is
   not bound to any address in the first place.

4. **An address change is a new claim.** No verification (§15.12 item 23's
   settled half), `409 EMAIL_IN_USE` when a live account holds the address —
   the code registration already uses — and the old address is released the
   moment it is replaced, free for someone else to claim, with nothing but the
   record to tell them apart. Sessions survive, because a session names the
   user and never the address.

5. **A name change is visible wherever the display name is read, reports
   included.** `memberName` is the current display name rather than a copy
   stored on each entry (D-074), so a rename relabels history. One identity,
   one label, and no second source that can disagree with it.

6. **One audit row.** `updated`, `entityType: "user"`, the caller as actor,
   `changes` with before and after. No notification — the actor is the person,
   and D-068 never notifies the actor of their own act — and no change-feed
   entry, because user rows are not in the feed (D-064).

7. **No version, and last write wins.** `users` carries no `version`, so two
   devices editing at once write two audit rows and the later value stands. A
   profile change ends no session.

8. **Read scope.** The caller's own profile carries `email`; an
   administrator's roll carries it; a coordinator-facing directory carries
   `id` and `displayName` only. An address has no coordination use and is
   personal data with no product need in that view, which is §3.4's own
   standard applied to a read.

9. **Erasure is the only other writer.** It replaces both fields with the
   constants D-071 fixes, and a removed person cannot sign in to change
   anything; a rejoin (D-081) gives them a session, not a new profile.

**The shapes.**

```http
PATCH /v1/me HTTP/1.1
Authorization: Bearer eyJhbGciOi…
Content-Type: application/json

{ "displayName": "Dee Okafor", "email": "dee.okafor@example.org" }
```

```json
{
  "id": "9c21…",
  "displayName": "Dee Okafor",
  "email": "dee.okafor@example.org",
  "role": "volunteer",
  "status": "active",
  "joinedAt": "2025-06-14T10:02:00Z"
}
```

**Worked cases.**

| Case | Result |
|---|---|
| Dee marries and changes her display name | `200`; every list, report and label shows the new name, and past report rows relabel |
| Dee changes her address to one another live account holds | `409 EMAIL_IN_USE`; nothing changes |
| Dee changes her address, and a stranger registers the old one | Allowed — the old address was released; two separate identities, told apart only by the record |
| An administrator tries to change Dee's address | No route: the only profile writes are the caller's own and erasure |
| An erased member's row | "Former member" and the sentinel address; no profile route reaches it |
| A coordinator opens the member directory | `id` and `displayName`; no address |
| Two devices edit the name at once | Both writes are audited, and the later value stands |

**Considered and rejected:**

- **Administrator edits.** The roll fixes a wrong name or address. It also lets
  an administrator point someone else's sign-in address anywhere, with no
  verification on either side to stop it.
- **Both routes.** Anyone with authority can fix anything, and the takeover
  surface of the first alternative comes with it, for no additional guarantee.
- **Storing first and last names and deriving the display name.** §3.4's
  original shape. It is a second source of truth for one label that every
  route already reads as a single field, and nothing reads a part on its own.
- **Phone, pronouns, photo and the other optional fields.** Each is personal
  data with no product need in the MVP — §3.4's own standard — and the phone has
  no use without an SMS channel the design does not have.
- **No change routes at all.** The cheapest surface. It leaves a typo in an
  address permanent and a name frozen for life, and the unique index would be
  the only thing a changed address could ever meet.
- **Re-authentication before a profile change.** A security habit from
  password systems. There is no password to enter (D-078), and the caller
  already holds a session; it would be a second credential check with nothing
  to check.

**Accepted consequences:**

- An address is never proof, so a typo can lose the sign-in door and hand the
  old address to someone else. An existing session or an enrollment grant opens
  it again.
- An administrator cannot correct a member's name or address; they must ask the
  person, or issue a grant if the person cannot get in.
- A rename relabels past reports, because the name is joined rather than
  copied.
- Two devices editing at once resolve silently to the later value, with both
  writes in the trail.
- The coordinator-facing directory never shows an address, so a coordinator who
  needs one asks an administrator.

**Left open:** optional fields — phone, pronouns, photo, a first/last split —
which are Features with no consumer yet; a future verification channel, which
would need an outbound channel the design has deliberately ruled out; and
whether any coordinator-facing screen ever needs an address, which rule 8
answers for the directory only.

**Resolves and amends.** It closes §15.12 item 23 and §13 item 10, which asks
the same question in the older list, so the Contract gates fall from two to one.
It retires §3.4's storage proposal and §3.5's verification sentence, adds the
length checks to §16.37's `users` row, and clears the field-set note from
§16.44's left-open list. It adds one route and no error code — `EMAIL_IN_USE`
already exists — no notification type, no audit action, no index and no
unauthenticated route: §16.34's twenty, §16.36's eight and §16.23's nine stand.

## 16.55 A policy change splits the queue; it never empties it

**Confirmed decision (D-088) — 29 November 2026.**

Item 24 was the last Contract gate, and it existed because D-045 said so about
itself: that decision settled how an approval-policy change treats a time entry
and then wrote "this rule covers time entries only", leaving "pending assignment
requests and other pending operations" to a decision of their own. §16.39 rule 6
had meanwhile made the retention windows administrator-only, audited settings.
What was missing was the general rule, and a way to tell a setting that decides
how a submission is handled from one that decides whether an act may happen
now — the two were being reasoned about as if they were the same thing.

**The decision in one line: the policy in force when the server accepts a
submission governs it, a change splits the queue by that instant, and no pending
row is auto-approved, auto-rejected or cancelled by a settings change.**

**Rules.**

1. **Two kinds of setting.** A **submission policy** decides how work is handled
   when it arrives — entry approval (D-045), whether joining needs approval
   (§5.3). An **act-time permission** decides whether an act may be performed —
   the coordinator edit switch (D-065), a role, a grant. The first is fixed at
   submission; the second is read at the act. Every future setting is one or the
   other, and the decision that introduces it says which.

2. **The submission instant is the split.** The policy in force when the server
   accepts the submission governs it: not the work date, not when the volunteer
   opened the app, not when a queued submission was written. An offline
   submission is judged when it arrives (D-045, §8.2).

3. **Nothing pending is converted.** Turning assignment approval off does not
   auto-approve pending requests; turning it on neither cancels them nor
   requires requests for assignments that already exist. A pending entry keeps
   the handling it entered. A pending membership and an access request remain an
   administrator's decision. No settings change approves, rejects, cancels or
   reopens anything.

4. **A change is available, not applied.** With approval off, a volunteer
   holding a pending request may withdraw it and join directly at once (§15.3.5,
   §16.52); with approval on, a member may request. The choice stays with the
   person whose request it is, and a queue drains by decisions or withdrawals
   rather than by a switch.

5. **Act-time permissions are read when the act is attempted.** Turning the
   coordinator edit switch off stops the next edit and revisits no completed
   one; a coordinator mid-flow gets `403 FORBIDDEN`. No pending row depends on
   an act-time setting, so there is nothing to convert.

6. **Project creation is act-time, and its queue is a submission.** No pending
   creation object existed, so a change governed only later creations; a pending
   creation request, if one were introduced, would be a submission and rules 2–4
   would apply to it. **Amended 30 November 2026 (§16.57, D-090):** one has been
   introduced, so the conditional is spent — the setting is read when the direct
   route is attempted, and the request it forces is judged by the policy in force
   when the server accepted it.

7. **A settings change is one administrator's audited act.** Administrator-only,
   effective at the instant it is accepted, and written as one `updated` audit
   row with `entityType: "organisation"` and the settings that moved in
   `changes`. `organisation` joins D-067's entity types, the eighth, because
   §16.39 rule 6 already required settings changes to be audited and there was
   no type to file them under. The route and the field names stay with item 29.

8. **No policy copy on any row.** An entry's `approvalStatus` already records
   how it entered — `not_required` versus `pending` — a request's existence
   records that approval was required, and a membership's `pending` status
   records that it waits on a decision. A stored policy would be a second copy
   that can disagree with the state it explains.

**Worked cases.**

| Case | Result |
|---|---|
| Nadia switches assignment approval off with three requests pending | The three stay pending; she may approve them or the volunteers may withdraw and join directly; the next join creates an assignment with no request |
| She switches it back on a month later | Assignments made in between stay; a new join needs approval; no request is back-filled |
| She switches entry approval off with twelve entries pending | The twelve stay pending; entries submitted after the change are `not_required` (D-045) |
| She turns the coordinator edit switch off while Priya has an edit form open | Priya's next save is `403 FORBIDDEN`; her earlier edits stand |
| A request was written offline before the switch and syncs after | Judged at sync, so the new policy governs (rule 2) |
| She shortens the mailbox window | Rows inside the new window go at the next sweep (D-072, D-073); a row already swept is not restored |

**Considered and rejected:**

- **Applying a change immediately to everything pending.** Consistent with
  "the current policy" read literally, and it empties or floods a queue without
  anyone acting. D-045 already rejected it for entries.
- **Cancelling the work a policy used to gate.** Turning assignment approval
  off cancels pending requests. It destroys an intent the person expressed
  under the old rule — the thing §16.52 rule 1 exists to protect — for a
  change they did not make.
- **Storing the policy on every row.** A column per policy, so a row can say
  which rule judged it. Nothing needs to read it: the row's state already says
  how it entered, and a copy can drift from the state it explains.
- **Treating the coordinator edit switch as a submission policy.** One rule for
  every setting. The switch gates an act and gates nothing that is pending, so
  there is no queue for it to split.
- **Freezing settings once data exists.** No surprises after the first entry.
  It makes an organisation's own policy unchangeable by the people who run it,
  and every setting in the record is written as adjustable.

**Accepted consequences:**

- An organisation that turns approval off still has a queue to drain; its
  volunteers can drain it themselves, one withdrawal at a time.
- An organisation that turns approval on keeps every existing direct assignment
  and gains no back-filled requests.
- A coordinator can meet a `403` between opening a screen and pressing the
  button.
- Every future setting needs one sentence saying which kind it is.
- `organisation` becomes an eighth audit entity type, so a client's switch on
  `entityType` grows once — before the contract exists, not after.
- Two administrators changing the same setting at once resolve last-write-wins;
  the organisation row carries no `version`, and both writes are in the trail.

**Left open:** the settings route's path and field names, which item 29 will
settle; whether any setting ever becomes immutable after data exists; and whether
a settings change notifies anyone, which today it does not — no type covers it,
and the actor is the only person it is guaranteed to concern. **Amended 30
November 2026 (§16.57, D-090):** what `projectCreationRequiresApproval` approves
is no longer open — a project-creation request, with no pending project object
behind it.

**Resolves and amends.** It closes §15.12 item 24 — the last Contract gate — so
no gap now stands between the record and a draft, and item 29 is the drafting
work itself. It amends §16.12's "covers time entries only" rule and its deferred
line, makes §16.39 rule 6's settings rule the general one, adds `organisation` as
D-067's eighth entity type and amends §16.34 rule 2 and §16.37's audit row with
it, and records itself in the §12 register. It adds no route, error code,
notification type or index — §16.23's nine, §16.36's eight, §16.34's twenty
actions and D-068's thirteen types stand.

## 16.56 Leaving is the volunteer's own act; removal is someone else's

**Confirmed decision (D-089) — 29 November 2026.**

This gap was not on §15.12's list. It surfaced while working out what still stood
between the record and a draft: §5.4 required an organisation setting with two
departure modes and said a pending departure request "does not end the
assignment", and nothing in the record gave that request a table, a status, a
route or a notification. D-084 rule 3 was already describing an approval that did
not exist. The owner's answer withdraws the second mode rather than building it.

**The decision in one line: a volunteer may end their own assignment at once and
without approval; removing them is a separate act performed by someone with
management authority over the project; nothing is stored to make either one a
request.**

**Amended 30 November 2026 (§16.56, D-089):** a departure is not silent. The
owner has settled that it notifies the project's coordinator, so rule 6 now
writes one `ASSIGNMENT_ENDED` row per active grant holder on the project, and
the accepted consequence reading "a coordinator finds out when the roster
changes" is superseded. The type is reused rather than added, and the
no-schema, no-setting, no-code half of the decision is unchanged.

**Rules.**

1. **The two-mode requirement is withdrawn, not deferred.** There is no
   organisation setting for departure approval in the MVP: departure is always
   immediate and always the volunteer's own act. The mode would add a queue, a
   status machine, three routes and a notification vocabulary for a decision one
   coordinator makes in a single click — and an organisation that wants someone
   gone already has the removal act. If a notice period or an approval step is
   ever wanted, it is a new decision with a request object of its own; nothing is
   reserved for it here.

2. **Departure has its own route.** `POST /v1/assignments/{id}/departure`, the
   caller being the assignment's own volunteer, no body. It answers `200` with the
   assignment and ends it at the instant the act is accepted: `ended_at` is that
   instant, `ends_on` its organisation-zone date and `ended_by` the volunteer
   (D-084 rule 1). An assignment that is not the caller's own answers `404
   NOT_FOUND`, like any addressed object outside scope (§16.4's disclosure rules);
   there is no separate refusal code.

3. **Removal is the other act, with the other authority.** `POST
   /v1/assignments/{id}/removal`, by an administrator or by a coordinator holding an
   active grant on the assignment's project (§15.3.4). It answers `200` with the
   assignment and ends it at its own instant, `ended_by` the actor, and it raises
   `ASSIGNMENT_ENDED` to the person removed. The two routes are not interchangeable:
   the departure route refuses anyone who is not the assignment's volunteer, and the
   removal route refuses anyone without management authority over the project — which
   includes a volunteer who holds no grant there.

4. **Both write the same three columns, and the first write wins.** Each is an
   `UPDATE … WHERE ended_at IS NULL` in a transaction of its own, so two acts on one
   assignment cannot both claim the end. A second call — by either route — answers
   `200` with the row as it stands and writes nothing: ending an ended assignment is
   the outcome the caller asked for, so it is not a `409` (D-086's idempotency by
   outcome). `ended_by` names whoever wrote it first.

5. **No request, no pending state, nothing to cancel.** There is no departure
   table, no fifth assignment state, no `decided_at` and no expiry. §4's lifecycle
   stays the join request's, with D-085's five statuses; the cancellation rules
   gain nothing, because there is never a pending departure for an archival or a
   membership ending to act on. The assignment's `ended_at` and `ended_by` plus the
   audit row are the whole record of who ended it and when.

6. **A departure tells the project's coordinators; a removal tells the person
   removed.** D-068 rule 2 writes a notification inside the act's own
   transaction, one row per recipient, with the recipient set resolved at the
   write's instant, so a departure inserts an `ASSIGNMENT_ENDED` row for each
   active grant on the assignment's project — the people who have to re-plan the
   shift — and none for a grant that started a minute later or ended a minute
   earlier. D-068 rule 4 still excludes the actor, so a volunteer who coordinates
   the project they are leaving is not told about their own act; an administrator
   with no grant on that project is not a recipient either, because the
   notification names the project's roster and an administrator's view of it is
   the roster itself. No active coordinator means no row. Removal raises the same
   type to the person removed. D-068's thirteen types stand — this reuses
   `ASSIGNMENT_ENDED` rather than adding a type — and §5.4's "the relevant
   coordinator may be notified" is now a rule instead of a suggestion.

7. **Departure ends the volunteer assignment and nothing else.** A coordinator
   grant on the same project is a separate record ended by its own act (§2.4,
   §16.18); pending time entries are untouched (D-065 rule 13); and eligibility
   after the boundary is D-084's arithmetic — a timestamped entry may not end after
   `ended_at` within D-057's five minutes, while a duration-only entry may still
   use the whole boundary date.

8. **Nothing is added to the schema, the settings or the code list.** No table, no
   column, no index, no setting, no error code and no notification type: two
   routes, and an audit row against `assignment` with the `updated` action, a type
   and an action that already exist. §16.37's `volunteer_assignments` row needs no
   change — `ended_at`, `ended_by` and `ends_on` are the whole of it.

**Worked cases.**

| Case | Result |
|---|---|
| A volunteer leaves halfway through a shift | The assignment ends at that instant and each active coordinator on the project gets one `ASSIGNMENT_ENDED`; a timestamped entry ending after it is `409 DATE_NOT_ELIGIBLE`, and a duration-only entry for that date is still accepted (D-084 rule 7) |
| The project's only coordinator leaves | The assignment ends and no notification is written: the actor is excluded, and there is no other grant holder to tell |
| An administrator with no grant on the project | Is not told; the row is the roster's, and the notification set is the project's active grants |
| A coordinator removes a volunteer | The same three columns, `ended_by` the coordinator, and `ASSIGNMENT_ENDED` in the volunteer's inbox |
| The volunteer calls the removal route | `404 NOT_FOUND` unless they hold a grant on that project, in which case removal is theirs to perform |
| Two coordinators remove one assignment at once | One writes; the other answers `200` with the row and the first actor's `ended_by` |
| The volunteer is also a coordinator on that project | The departure ends the assignment; the grant survives until it is ended by its own act (§2.4) |
| A coordinator departs a project they coordinate | The assignment ends through the departure route; the grant is ended by coordinator self-removal, not by that route |
| The organisation's membership of that person is removed | D-086 ends every assignment at its instant; nothing here changes |

**Considered and rejected:**

- **A `departure_requests` table and its three routes.** A queue, a status machine
  and five new notification kinds for a decision one coordinator makes in a click.
- **Two nullable columns on the assignment standing in for a pending request.**
  Cheaper, and it cannot say who asked or why a request was refused, so it is a
  state with no history.
- **Reusing `assignment_requests` with a `kind` of `join` or `leave`.** One route
  would mean two acts depending on a field, which is the overloaded contract this
  record keeps refusing.
- **Keeping the setting with self-service as its default.** The mode nobody turns
  on still has to be built, tested and drafted.
- **A notice period or an effective date on departure.** A scheduled end is a
  boundary the volunteer cannot enforce once they have left, and D-084's arithmetic
  already handles the boundary the act writes.

**Accepted consequences:**

- An organisation cannot require notice before a volunteer leaves; the coordinator
  learns of it from the notification the act writes, which lands as soon as the act
  does. That is the trade the owner chose.
- §5.4 loses a confirmed requirement. It is recorded as withdrawn rather than
  quietly dropped, and the replacement sentence is the whole of it.
- Two routes where a reader might expect one, because the actors differ; the
  assignment's `ended_by` is what tells the results apart.
- A volunteer leaving mid-shift ends eligibility at that instant, which is the
  point of ending it.

**Left open:** whether a removal ever carries a reason (§15.3.6's deferral stands
unchanged); whether either act asks for confirmation in the app, which is UI scope
by §2.3's pattern; and nothing contract-shaped.

**Resolves and amends.** It closes the departure gap that stood outside §15.12's
list — the one place §5.4 required a behaviour with no object behind it. It
supersedes §5.4's two-mode requirement, its organisation setting and its
pending-request sentence; amends §16.51 rule 3's forward reference to an approval
that no longer exists, and with it the approval-lag consequence, which cannot
arise; leaves §16.4, §16.34, §16.36, §16.37 and D-068's counts untouched; and
records itself in the §12 register.

**Amended 30 November 2026 (§16.56, D-089):** the owner has settled that a
departure notifies the project's coordinator. Rule 6 writes one
`ASSIGNMENT_ENDED` row per active grant holder at the act's instant, the type
being reused so D-068's thirteen stand; the schema, the settings and the code list
are still untouched, and the superseded consequence and worked case are amended
in place.

## 16.57 Creating a project can need a second signature

**Confirmed decision (D-090) — 30 November 2026.**

`projectCreationRequiresApproval` was the last setting the record carried without
saying what it does. §16.18 had a paragraph describing a project born `pending`,
the organisation row has had the column since §16.37 (D-070), and no table could
hold such a project: `projects` is `id`, `name`, `created_by` and `archived_at`,
and D-041's state machine has two states. §16.55 (D-088) therefore recorded
creation as act-time "today" — no pending object existed — and its left-open list
named the question. The owner's answer is a request object rather than a project
state: a project nobody has approved does not exist yet, so what waits is the
intention to create one.

**The decision in one line: with the setting on, a member without the
administrator role creates a project by filing a request an administrator
approves, the project is written only on approval, and `projects` gains no
state.**

**Rules.**

1. **The setting is act-time on the direct route and a submission policy for the
   queue.** D-088 rule 1 requires every setting to say which kind it is, and this
   one is both by nature, in the way that rule anticipated: it is read when
   `POST /v1/projects` is attempted, which is the act, and it decides how a
   creation *request* is handled when it arrives, which is the submission. D-088
   rule 6 wrote the second half in advance — "if a pending creation request is
   ever introduced, it is a submission and rules 2–4 apply to it". So an
   administrator's direct creation is judged at the instant it is attempted, a
   request is judged by the policy in force when the server accepted it, and
   turning the setting off neither approves, rejects nor cancels a pending
   request (D-088 rule 3): the queue stays decidable and the requester may still
   withdraw. The routes are symmetric: with the setting on, `POST /v1/projects`
   refuses a non-administrator and the request route is open; with it off, the
   request route refuses as `403 FORBIDDEN` with `details.setting`, because
   creation is direct and a queue nobody needs is not written.

2. **Two ways to create, and a project comes out of exactly one of them.**
   `POST /v1/projects` with `{ "name": … }` is the direct route. With the setting
   off any active member may call it: `201`, `Location`, and the creator granted
   as the project's first coordinator in the same transaction unless the creator
   is an administrator (§4.1, D-051). With the setting on it answers `403
   FORBIDDEN` to a member without the administrator role, in the shape §16.32
   rule 8 already uses for a setting's refusal, and the message names the request
   route:

   ```json
   {
     "error": {
       "code": "FORBIDDEN",
       "message": "Creating a project needs an administrator's approval in this organisation. File a project-creation request.",
       "details": { "setting": "projectCreationRequiresApproval" },
       "requestId": "0193a0f4-6b1e-7c2d-8f3a-5d9e7b1c4a63"
     }
   }
   ```

   An administrator is never refused and never queued: the project is born
   `active` with no grant, because §15.3.2 keeps administrators out of coordinator
   lists and their authority needs none.

3. **The request is an object with its own routes.** `POST
   /v1/project-creation-requests` takes `{ "name": … }` from an active member and
   answers `201` with `Location`: status `pending`, `requestedBy` the caller, and
   an id minted by the client (D-049), so a double tap or a replayed offline
   queue is a replay rather than a second request (D-055 rule 4). An
   administrator calling it is `403 FORBIDDEN` — they create directly — and a
   caller whose membership is not active is refused by the ordinary membership
   check. The read shape is `{ id, name, status, requestedBy, requestedAt,
   decidedAt, decidedBy, projectId }`, and `GET /v1/project-creation-requests`
   lists it in §16.21's envelope, ordered `requestedAt` then `id`, both
   descending, filtered by `status`: an administrator sees every request and a
   member sees their own, which is §16.34 rule 5's predicate applied to this
   entity.

4. **Approval creates the project, and the requester coordinates it.** `POST
   /v1/project-creation-requests/{id}/approval`, administrator only, one
   transaction: the `projects` row (`active`, `created_by` the requester, the
   name the request carries); the requester's `project_coordinators` grant with
   `granted_by` the approving administrator; the request `approved` with
   `decided_at` and `decided_by` stamped; the `PROJECT_CREATION_APPROVED`
   notification; and **two audit rows** — `approved` against
   `project_creation_request` and `created` against `project`, carrying the same
   `requestId` (D-067), because the decision and the object it produced are two
   facts and a reader searching either has to find the act. It answers `200`
   with the request's read shape, `projectId` naming the new project, which is
   thereafter an ordinary project in every rule the record has. The approver does
   not rewrite the name: renaming is the project's own edit once it exists, and
   an approval that also edited would be a second act with one audit row.

5. **Rejection ends the request and stores no reason on the row.**
   `POST /v1/project-creation-requests/{id}/rejection`, administrator only,
   optional body `{ "reason": … }`, `200` with the request. The reason is
   human-written text: it lands in the notification's `message` (D-068 rule 3)
   and the audit row's `reason`, and nowhere else — no column is added for it,
   the answer §16.53 rule 8 gives a removal's reason.

6. **Withdrawal is the requester's own act, and a decided request cannot be
   withdrawn.** `POST /v1/project-creation-requests/{id}/withdrawal`, the
   requester only, no body, `200` with the request, `withdrawn`, `decided_at`
   and `decided_by` stamped with the caller (§16.37's constraint shape). A
   second withdrawal answers `200` with the row as it stands, idempotent by
   outcome (D-086); withdrawing an `approved`, `rejected` or `cancelled` request
   is `409 INVALID_TRANSITION` with `details.from`, `details.to` and
   `details.allowedFrom`. Approval or rejection of a request that is no longer
   `pending` is the same `409`.

7. **A membership ending cancels what it leaves pending.** D-086 rule 5's
   transaction gains a fifth record: every `pending` creation request the person
   holds becomes `cancelled`, `decided_at` the act's instant and `decided_by` the
   administrator — `cancelled` rather than `withdrawn` for D-085's reason, that
   the person did not withdraw it. No notification is written, because the
   requester can no longer authenticate (D-085 rule 4).

8. **Two notifications, both to the requester, and none to administrators.**
   Approval raises `PROJECT_CREATION_APPROVED` and rejection
   `PROJECT_CREATION_REJECTED`, in the act's own transaction (D-068 rule 2), with
   the actor excluded (rule 4), `subject_id` the request's id and
   `subject_version` `0` — never null, so the uniqueness rule holds (§16.36 rule
   10). The notification read shape gains `projectCreationRequestId`, and
   `projectId` is set on an approval and null on a rejection. **A request's
   arrival notifies nobody**: the pending queue is where an administrator finds
   it, the way a pending membership is found rather than announced, and "every
   administrator" is not a roster this vocabulary names.

9. **The five statuses are the ones D-085 already fixed.** `pending`, `approved`,
   `rejected`, `withdrawn`, `cancelled` — no sixth. The engine holds what it can:
   `status IN (…)`; `(status = 'pending') = (decided_at IS NULL)`; `decided_at`
   and `decided_by` set together; `project_id` set exactly when `approved`; `name`
   non-empty, which is §16.37's `projects` rule; `requested_by` and `decided_by`
   foreign keys `RESTRICT`, so a request cannot outlive the people in it. There is
   **no uniqueness rule**: one person may hold several pending requests, each
   naming a different project, and a double tap is D-049's client-minted id
   rather than an index.

10. **No project state, no setting change, no error code, no index.** `projects`
    keeps its four columns and the state machine keeps D-041's two states plus
    archival; the setting keeps its column and its default off
    (`project_creation_requires_approval`, §16.37, D-070); every refusal reuses a
    code that already exists — `403 FORBIDDEN`, `409 INVALID_TRANSITION`, `404
    NOT_FOUND`; and no index is added, because the queue is one filtered read of
    a small table, the kind §16.36 rule 11 leaves out until it is measured.

11. **A resolved request is part of the record.** Nothing deletes it: D-072's
    window covers resolved assignment requests and no other class, and this
    decision adds none, so an approved, rejected, withdrawn or cancelled request
    lives as long as the organisation's record does. It is the only place that
    says who asked for a project nobody approved.

**Worked cases.**

| Case | Result |
|---|---|
| Maya files a creation request while the setting is on | `201` with a `pending` request; no project exists, so there is nothing to assign, schedule against or report on, and no administrator's inbox changes |
| Nadia approves it | The project is written `active`; Maya holds a grant on it with `granted_by` Nadia; she receives one `PROJECT_CREATION_APPROVED`; the trail holds `approved` on the request and `created` on the project under one `requestId` |
| Nadia rejects it with a reason | No project is ever written; Maya receives one `PROJECT_CREATION_REJECTED` carrying the reason, and the trail holds `rejected` with it |
| Maya withdraws it, then calls withdrawal again | The first answers `200` with `withdrawn`; the second `200` with the same row and no write |
| Two administrators approve one request at once | One writes; the other finds it no longer `pending` and gets `409 INVALID_TRANSITION` |
| Nadia turns the setting off with Maya's request pending | The request stays pending and is still decidable; the next `POST /v1/projects` from a volunteer creates directly (D-088 rule 3) |
| Maya's membership is removed with her request pending | D-086's transaction cancels it, `decided_by` the administrator; she receives nothing, because she can no longer sign in |
| An administrator files a creation request | `403 FORBIDDEN`: an administrator creates directly, with no grant and no queue |
| A volunteer calls `POST /v1/projects` while the setting is on | `403 FORBIDDEN` with `details.setting`, and the message names the request route |
| An administrator creates a project while the setting is on | Born `active` with no coordinator grant; no request is written |
| A volunteer files a creation request while the setting is off | `403 FORBIDDEN` naming the setting: creation is direct in this organisation |

**Considered and rejected:**

- **A `pending` row in `projects` — the option §16.18's paragraph described.** It
  needs a state column the table has never carried, every project read learns a
  third state, every assignment and entry rule gains a clause for a project that
  exists but may not be used, and the client renders an object whose only purpose
  is to wait. A request table says the same thing without teaching every other
  rule about a half-project.
- **Making the setting only restrict creation to administrators.** No queue to
  design, but then the setting says what the role already says, and an
  organisation cannot let its volunteers propose a project at all.
- **Withdrawing the setting.** A second signature before a project exists is
  exactly what an organisation preparing for a funder's audit asks for, and it is
  the only thing the setting does.
- **`202 Accepted` from `POST /v1/projects` when approval is required.** One route
  would answer with a project or with a request depending on a setting, which is
  the overloaded payload D-055's "every mutation returns the changed resource in
  its read shape" cannot describe.
- **Notifying every administrator when a request arrives.** It needs a third type,
  and the recipient set would be the instance rather than a roster; a pending
  membership is not announced either, and D-068's mailbox is a list of things
  done to you.
- **Reusing `assignment_requests` with a kind of `create`.** A request about an
  object that does not exist is not a request about one that does; the two would
  share a table and nothing else.
- **Auto-approving pending requests when the setting goes off.** D-088 rule 3
  already refuses that for every queue, and it would let a settings change create
  projects nobody decided.

**Accepted consequences:**

- A volunteer's project waits on an administrator's attention with no badge
  counting it: `GET /v1/me/counts` returns three integers (D-076) and a fourth
  counter is a decision of its own. **Amended 30 November 2026 (§16.58,
  D-091):** the administrator's queue now has a badge —
  `pendingProjectCreationRequests`, present while the setting is on — so the
  wait is no longer uncounted where it can be acted on; the requester's own wait
  still has no number.
- The grant's `granted_by` is the approving administrator, not the requester, so
  "who made this person a coordinator?" answers with the person who said yes,
  while the request row carries who asked.
- One approval writes two audit rows, so the project's `created` row and the
  request's `approved` row are both findable, and the shared `requestId` joins
  them.
- An organisation that never turns the setting on never writes a request, and one
  that turns it off keeps a queue it must drain by decision or withdrawal.
- §16.18 loses its pending-project paragraph. The requirement it recorded is kept
  and moved onto an object that can hold it.

**Left open:** ~~whether the pending queue earns a count in `GET /v1/me/counts` —
a fourth counter, which D-076 reserved as a decision of its own~~ — **resolved
30 November 2026 (§16.58, D-091):** the administrator's queue is counted as
`pendingProjectCreationRequests` while the setting is on and the key is absent
when it is off; whether a
creation request may name its first activities, which today it cannot, because a
project has a name and activities are added once it exists; and nothing else
contract-shaped.

**Resolves and amends.** It settles the question §16.55's left-open list named
and spends the condition D-088 rule 6 wrote, so the setting has an object behind
it. It supersedes §16.18's "Project-creation approval" paragraph and the
accepted-cost bullet that read "Creation approval adds a project state" — the
project keeps its two states; amends §16.53 rule 5 with the fifth record; adds
`project_creation_request` as D-067's ninth entity type (§16.34 rule 2, §16.37);
adds two types to §16.35 rule 3's vocabulary, so D-068's count moves from eleven
to thirteen, and one member to the notification read shape; adds a table to
§16.37 and no index to §16.36; and records itself in the §12 register. It adds no
setting, no status beyond the five, and no error code — §16.34's twenty actions and §16.36's inventory stand.

------------------------------------------------------------------------

## 16.58 The queue nobody announces earns a badge: a fourth counter, administrator-only

**Confirmed decision (D-091) — 30 November 2026.**

§16.43 closed the counting work with three integers and reserved the next one
for a decision of its own: "a fourth key, a per-project count, or a count on a
resource is a contract change recorded in §16, not a field a screen adds."
§16.57 then created a queue whose only surface is a list. D-090 rule 8 refused
to notify administrators when a request arrives — "every administrator" is not a
roster the vocabulary names, and the mailbox is a list of things done to you —
and its accepted consequences said the rest out loud: *"A volunteer's project
waits on an administrator's attention with no badge counting it."*

**The case this protects.** An administrator opens the app on a Monday and the
notifications list is empty, by design: nothing announced the request a colleague
filed on Friday. No tab is badged for it, because no count of it exists. The only
way to learn that somebody is waiting for a signature is to remember that
`GET /v1/project-creation-requests?status=pending` exists and to open it — a
screen with no entry point, over a route younger than any habit the administrator
has yet formed. §16.43 built the instrument for exactly this case: one number
over a list the caller might not have opened. This is the queue that most needs
it, and the one D-090 promised it to.

**Decision in one line: `GET /v1/me/counts` gains a fourth key,
`pendingProjectCreationRequests`, present only for an administrator and only
while `projectCreationRequiresApproval` is on, counting every pending request in
the organisation — the same predicate as the list it summarises — in the same
single statement, adding no index.**

**The rules.**

1. **The key, and whose queue it is.** `pendingProjectCreationRequests` is an
   integer in an administrator's body and in nobody else's. Its predicate is
   `status = 'pending'` over the organisation's `project_creation_requests`,
   which is exactly what `GET /v1/project-creation-requests?status=pending`
   returns to that caller (§16.57 rule 3): an administrator sees every request,
   so the count and the list above it are the same set by construction. It is
   **not** the requester's own outgoing count — D-076's accepted cost ("they
   know what they asked for") stands, and that is the other question D-076 left
   open, not this one.

2. **Presence means the queue exists, and the setting is part of whether it
   exists.** §16.43 rule 3 reads an absent key as "there is no such queue for
   you". This key needs one more cause than a role:

   - setting **on** — the key is present for an administrator, `0` included:
     the queue exists, and this is its size;
   - setting **off** — the key is **absent** for everyone, administrators
     included, because the list route itself answers `403 FORBIDDEN` (§16.57
     rule 1). There is no queue to open, so there is no queue to count.

   A client's branch does not change: a key present means a screen exists and
   can be badged, absent means it does not. The client that would draw a
   "Project requests" tab learns the setting from the key's presence and never
   fetches it to decide. What is new is that this key's absence has two causes —
   no authority, or no configuration — which is why it is written here rather
   than left to be inferred.

3. **"Awaiting the caller" is exact, not a scope query.** Every pending row is
   somebody else's: `POST /v1/project-creation-requests` refuses an
   administrator as `403 FORBIDDEN` (§16.57 rule 3) because they create
   directly, so an administrator can never hold a request of their own. The
   count needs no `requested_by <>` caller clause, no project scope and no join:
   it is the one queue counter in the route that counts every row of its
   predicate and means it.

4. **One statement, one snapshot, and a body that grows by one.** The key is a
   fourth scalar subquery in §16.43 rule 4's single SQL statement, so all four
   figures are still as of one instant without a transaction wrapper. Nothing is
   stored: no counter table, no `changeSeq` entry, no audit row, no
   notification, no `ETag`. An administrator's body carries four keys and a
   volunteer's two or three:

```json
{
  "unreadNotifications": 3,
  "pendingApprovals": 12,
  "pendingAssignmentRequests": 2,
  "pendingProjectCreationRequests": 1,
  "computedAt": "2026-11-30T09:02:11Z"
}
```

5. **No index, and the cheapest of the four.** D-090 left
   `project_creation_requests` unindexed on purpose — "the table is read by one
   filtered list" (§16.37) — and this count reads that same list. A
   `status = 'pending'` filter over a table that gains a row only when somebody
   asks to create a project, in an organisation that creates projects rarely, is
   the smallest scan in the route. §16.37's inventory stays at **eight
   performance indexes and seven uniqueness rules**, and this decision adds
   neither. The two queue counters run on §16.36 rule 11's accepted scan over
   the busiest tables; this one does not even need that argument, though the
   rule that admits an index by measurement is unchanged — if the table ever
   grows past rule 11's mark, a partial index on the pending rows is a later
   decision's to admit.

6. **Staleness is the same staleness, and a count still never gates an act.**
   `computedAt` remains the freshness story, and nothing promises that a request
   filed a second ago is in the badge. A stale `0` cannot refuse an approval and
   a stale `1` cannot grant one: approval and rejection validate the request's
   own status and answer `409 INVALID_TRANSITION` once it has moved (§16.57
   rule 6).

7. **Nothing else moves.** No count on the request list, on a project or on a
   resource; no notification type, audit action, entity type, error code,
   setting, route, table, column or index. The key is a member of an existing
   body, which is exactly what §16.43 rule 7 asked a fourth counter to be:
   decided in §16, not added by a screen.

**What a caller sees.** The absence rules compose, so the table is the readable
form of rules 1–3.

| Caller | Setting | Keys present | `pendingProjectCreationRequests` |
|---|---|---|---|
| volunteer | off | `unreadNotifications`, `pendingAssignmentRequests` | absent |
| volunteer holding two requests | on | `unreadNotifications`, `pendingAssignmentRequests` | absent — their own outgoing requests are not a worklist |
| administrator, nothing pending | on | all four | `0` |
| administrator, three pending | on | all four | `3` |
| administrator with one pending and no approval scope | on | `unreadNotifications`, `pendingProjectCreationRequests` | `1` |
| administrator | off | `unreadNotifications`, `pendingApprovals` | absent, though the pending rows still exist |
| administrator across a settings change | off | as above | the key disappears and the list route answers `403`; the rows are untouched and decidable again if the setting returns (D-088 rule 3) |
| the requester, after an approval | on | their own two or three | absent — the answer arrives as a notification, not a badge |

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **A fourth key, administrator-only, absent while the setting is off (recommended)** | The one queue whose only surface is a list gains a number on the screen the app already polls; the cheapest count in the route adds no index; presence follows §16.43 rule 3 unchanged, with the setting off as the same "no such queue" | Present or absent now depends on a setting as well as a role — a first for this route — and an administrator's poll pays a fourth subquery |
| The same key present with the setting off, counting `0` | Presence stays a pure role test, so nothing has two causes | A number that can never move over a list route answering `403`: a badge for a queue the caller cannot open, which is what absence exists to prevent |
| One caller-scoped key for everyone — an administrator sees all pending, a member sees their own | One key, one predicate, mirroring the list's own scope exactly | It counts something other than "someone must act on this", so a volunteer's `1` is a status line rather than a badge; and it answers D-076's other reserved question by accident |
| Two keys, one for each audience | Each side gets what it wants | Two keys and two predicates kept in step with one list, and the route stops being a fixed small set of integers |
| Fold it into `pendingApprovals` | No new key | Entries and requests in one number, and `pendingApprovals` stops equalling the approval queue it summarises — the failure §16.43 rule 2 exists to prevent |
| Leave it uncounted, as D-090 accepted | Nothing to change | The queue stays unannounced *and* unbadged: an administrator who knows the setting is on still has no way to be told a request exists, which is the cost D-090 named rather than a design goal |

**Accepted consequences.**

- **Presence has two causes.** This key's absence can mean "not an administrator"
  or "the setting is off", so a client or an engineer debugging an empty body
  must know which — the presence still answers the rendering question, so the
  screen's branch stays one line.
- **A fourth aggregate on an administrator's poll.** The cheapest of the four,
  but it is a fourth: a poller pays four subqueries where §16.43's route paid
  three.
- **The requester is still uncounted.** A volunteer cannot see that their own
  request is still waiting; the notification on the decision is the only signal,
  and the wait itself has no number. That is D-076's accepted cost, kept.
- **A badge can outlive its queue.** An administrator who leaves the app open
  across a settings change polls a key that has gone; the next poll returns a
  body without it, and nothing reconciles the two.
- **One more shape to document.** The route's body is now two shapes by role,
  four keys at the widest, and every screen that reads it reads a body whose
  size depends on who is asking.

**Left open:** whether the requester's own pending creation requests ever earn a
key — the other counter D-076 reserved, still undecided and deliberately not this
one; whether **pending memberships** follow the same argument, since a membership
waiting on an administrator is the other queue nobody announces and is found on
the users list rather than counted (§16.46) — a fifth counter, and by §16.43
rule 7 a decision of its own; whether per-project counts ever appear; whether
push ever moves a badge without a fetch (D-068 rejected push for the MVP); and
nothing else contract-shaped.

**Resolves and amends.** It spends the fourth counter §16.43 rule 7 reserved and
answers the first item of that section's left-open list, so the queue D-090
created is findable without a notification and without an administrator
remembering a route. It amends §16.43 rule 2 (a fourth row in the counter
table), rule 3 (the presence condition and a body with four keys), rule 4 (the
subqueries are four for an administrator), rule 5 (a fourth bullet, and the
inventory's count corrected to eight, where §16.51, D-084 had already added the
eighth), rule 7 (the reservation spent), its considered-and-rejected list and
accepted costs, and its "Resolves and amends" paragraph; amends §16.57's
accepted consequences and its left-open item; appends a sentence to §16.37's
D-090 amendment note, because the count reads that same filtered list; amends
§15.12 item 2's resolution note; and records itself in the §12 register. It adds
no route, setting, table, column, index, error code, audit action, entity type or
notification type — §16.36's inventory, §16.34's nine and §16.35's thirteen are
untouched.

## 16.59 The last coordinator cannot be removed: one count, and a refusal

**Confirmed decision (D-092) — 30 November 2026.**

§15.3.1 has said since 18 November 2026 that removing the last coordinator of an
active project "requires confirmation", and its own note admitted the gap: how
the server validates that confirmation — "whether it counts the project's active
grants, takes a flag, or refuses and names the state" — was not recorded, and no
error code was registered. A confirmation is a question a client asks; a contract
needs the answer a server gives. This section fixes it as the smallest of the
three: the server counts, and when the count is nothing it refuses.

**Decision in one line: ending a coordinator grant is refused with
`409 LAST_COORDINATOR` when the project holds no other active grant besides the
one being ended.**

**The rules.**

1. **The predicate.** The guard is one count over `project_coordinators`:

   ```sql
   SELECT count(*) FROM project_coordinators
   WHERE project_id = $1 AND ended_at IS NULL AND id <> $2
   ```

   Zero refuses; one or more lets the grant end as §16.18 defines. The count
   reads `ended_at IS NULL`, the same meaning of "active" as every other
   coordinator check, so there is no second definition of the word.

2. **No flag, and no client's word for it.** There is no `confirm` field, no
   acknowledgement header and no request body. The client may still warn before
   sending — §15.3.1's interface warning is unchanged — but the answer comes
   from the database at the act's instant. A client that never warned, or one
   that lies, gets the same refusal as one that did.

3. **The count and the write are one transaction.** The project's active grants
   are read `FOR UPDATE` and the grant is ended in the same transaction, so two
   coordinators removing themselves at once cannot each see the other and both
   leave: the first counts one and ends its grant, the second waits, counts zero
   and is refused. A guard read outside the write's transaction is a guard two
   requests can pass together.

4. **It binds every caller, the coordinator included.** The subject is the
   project's coverage, not the actor's authority: a coordinator ending their own
   grant, a second coordinator ending it, and an administrator ending it all
   pass through the same count. An administrator has no exemption, because the
   role confers no grant (§16.18) and the thing protected is a coordinator
   remaining, not the actor's permission. A project is emptied deliberately by
   granting its replacement first, then ending the old grant.

5. **The refusal.** `409 LAST_COORDINATOR` in D-039's envelope (§16.4), with no
   `details` object: the caller knows the grant and the project it addressed, and
   nothing else is needed to act on it. Nothing is written — no `ended_at`, no
   audit row, no notification — because a refused act is not a write (§16.34).
   It carries the ordinary `X-Request-Id`.

6. **A project without a coordinator is still possible, and the warning still
   matters.** This guard is one route's. An administrator's own project creation
   carries no grant (D-090), a membership ending ends every grant the person
   held in the same transaction (§16.53, D-086), and erasure does the same. So
   §15.3.1's advisory warning stays exactly as it is: the guard stops the last
   coordinator from being *lifted*, not the state from arising. Nor does it
   reach archival, which keeps grants precisely so a project can be restored
   (§16.9).

7. **Nothing else moves.** No route, table, column, index, setting, notification
   type, audit action or entity type. The count runs on the partial unique index
   `(project_id, user_id) WHERE ended_at IS NULL` that D-051 already requires, so
   §16.36's inventory stays at **eight performance indexes and seven uniqueness
   rules**. One error code joins §16.4's register.

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **Count and refuse (recommended)** | The server's answer needs nothing from the client; one indexed count; a project cannot be deliberately left uncoordinated | An organisation that genuinely wants a project without coordinators must end a membership instead, and an administrator cannot end the last grant either |
| Keep the confirmation alone | Nothing new to build or register | The guard is the client's word, and a buggy or hostile client empties the project; the record also never said what "confirmed" means |
| Confirmation plus a count, as a flag | A client can warn with the server's own answer in hand | The server already knows the count; a flag can only agree or disagree with it, and the disagreement is either an error or a hole |
| `?force=true` for an administrator | An escape hatch for a real corner | A query parameter that turns off the only guard on the state; the replacement-first path is the same act with one more grant and no exception |
| A generic `409 CONFLICT` | No new code | The client cannot tell "someone else changed this" from "this project would be left without a coordinator", which is D-039's case for stable codes |
| A `coordinator_count` column on `projects` | A read without a query | A denormalised number to keep in step with every grant, wrong at exactly the instant the guard runs |

**Accepted consequences.**

- **Leaving needs a successor first.** A volunteer who coordinates alone cannot
  end their own grant; a replacement must be granted first, by them or by an
  administrator, and the app can say so before the request is sent.
- **An administrator cannot end the last grant either.** To leave a project with
  nobody coordinating, the person's membership must be removed, which ends their
  assignments with it (§16.53) — a heavier act for a lighter outcome, and an
  honest one: it says what it does.
- **One count per grant removal.** It is covered by an index the record already
  keeps, so it is not a performance decision, but it is a read on a write path.
- **Two refusals now read alike.** `LAST_ADMINISTRATOR` guards the instance and
  `LAST_COORDINATOR` one project; a client that shows both must say which.

**Resolves and amends.** It closes §15.3.1's left-open note and replaces its two
confirmation bullets with the refusal; amends §16.18's grants bullet and the
sentence in its rejected alternatives that called the confirmation the thing a
single `coordinator_id` column would make meaningless; adds `LAST_COORDINATOR` to
§16.4's `409` row; and records itself in the §12 register. It adds no route,
table, column, index, setting, notification type, audit action or entity type —
§16.36's inventory, §16.34's twenty actions and §16.35's thirteen types are
untouched.

## 16.60 A role change is one act on one column, guarded by the administrator count

**Confirmed decision (D-093) — 23 December 2026.**

§16.18 has said since 23 November 2026 that promotion and demotion are
administrator operations, that a role change takes effect on the next request,
and that the last administrator cannot be demoted or removed. §16.53 extended
that guard to demotion and named the count behind it. §16.44 sends the operator
to "the membership route (§16.18)" and "§16.18's promotion route" for a second
administrator. §16.18 itself names no path, method, body or audit row. Roles are
two, `volunteer` and `administrator`, and coordination is a grant rather than a
role (D-051), so the only role change is between those two. This section fixes
the act.

**Decision in one line: `POST /v1/memberships/{id}/role`, administrator only,
with `{ "role": "volunteer" | "administrator" }`, answers `200` with the
membership after changing one column, and refuses `409 LAST_ADMINISTRATOR` when
a demotion would leave no active administrator.**

**The rules.**

1. **Route, authority and body.** `POST /v1/memberships/{id}/role`,
   administrator only, with a body of `{ "role": "administrator" }` or
   `{ "role": "volunteer" }`; a missing or other value is
   `400 VALIDATION_FAILED`. A coordinator's grant gives authority over one
   project's assignments, never over a person's membership, so a
   non-administrator gets `403 FORBIDDEN`. An unknown id and an id outside the
   caller's scope are both `404 NOT_FOUND` (§16.4). The answer is `200` with
   the membership's read shape.

2. **One row, one column.** The act writes `role` on the person's existing
   active membership row. It creates no new row, keeps `id` and `joined_at`,
   and leaves `status` at `active`. Removal ends the membership with `removed`
   and a rejoin inserts a new row (§16.53, §16.48); a role change is neither,
   so the person's record stays one continuous membership.

3. **Active memberships only.** A `pending` membership is approved with
   `PATCH /v1/memberships/{id}` and `{ "status": "active" }` (§16.46 rule 7);
   a `removed` person rejoins with `POST /v1/memberships` (§16.48 rule 6); and
   `inactive` has no route (§16.53). Any other status answers
   `409 INVALID_TRANSITION`. The approval route keeps its one meaning.

4. **An unchanged role is a no-op.** A request naming the role the membership
   already holds changes nothing: it answers `200` with the membership and
   writes no audit row, because a replay adds no row (§16.34 rule 7) and a
   state-setting act is idempotent by outcome (§16.22).

5. **`409 LAST_ADMINISTRATOR` when a demotion would leave none.** A move from
   `administrator` to `volunteer` counts active administrators inside the
   transaction; when the count is one, the act refuses with
   `409 LAST_ADMINISTRATOR` and writes nothing. The count covers an
   administrator acting on themselves as well as on someone else (§16.53 rule
   4), and the count and the write share one transaction, read `FOR UPDATE`, on
   the same rule as §16.59. A promotion is never refused by this count.

6. **Authority changes on the next request; sessions are untouched.** No
   session is stamped, deleted or reissued. Authorization is read from the
   database on every request (§16.23 rule 3), so a promotion gives
   administrator authority on the next call and a demotion removes it on the
   next call. A demoted person keeps their sessions and continues as a
   volunteer.

7. **What does not move.** Coordinator grants belong to the active membership,
   not to the role: a promoted administrator gains no grant and appears in no
   coordinator list (§16.18), and a demoted administrator keeps the grants
   they already held, because a role change ends no membership. Assignments,
   time entries, pending requests, notifications and `joined_at` are
   untouched. No notification is written: D-068 has no membership type and the
   audit row is the record, as it is for removal (§16.53 rule 7).

8. **One audit row: `updated`, `entityType: "user"`.** The administrator is
   the actor, the person is the entity, `changes` holds
   `{ "role": { "before": …, "after": … } }`, and the row carries the
   request's own `requestId`. Removal already files against `user` (§16.53
   rule 8). No new action, entity type or notification type is added.

**Considered and rejected.**

| Option | What it buys | What it costs |
|---|---|---|
| **Dedicated `POST /v1/memberships/{id}/role` (recommended)** | One path with one meaning; the body names the destination role; sits with the other act routes (`/removal`, `/approval`, `/rejection`) | One more membership path |
| `PATCH /v1/memberships/{id}` with `{ "role": … }` | No new path | One path with two meanings and two preconditions — pending approval and active role change — which is the objection §16.53 already made to a widened `DELETE` |
| Two routes, `/promotion` and `/demotion` | Each name says its direction | Twin routes for one column write; the caller must know the current role before choosing a path, which races a concurrent change; §16.44 treats it as one route |
| Change the role through `POST /v1/memberships` | No new route | That route creates a membership for a person with none and answers `409 ALREADY_A_MEMBER` for a live one; create and update would share a verb and disagree on idempotency |
| A `coordinator` role, or promotion inferred from a grant | — | Contradicts D-051: coordination is a grant, and no role is inferred from work (§16.18) |
| A new `role_changed` action or `membership` entity type | A filter of its own in the audit log | A new action is a decision and a contract change (§16.34 rule 8); `updated` against `user` records the field change as removal already does |

**Accepted consequences.**

- **The next request is where the change shows.** A promoted or demoted person
  learns it from what the API allows, not from a notification; no membership
  notification type exists (§16.53 rule 7).
- **Two administrators cannot demote each other down to none.** One call
  succeeds and the other is refused `409 LAST_ADMINISTRATOR`, because the count
  runs in the write's transaction.
- **Role and grant stay separate.** An administrator still needs a grant to
  coordinate a project, and a demoted administrator who holds one remains its
  coordinator.
- **A last-administrator self-demotion is the same refusal as removal.** Both
  answer `409 LAST_ADMINISTRATOR`; a client that offers both acts needs one
  handler for the code.

**Resolves and amends.** It fills the target of §16.44's references to "the
membership route (§16.18)" and "§16.18's promotion route", and gives §16.18's
promotion and demotion bullet and §16.53 rule 4's demotion guard their wire
act. It adds no error code — `409 LAST_ADMINISTRATOR` and
`409 INVALID_TRANSITION` are already in §16.4's table — and no table, column,
index, setting, notification type, audit action or entity type. It records
itself in the §12 register; §16.18 and §16.44 themselves are unchanged.

------------------------------------------------------------------------
# 17. Decision backlog: gaps not yet raised

**Status:** planning register, 22 November 2026. Not decisions.

These nineteen gaps were found by reviewing the record against what an API contract and an implementation will actually need. They are not listed in §13 or §15.12. None had been decided when this table was written; B16–B19 were surfaced while taking up B1 and left open with it, and the rows below record what each has since become — settled, deferred by scope, or still open (B17, B18). They are recorded here so they are not discovered later, during build, when the cost is a schema migration or a breaking change. **B20 was added on 28 November 2026**, not by that review but out of §16.7's import half; it was the one item here that blocked contract drafting, and it was resolved the same day (§16.42, D-075).

Backlog items carry **B** identifiers, not **D** identifiers, because nothing was decided when they were written. When one is taken up it becomes a numbered decision in §16 and the row records the decision ID and section. Rows are never deleted: a closed item stays, marked resolved, so the backlog also shows what was nearly missed.

**Reading the flag.** *Contract* — the API contract cannot be written consistently without it, because it fixes a field type, route shape, enum or validation rule other parts depend on. *Feature* — contract-blocking only if that feature ships in the MVP. *Launch* — does not shape the contract, but must be settled before real data exists. *Implementation* — internal choice with no contract surface.

| ID | Gap | Flag | Why it matters |
|---|---|---|---|
| **B1** | Time and duration model: storage precision, rounding, minimum and maximum length, breaks, entries spanning midnight, daylight-saving handling, which time zone interprets local times | **Contract** | **Resolved — D-046 (§16.13).** Decides column types, validation, ordering derived in D-038, date filters in §15.8 and every total |
| **B2** | Definition of an overlap: same volunteer across all projects or one, tolerance in minutes, blocking or advisory | **Contract** | **Resolved — D-047 (§16.14).** Entry validation, conflict fields and approval rules all reference it; §15.12 item 21 assumes it |
| **B3** | Timer semantics: one running timer or several, timer spanning midnight, server-authoritative start, clock skew, idle timeout, start/stop payloads | **Contract** — deferred | **Deferred — not decided (D-048, §16.15).** The MVP has no server timer, so no timer route, constraint or payload needs specifying; this row re-opens if that feature returns in a later release |
| **B4** | Concurrency and idempotency for mutations: client-generated ids on create, timer start/stop (only if server timers return, D-048) and archival; optimistic concurrency by version or `updatedAt` | **Contract** | **Resolved — D-049 (§16.16).** A client-generated UUID per record plus an integer `version`; no `Idempotency-Key`; state-setting operations idempotent by outcome. Offline replay (§15.12 item 30) depends on it |
| **B5** | Organisation model: single organisation per deployment or multi-tenant; can one volunteer belong to several; what organisation-level settings attach to | **Contract** | **Resolved — D-050 (§16.17).** The deployment is the tenant: each organisation runs its own instance, identity is scoped to it, and no organisation identifier appears in the API. One organisation row carries the time zone, approval policy and membership setting; no `organisation_id` columns |
| **B6** | Role and permission matrix: roles as membership attributes, whether admin/coordinator/volunteer overlap, who may read whose hours, who reads the audit trail | **Contract** | **Resolved — D-051 (§16.18).** Two membership roles, `volunteer` and `administrator`, with coordination held as `project_coordinators` rows (`granted_by`, `granted_at`, `ended_at`). Effective permission is the role union an active grant on the project; nobody approves their own entries; project-less entries are administrator-only; a non-administrator who creates a project becomes its first coordinator. **Amended 26 November 2026 (D-065, §16.32):** editing or deleting another member's entry is coordinator authority only while the organisation's `coordinatorsMayEditOrDeleteEntries` setting is on, an administrator always has it, its scope is the entry's project rather than the author's current assignment, and it is published per project as `canChangeOthersEntries`, which answers about other members' entries and never about the caller's own. The setting defaults off (D-070, §16.37) |
| **B7** | Retention and erasure: member offboarding, organisation deletion, personal-data export and erasure versus audit retention, archived-project lifetime | **Launch** | **Resolved — D-052 (§16.19).** The record is retained, the person is anonymised: entries and grants are never deleted on erasure, the user row is anonymised in place, archived projects never expire, `GET /v1/me/export` is self-service, and there is no organisation-purge endpoint. Reviewed 28 November 2026 (§16.38, D-071): erasure stays as one administrator act, with the tombstone, the address sentinel and the limits on what it protects now fixed. Retention set 28 November 2026 (§16.39, D-072): the record and the trail are never deleted, sessions go 30 days after they end, notifications a month after reading or at the organisation's mailbox window, and two classes — that window and resolved requests — are the organisation's to set |
| **B8** | List contract for every other collection: notifications, assignment requests, users, audit log — same `items`/`nextCursor`/`pageSize` shape, their filters and sorts | **Contract** | **Resolved — D-054 (§16.21).** Every collection uses the D-040 envelope with one fixed total order each, cursors bound to their collection and filter set (`CURSOR_QUERY_MISMATCH` otherwise), no `total` in any list body, and prefix-only `q` on users |
| **B9** | Reporting and totals: which statuses count as hours, period boundaries and week start, reports as endpoints or client aggregation | **Feature** | **Resolved — D-066 (§16.33).** `approved` and `not_required` count; `pending`, `rejected` and deleted entries do not; totals are summed at read time from `workDate` in the organisation's time zone, weeks start on Sunday, and one grouped report route returns `seconds` and `entryCount` per row |
| **B10** | Notification transport: in-app only or also email; delivery on timer stop, request cancellation and restore; read/unread and bulk mark-read semantics | **Feature** | §15.3.8 fixes who hears about what, not how it travels. §16.29 (D-062) records that an advisory conflict raises no notification, so this list has one fewer entry, and §16.31 (D-064) keeps notifications out of the change feed. **Resolved — D-068 (§16.35).** In-app only, with rows written in the act's own transaction, one per recipient and none for the actor's own act. Thirteen fixed types and an explicit raises-nothing list; unread is `readAt`; marking read is one bulk call answering `{"updated": n}` with no rows; deleting is a hard `204` of the caller's own row; there is no administrator access; read state is neither audited nor in the change feed. **Amended 30 November 2026 (§16.57, D-090):** two project-creation decision types join the vocabulary, bringing it to thirteen. Retention settled 28 November 2026 (§16.39, D-072), and the sweep that enforces it decided 28 November 2026 (§16.40, D-073) |
| **B11** | Audit trail contract: what is recorded, who may read it, immutability, how it is exposed | **Feature** | **Resolved — D-067 (§16.34).** One insert-only row per accepted write, written in the write's own transaction and never purged: actor, entity, action, `requestId`, an optional `reason` and the fields that moved with their before and after. Actors survive anonymisation and the erasure is itself a row; read scope mirrors the entity's; one filtered `GET /v1/audit-log` orders `at` then `id`; reads, refusals and replays leave no row |
| **B12** | Mutation response shapes: whether writes return the updated resource, and whether archival returns counts of what it affected | **Contract** | **Resolved — D-055 (§16.22).** Every mutation returns the changed resource in its read shape; creates are `201` + `Location`, replays `200` + `Idempotency-Replay` (by client id or by the uniqueness constraint), `409` keeps D-049's `current` copy, no mutation returns counts, and archival's impact comes from a confirmation read. Deletion is the only `204` |
| **B13** | Rate limits, payload caps and `requestId` propagation: limits, `details.errors` array caps, where the request ID originates and how it reaches logs | **Contract** | **Resolved — D-053 (§16.20).** Every response carries a server-minted UUIDv7 `X-Request-Id`; an inbound id is never adopted; an optional `X-Client-Request-Id` is logged and echoed only; token buckets of 300/min (burst 60) per user and 60/min (burst 10) per address; a 1 MiB body cap with `413`; `details.errors` capped at 100 with `truncated` |
| **B14** | Session model: token lifetime, refresh, revocation, MFA, lockout, CSRF for cookie sessions, CORS for a browser client | **Contract** | **Resolved — D-056 (§16.23).** Bearer tokens on every business route and no cookie, because the MVP has no browser client; a 30-minute access token, a single-use rotating refresh token with a 120-second replay grace, a 90-day idle and a 180-day absolute limit, and `sid` checked on every request so a revocation lands on the next call. Sessions are listed and ended from the phone, every authentication failure is the same `401 UNAUTHENTICATED`, and MFA is deferred. **Amended 28 November 2026 (D-078, §16.45):** the credential is an administrator-issued enrollment grant redeemed once per device, which replaces the sign-in route; the idle limit becomes 180 days and the absolute limit 400. **Amended 28 November 2026 (D-079, §16.46):** self-registration returns behind a join ticket; the registration mints a session scoped to a `pending` membership, so §3.2's requirement holds as a status rather than as a route check, and the API gains two unauthenticated routes. **Amended 28 November 2026 (D-080, §16.47):** a sign-in ticket adds two more, and a member's route back in is a request an administrator approves, not a registration |
| **B15** | Database engine, migrations and index strategy, including the composite index D-038's keyset ordering requires and the `change_seq` index §16.31's feed needs | **Implementation** | §15.12 item 28 named the schema; the operational half was unlisted. **Resolved — D-069 (§16.36).** PostgreSQL; one stored `local_anchor` instead of a derived date and time, so the order, the date filter and the cursor read one value; add-fill-remove migrations with a version guard, a boot-time advisory lock and a rehearsed restore; eight performance indexes plus seven uniqueness rules, two of the indexes added by §16.40 and the eighth by §16.51, the fifth rule by §16.45, the sixth by §16.46 and the seventh by §16.47; and an install epoch in every cursor so a restore forces a re-sync; the per-table constraints are recorded in §16.37 (D-070) |
| **B16** | Backdating window: how far in the past an entry may be dated or submitted | **Contract** | **Resolved — D-057 (§16.24).** No maximum age and no submission deadline: the work date must be covered by the volunteer's assignment and must not fall in an archived interval (`409 DATE_NOT_ELIGIBLE`), and the only clock rule is a five-minute tolerance on future instants (`400 VALIDATION_FAILED` carrying the field code `DATE_IN_FUTURE`) plus one day for a duration-only work date. Lateness is read from `submittedAt` rather than stored as a flag |
| **B17** | Daily or weekly maximum hours, separate from the per-entry ceiling | **Feature** | Surfaced while taking up B1 and set aside; affects validation and reporting, not the record shape |
| **B18** | Break deduction: whether a shift records a break that is subtracted, rather than net time as two entries | **Feature** | Surfaced while taking up B1 and set aside; a break field is a derived quantity that can disagree with the timestamps |
| **B19** | Payroll rounding: whether exported hours are decimal, and the rule applied at the boundary | **Feature** | Surfaced while taking up B1 and set aside; the API stays exact and any rounding happens once, at export. **Resolved — D-074 (§16.41).** The CSV export carries `hours` beside `durationSeconds`, two decimals, half-up, computed once at the export boundary; no other route, body or list rounds |
| **B20** | Import contract: who may import, which rows, how they are validated against the routes, attributed, audited and re-run | **Contract** | **Resolved — D-075 (§16.42).** One `POST /v1/imports` taking a CSV of time entries against members, projects, activities and assignments that already exist; administrators only; every row checked by the routes' own rules, the whole file applied or none of it, with a dry run; duplicates refused by the file's fingerprint and by content; one `import` audit row for the file and none per row; no install-epoch bump for an insert-only import. §16.42 carries the file's requirements in the language of a user guide |

**Set aside while taking up B1.** B16–B19 above are the sub-questions that surfaced during the time-and-duration discussion and were deliberately not settled with it. They are open decisions, not rejected ones. The alternatives rejected during that discussion — local wall-clock times as storage, whole minutes as the canonical unit, per-project time zones, and splitting every entry at midnight — are not backlog items: they are recorded with the decision itself, with their reasons, so they are not re-litigated once it is confirmed. Break handling appears in both places on purpose: the MVP rule is net time through two entries, while whether a break field is ever added is B18.

**Dependencies between them.** B1 feeds B2, B3 (deferred) and B9, and B16–B19 surfaced from B1: an overlap is measured in the time model, and totals are summed in it. B5 is settled (§16.17) and fed B6 and B14; B6 is settled (§16.18), so every endpoint's authorization rule now has its shape. B7 is settled (§16.19) and constrains B11: an audit trail must survive anonymisation and record the erasure itself. B4 is now the convention every later endpoint inherits (§16.16); B13 is settled (§16.20) and every route inherits it too; B8 is settled (§16.21) and every other collection inherits its list shape, which left B11 as its main downstream: the audit list's contents and
access were B11's, not B8's. B12 is settled (§16.22), so every later mutation inherits a shape rather than choosing one; B14 is settled (§16.23), so every route's authentication requirement has its shape; B16 is settled (§16.24), so every entry's date has a rule and §16.9's archived-gap refusal has a code. The entry state machine is settled (§16.25), so the submit, approve and reject routes have states to move between rather
than a vocabulary to invent. The reapproval rule is settled too (§16.26),
so an edit's effect on approval no longer depends on which client made it.
The refusal rule is settled as well (§16.27), so a submission the server
will not accept has a defined home — the device — and no server-side table
to design, index or purge. Reconciliation is settled too (§16.28), so a
stale write has an answer that neither retries nor overwrites, and conflict
values are settled as well (§16.29), so the entry read shape is final and the approval queue filters a boolean rather than a status. Deletion is settled too (§16.30), so the entry's read shape has its last three fields and every total has one predicate to apply. Catching up is settled as well (§16.31), so the download half has a feed rather than a protocol to invent and the outbox stays the ordinary routes replayed (D-055). Edit authority is settled as well (§16.32), so every write route's authorization has its third clause and the project representation has the one new field it needs. Reporting is settled as well (§16.33), so B17's ceilings and B19's
rounding each have one set of hours to act on. The audit trail is settled too (§16.34), so every write route has one place its record lands and B7's anonymisation has a row that keeps the actor. Notification transport is settled as well (§16.35), so an act that names recipients writes its rows in the same transaction and B15 has the indexes the mailbox needs (§16.36). Schema and indexes are settled too (§16.36, D-069), which closes this list. Nothing here depends on the remaining §13 or §15.12 items, so these can be taken in any order the work allows.

**What must land before contract drafting.** B1, B2 and B16 were unavoidable, and all three are settled (§16.13, §16.14, §16.24), so the contract was unblocked on 27 November 2026. B20 blocked it again for part of 28 November 2026, until D-075 (§16.42) decided the MVP's import — its route, payload, error codes and attribution rules. Every item in this table is now settled or deferred by scope. B3 was on that list and has left it with the server timer (D-048); it returns if that feature does. B14 has left it too (§16.23): the session model is the whole of what the authentication routes needed. B8 has left that list (§16.21), the other collection routes now having a shape to be drafted against, and B13 has left it too (§16.20); B12 has left it as well (§16.22), every mutation now having a shape. B10 has left that list too (§16.35), so the mailbox's routes, rows and two indexes were part of B15's work, and B11's trail joined it with §16.34. All of it is now decided (§16.36, D-069), which is why this list is closed. B7 has left that list (§16.19).

**Amended 29 November 2026.** This table is no longer the whole of what stands between the record and a contract. It is closed, and no Contract-flagged gap remains: item 24 was the last, and it has left the list (§16.55, D-088). Items 31, 17, 16, 18 and 23 left earlier (§16.50, D-083; §16.51, D-084; §16.52, D-085; §16.53, D-086; §16.54, D-087), and B3 remains deferred by scope.

**Order proposed:** none — the backlog is closed again. It closed on 27 November 2026 (B15, §16.36, D-069), reopened for the one item the import's return to scope created, and closed on 28 November 2026 when D-075 answered it (§16.42); B3 stays deferred by scope (D-048) and B17–B19 remain features. What remains is item 29's drafting, and nothing else, the table-by-table constraints having landed in §16.37 (D-070).