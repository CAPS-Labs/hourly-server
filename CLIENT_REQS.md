# Client requirements — enrollment and sessions

**Status:** 28 November 2026. Derived from D-078 (§16.45), D-079 (§16.46), D-080 (§16.47) and the session
model D-056 (§16.23). These are requirements on the native mobile app, which is the
MVP's only client (§2.1). Where a requirement restates a rule in the design
record, the rule is the authority and this file is the checklist for whoever
builds the app.

## Scope

The volunteer's app is enrolled once per device and then holds a session. There
are one screen with three inputs. A person with no account at all scans a join ticket in a room,
registers themselves, and waits for approval on a session that reaches nothing
until then (C9). A member with no session scans a sign-in ticket and waits for an
administrator to let that device in (C9). A member with a working phone adds the
new one from the old one, with nobody else involved (C3). The address typed at a
door is the only one the product ever collects, and the instance still sends
nothing to it. There
is no password field anywhere in the product, no sign-in screen, no "forgot
password", no email is sent by the instance, and no third-party identity service
is contacted.

## C1 — First run: address

1.1 The app ships with no server address and no directory of servers. The
address comes from the enrollment QR, or is typed by the person.

1.2 Before any credential is sent the app **displays the host** it is about to
contact and requires an explicit confirmation. This is §16.17's rule and it is
not optional.

1.3 An address that does not answer, or answers and is not Hourly, is an
onboarding failure with its own message. It is never reported as an
authentication failure.

1.4 HTTPS only, with a single `http://localhost` exception for development. The
app refuses a redirect to a different host on an authenticated request.

## C2 — Enrollment

2.1 Two paths, equal in standing:

- **Scan.** The app's own camera reads the enrollment QR and extracts both the
  host and the code.
- **Type.** Twelve characters accepted case-insensitively, with `I`/`L` read as
  `1`, `O` as `0` and `U` as `V`, hyphens and spaces ignored, paste accepted.

2.2 **The host is confirmed before the code is sent, and the name immediately
after.** The payload carries the host and not the person, so the confirmation
screen reads "Connect to pantry.example" — §16.17's requirement, and all the app
can honestly show. A name before redemption would need a route answering "whose
grant is this code" without spending it, and the API has none (§16.45 rule 6).

The name is shown twice, either side of the request. **Before** it, on the
artifact: the issuing screen renders "Dee Okafor · pantry.example" above the code
(§3.3), so the card, its photograph and its printout say who they are for, and a
mislaid or shoulder-surfed one is caught by whoever reads it. **After** it, on the
phone: once `POST /v1/auth/enroll` answers, the app calls `GET /v1/me` and its
first screen reads "Signed in as Dee Okafor at pantry.example", with a sign-out
offered on that screen for the case where the name is not the person holding the
phone.

Neither check is a proof of identity, and the second must not delay the session:
it runs beside the queue's first load, not before it, and a failed `GET /v1/me`
is the ordinary offline case rather than a reason to treat the enrollment as
having failed.

2.3 `POST /v1/auth/enroll` carries `{code, deviceLabel}`. The `deviceLabel` is
something a person would recognise in a device list — "Pixel 8 — Dee", not an
opaque identifier.

2.4 A `401` from the enrollment route shows one message covering every cause
(spent, expired, unknown): "That code cannot be used. Ask an administrator of
this organisation for a new one." The app must not attempt to distinguish the
causes, because the server does not, and it must not name a coordinator
specifically: in a one-person organisation the person holding the phone is the
only administrator, and their way out is 2.7 rather than a colleague.

2.5 A failure that is not a `401` (no network, timeout, `5xx`) is an **unknown**
outcome, not an unspent grant: the server may have committed the redemption and
the reply been lost on the way back. The app keeps the code and retries it, with
the `deviceLabel` it sent the first time. The label is generated once for the
enrollment and reused across retries, never regenerated per request; no
idempotency key is sent, because the route has none and the code is the identity
(§16.45 rule 4).

A retry within 120 seconds of the server's commit answers `200 OK` with
`Idempotency-Replay: true` and the same session and the same tokens the first
attempt produced. **That is a success**: pass it to the ordinary token path
(5.1), and do not treat a `200` where a `201` was expected as a failure, nor
count a replay as a second enrollment.

Retry at once — on the next foreground, on the network returning, or on the
person tapping retry — because the window runs from the commit, not from the
retry. Later than that, or under a different label, the answer is 2.4's single
`401`, and the app must not read it as "the code was wrong": this phone's own
lost request may have spent it. Where an earlier attempt failed in transport,
that `401` is shown with the way out beside it — a new grant from the
coordinator (7.1), a transfer grant from the person's own old phone (3.4), or a
sign-in ticket (C9) — and never as the same retry again, which cannot succeed.
The app must not discard the code on a transport failure, and must not present
the loss as an attack on the person.

2.6 A `429` is shown as "Too many attempts; wait and try again", with the
`Retry-After` delay respected.

2.7 **The last administrator is never stranded.** A sole administrator who loses
their session — signed out, a new phone, a reinstall, the 400-day limit — has no
one who can issue them a grant, because every route that mints one needs a
session. The way out is the instance's shell: whoever installed the server runs
`hourly enroll grant <address>` and hands over the twelve characters (§16.45
rule 9). The app implements none of this and shows no button for it: a signed-out
device cannot know whether the organisation has one administrator, and a control
implying an unauthenticated recovery would be a lie. What the app owes the person
is the sentence, in its help text and on the enrollment screen: *if you are the
only administrator of this organisation, whoever installed this server can issue
you a code.*

## C3 — The QR the app draws

3.1 Rendering a QR is required in two places: an administrator issuing a grant
for someone else, and a volunteer issuing one for their own additional device.

3.2 Payload: `hourly-enroll:1?host=<host>&code=<code>`. The server returns the
host and code; the app renders the image. No server-side image generation, no
PDF, no print pipeline.

3.3 The issuing screen offers a share sheet and, where the platform supports it,
printing. A coordinator will photograph the screen and send it over a messaging
app whether or not that is designed for; the screen should say plainly that the
code is single use and expires after the configured time period.

The screen carries **the name of the person the grant is for**, above the code:
"Dee Okafor · pantry.example". It comes from the issue response, which already
answers `{code, expiresAt, user}` (§16.45 rule 7), and the app must render it:
the artifact is the only place a name can appear before the code is spent (§2.2).
A grant shown as a bare code is a bug — two of them on one table are
indistinguishable, and the person holding the wrong one has nothing to compare.

### Adding a device from an old one

3.4 A signed-in device offers "Add another device", which calls
`POST /v1/me/enrollment-grants` and shows the QR plus the twelve characters. The
screen states the 48-hour life and that the code is single use, as C3.3 requires
of an administrator's grant.

The same route is **Renew this phone** (5.5): the device redeems its own grant
at the ordinary enrollment screen and, on success, ends the session it replaced
(6.2). Redeeming on the device that issued the grant is not a second device, and
must not leave two rows for one phone.

3.5 The new device redeems it at the ordinary enrollment screen (C2) and needs no
new flow of its own.

3.6 Issuing a transfer grant does **not** end the old device's session. The screen
says so plainly and offers the device list (C6) for the person who means to retire
the old phone — otherwise "add a device" reads as "move to a device", and the
person signs out of a phone they still use.

3.7 This is the first thing the app offers a returning volunteer (§16.47 rule 10).
A device with no session and no old phone in reach needs C9's sign-in ticket, or an
administrator's personal grant (7.14).

## C4 — Token storage

4.1 iOS: Keychain item with `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`,
under a dedicated service and account. Never `UserDefaults`, never a file, never
a log line, never a crash report. `AfterFirstUnlock` and not `WhenUnlocked`,
because a refresh fired on a background wake cannot read a `WhenUnlocked` item;
`ThisDeviceOnly` is what keeps the token out of backups and off a restored phone.

4.2 Android: Keystore-backed storage (an authentication-required Keystore key
wrapping the token, or the platform's encrypted preferences).

4.3 **Excluded from backup.** Android: `android:fullBackupContent` and, for
Android 12 and later, `dataExtractionRules` excluding the token store. iOS: the
`ThisDeviceOnly` accessibility class is what keeps the item out of encrypted
backups and iCloud Keychain.

4.4 **Fresh-install detection.** iOS Keychain items survive app deletion. The app
writes a marker to ordinary storage (which is removed on uninstall) and, finding
no marker at first launch, deletes any token left in the Keychain. Without this,
"delete the app" does not sign a volunteer out, and a handed-on phone resumes the
previous person's session.

4.5 A token restored onto a device by any means must end in a clean signed-out
state, never a half-authenticated one. A `401` on the first refresh after restore
clears storage and shows the enrollment screen.

An **unreadable** keystore is not that case: a failed read — the phone is before
its first unlock, or the item is momentarily inaccessible — is retried, never
treated as an empty store. Only a `401` from refresh clears storage (5.6), and a
read error is not a `401`; without that distinction, a background wake signs a
person out.

## C5 — Sessions

5.1 The session response is handled by the same token pipeline as a refresh.
There is one code path for "tokens arrived", not two.

5.2 Refresh is single-flight: concurrent `401`s produce one refresh, never
several. Rotation is single use, and a replay of a spent token inside the
server's grace window returns the same pair rather than ending the session.

**A refresh whose answer is lost is retried, not abandoned.** The server has
spent the old token and keeps its pair for 120 seconds (§16.23 rule 6); a client
that gives up, or that waits for the next foreground, arrives after the window,
and its honest retry is then read as theft — the session is revoked and every
token descended from it dies. So on a transport failure, a timeout or a `5xx`
from `POST /v1/auth/refresh`, retry the **same** refresh token at once and keep
retrying inside those 120 seconds, exactly as 2.5 requires of an enrollment code.
Write the rotated pair in one atomic keystore update — new refresh token and new
access token together — before anything else uses it, so a crash between two
writes cannot leave half a pair. Outside the window, do not retry at all: the
answer would be the `401` that also ends the session, and 5.6 then applies.

5.3 Refresh on foreground, not on a timer.

5.4 A `401` during sync pauses the queue and preserves it (§7.1). Nothing queued
is discarded because a session ended.

5.5 The app shows the idle and absolute limits where a person would look for
them, and warns before re-enrollment is needed. It reads both from the token
response (`idleTimeoutDays`, `absoluteTimeoutDays`) rather than assuming the
defaults, because an instance may shorten either (§16.23 rule 5) and a hard-coded
400 would warn at the wrong moment.

**The absolute limit is the one sign-out that can be made deliberate.** At 30
days out the app offers **Renew this phone**: it issues a grant for its own
membership (3.4), redeems it at the ordinary enrollment screen, and ends the
session it replaced (6.2), so the device list shows one row and the person has a
fresh 400 days without ever being signed out. The idle limit gets a banner once
the session has been idle for thirty days less than `idleTimeoutDays` — 150 days at
the default, and the right number on an instance that shortened it — and nothing
more: an app that is not opened cannot warn anyone, and there is no push channel to
open it with.

5.6 **No screen ends a session on a `401`.** A `401` means the access token
expired far more often than it means the session is gone: the token lives 30
minutes (§16.23 rule 3). The app refreshes once (5.2), replays the failed call
once, and only a refresh the server refuses ends the session — then it signs out
and says which queued work was left undone. This is one rule for every screen
rather than a reading each error table may invent; 7.12's `401` row is an
instance of it, not the statement of it. A screen that signs out on the first
`401` signs a working administrator out several times a day.

## C6 — Your phone and your account

6.1 `GET /v1/auth/sessions` is a first-class screen: device label, created,
last refreshed, and which entry is the current device.

6.2 `DELETE /v1/auth/sessions/{id}` ends one, with confirmation. This is the only
lever on a lost phone, so it must be reachable in two taps from the app's home
surface, not buried in settings.

6.3 Signing out locally is the same act applied to the current session.

### Your account

6.4 **Two fields and no more.** The account screen shows `displayName` and
`email`, both the person's to change, with the role as read-only text. It offers no
way to change a role, a membership status or an approval: `PATCH /v1/me` takes
those two fields and answers `400 VALIDATION_FAILED` with `UNKNOWN_FIELD` for
anything else (§16.54 rules 1 and 2). The screen holds the device list (6.1) and
sign-out (6.3) beside them, because a person looking for "my account" is looking
for all three. It is a member screen — a pending application reaches no business
route (§16.46 rule 5), so 9.8's Waiting screen is the only "about me" a pending
person sees.

6.5 **A rename is one field, and it takes effect everywhere.** The app sends only
the changed field and renders `200`'s body as the new truth. No version, no
confirmation dialog, last write wins (§16.54 rule 2, D-087): a rename is not a
decision worth a modal. Every other screen and every report reads the new name
afterwards, because the display name is read rather than copied onto entries
(§16.54 rule 5) — so the app must not keep its own cached copy for the roll or a
report.

6.6 **An address change is a claim, and the answer is the server's.** Nothing is
verified: the instance never sends to an address (C10), so the app must not say
"check your inbox". `409 EMAIL_IN_USE` keeps the old address in the field, shows
9.5's words, and offers no retry of the same value. On success the session
survives, because a session names the person and never the address (§16.54 rule
4): the app must not sign out or re-enroll, and must say plainly that the new
address is now the way in at every door — the sign-in ticket, the access request
and the join refusal all match on it.

6.7 **No undo, no history, no notification.** A profile edit writes one `updated`
audit row and raises nothing (D-087), so the screen offers no "restore the old
name" and the person receives no message about their own act. The app must not
promise an undo the server cannot honour.

6.8 **Empty is refused before it is sent.** `displayName` is 1–100 characters
after trimming and `email` needs one `@` and no more (9.5's test); Save is
disabled on an empty name rather than letting the server answer
`400 VALIDATION_FAILED`.

6.9 **An edit is not queued.** Offline, the typed value stays in the field with
"not saved yet" beside it, and the stored value is what the rest of the app shows
until the write is accepted. A profile write is not one of 5.4's queued entries,
and the screen must never report a change the server has not taken.

## C7 — Administrator screens

7.1 Issue a grant for a member: shows the QR, the twelve characters, the expiry,
and the person's name.

7.2 The issued grant shows its expiry and the person's name, and an unredeemed grant can be cancelled with `DELETE /v1/enrollment-grants/{id}`.

7.3 Membership approval and grant issue are one flow for a known person: an
administrator does not approve a membership and leave someone unable to enroll.
**Amended 28 November 2026 (D-079, §16.46):** on the room path the order is
reversed and the person enrolls first, so 7.3 is satisfied by the pending session
they already hold — approval is what unlocks it, and no grant is issued.

7.4 Batch issue for an intake is not built: an intake uses a join ticket and
self-registration (C9), which needs no per-person grant at all. Grant batching
would serve only an organisation that insists on issuing twenty single-use
codes, and §16.46 records that answer as no.

### The join ticket, from the administrator's chair

The volunteer's half of this flow is C9; this is the half that has to work at the
front of a room, on a projector, with twenty people looking at it.

7.5 **Opening one is one screen and two numbers.** Headcount, defaulting to 20
and capped at 100, and a life defaulting to 1 hour and selectable from 10 minutes
to 4 hours (§16.46 rule 2). The app refuses to send a request outside those
ranges rather than letting the server refuse it, and shows both numbers back
before the ticket exists. `POST /v1/join-tickets` answers with the ticket: `id`,
`code`, `host`, `expiresAt`, `maxUses`.

7.6 **Showing it is the point.** The QR is full-screen, high contrast, and large
enough to scan from the back of a room; the twelve characters sit beneath it in
three groups of four, for the person whose camera will not focus. The screen
states the headcount and the closing time in words — "20 places · closes 20:30" —
and a countdown, because "1 hour" means nothing once it is on a wall. The wake
lock is held while it is displayed. The payload is the `hourly-join:1` form of
§16.46 rule 3, rendered by the app from the server's fields: host, then ticket. No
server-side image, no PDF, no print pipeline (C3.2).

7.7 **The roll fills in, and the administrator watches it.** Below the QR, a live
list of registrations: display name, address, device label, and the time. It
refreshes by polling while the screen is in the foreground and no faster than
every 5 seconds; there is no push channel and no notification type for a
registration (§16.46 rule 12). Approving is one call per person (§16.46 rule 7);
"approve all shown" issues them sequentially and reports a failure against the row
it belongs to, never as one toast for twenty. Deleting an application is available
on the same row and is how a name the administrator does not recognise is handled.

7.8 **Revoking closes the door and nothing else.** `DELETE /v1/join-tickets/{id}`
answers `204`, after a confirmation that names the consequence: no one else can
register with this code, and the people already on the roll stay on it. A revoked
ticket cannot be reopened — a second evening gets a second ticket (7.10) — and the
screen switches to a closed state that keeps the roll readable and approvable.

7.9 **What this screen must not do.** It must not edit a registrant's name or
address: both belong to the person, and both are corrected in their own account at
`PATCH /v1/me` (§16.54, D-087), never by an administrator — the same request
reaches the address, which is a sign-in door. An administrator who believes the
address is wrong deletes the application and asks the person to register again,
which is the only path that does not put words in someone's mouth. It must not approve a row showing no address. It
must not offer "regenerate the code": that is revoke and open, and hiding it
behind one button hides that the old slide stopped working.

7.10 **Offline.** Opening or revoking a ticket needs the network. Showing one that
is already open does not: the QR and its expiry are held locally, and the screen
says plainly that it cannot see new registrations until it reconnects, rather than
showing a stale roll as if it were current.

7.11 **What a row says.** Five states, and only the first carries both actions:

- **Pending** — display name, address, device label, time; Approve and Delete.
- **Approved** — the row stays until the screen is closed or the ticket ends,
  marked with the decision and its time, and with no actions left on it.
  Approving is not a removal: the administrator has to be able to see that the
  person got in, or the natural next move is to approve them again.
- **Already a member** — a pending row whose person holds an active membership
  here, which happens when someone approved them from another device, or when a
  rejoin landed while the application sat unapproved. The server refuses the
  *registration* itself with `409 ALREADY_A_MEMBER` (§16.46 rule 11), so this row
  only ever appears when the membership became active after the person registered.
  The row is marked, Approve is disabled and says why, and Delete is the only
  action. **It must not read as a failure**: nothing went wrong, the roll has
  caught up with the organisation.
- **Rejected leaves no row.** Rejection is a deletion, not a state (§16.46 rule 6),
  so there is no "rejected" badge to render: the row leaves the list, and the
  confirmation says plainly what happened — the person is not a member, nothing of
  theirs was stored, and they may register again with the same address, which was
  released by the same transaction. An administrator who rejects by mistake
  reopens the door rather than undoing a state, and the screen must not offer an
  undo it cannot honour.
- **Expired** — a pending row swept at 30 days (§16.39 rule 12) simply stops
  appearing. The app does not invent a tombstone for it, and the ticket's own
  expiry shows as the closed state of 7.8.

7.12 **Every refusal this screen can receive.** An administrator's actions are
privileged writes, so each code has one reading and one response. None of them is
retried blindly: the `401` is the one retry, and a refresh before it is what makes
it safe rather than blind.

| Code | What it means here | What the screen does |
|---|---|---|
| `400 VALIDATION_FAILED` | The app sent something the contract forbids: a headcount over 100, a life outside 10 minutes to 4 hours, a status other than `active` | A client bug. Show the field errors from `details.errors`; never a generic failure |
| `401 UNAUTHENTICATED` | The access token expired mid-ticket, or the session ended | Refresh once (5.2), then replay the same write once. Only a refresh the server refuses is the end of the session: sign out (C2) and say on the roll which rows were left undecided, never showing an unsent decision as approved. An approval the first attempt did land answers `409 INVALID_TRANSITION`, which check 21 reads as approved |
| `403 FORBIDDEN` | Not an administrator, or the row is outside the caller's scope | Remove the controls after it. Retrying cannot help and the screen should not have offered them |
| `404 NOT_FOUND` | The row is stale: deleted, swept, or decided on another device | Refresh silently and drop the row. No error, no toast |
| `409 ALREADY_A_MEMBER` | Returned to the **volunteer**, never to this screen | Never surfaces here. If the org state changed, the roll shows the "already a member" row of 7.11 |
| `409 INVALID_TRANSITION` | Someone else already decided — approved on another device, a sign-in request decided elsewhere, or the application was swept — or a grant was cancelled after it was redeemed | Refresh the row; it becomes approved or disappears. Do not retry the same write |
| `409 SIGN_IN_UNAVAILABLE` | Returned to the **volunteer's** sign-in attempt, never to this screen | Never surfaces here: a row exists only when the address resolved to a member who may sign in |
| `403 SIGN_IN_CLOSED` | Returned to the volunteer's collection after a deny or an expiry | Not this screen. The row leaves the roll the moment it is denied |
| `429 RATE_LIMITED` | Expected during "approve all shown" | Respect `Retry-After`, continue with the remaining rows, and leave the throttled ones undecided. A `429` must never abort the run |
| `413 PAYLOAD_TOO_LARGE` | An import or an export, not this screen | Should be unreachable; treat as a bug and report it |
| `500`, `503` | The decision did not happen | Keep the row, offer retry, and never mark it approved optimistically |

7.13 **The sign-in section of the roll.** Below the applications, rows for people
who scanned a sign-in ticket: display name, address, device label, time, and the
**four digits** their phone is showing (§16.47 rule 5). A row whose `intent` is
`rejoin` is marked as such and carries the date the person was removed (§16.48
rules 2 and 3): approving it creates a membership as well as a session, and that
is a heavier act than letting a member's new phone in. The two must be
distinguishable without a tap. The administrator approves
the row whose digits match the phone in front of them, and that is the only
verification the flow has — the digits exist so the match is made against a screen
in the room rather than against a name whoever holds the phone typed. Approve
(`PATCH /v1/access-requests/{id}`, `{"decision": "approve"}`) mints the session on
that phone; the app must say "collecting on their phone" rather than implying the
administrator received anything. Deny closes the request and the row leaves.

7.14 **The code, from any row that has a person behind it.** Both sections offer the
written code option on every row whose person already holds a membership here: an
**active** one, for a new device or someone who is not in the room, or a **removed**
one, which is a rejoin grant that recreates the membership when it is redeemed
(§16.49 rule 4). Either way the app mints a grant, following the configured time
limits, and shows it full-screen with the twelve characters. It is the fallback for
a phone that cannot scan or cannot sign in, and it must never be buried, because it
is the only action left when the person has no working phone at all.

Two rows carry no code, and each has its own way in. A **pending application** holds
a pending session already (§16.46 rule 5) and approval is what unlocks it, so the
typed path is the join ticket's own twelve characters (7.6) and the room path issues
no grant at all (7.3). A **new volunteer** at the sign-in door has no account for a
grant to be bound to (§16.45 rule 1 binds one to a person); approving authorises
their registration, and they finish signing up on the phone that asked (§16.49
rule 4). Offering either of them a code would be the one thing this screen must not
do: a button that mints nothing, or a credential for an identity that does not
exist.


### Access requests, from the administrator's chair

7.15 A section above the applications lists address-born requests: the address, the
device label its owner typed, and how long it has waited. These rows carry no four
digits, because there is no room in which to compare them (§16.49 rule 3).

7.16 Three kinds, and approving means different things (§16.49 rule 4):

| Row | Approving it |
|---|---|
| **New volunteer** | Authorises the registration. No membership exists yet; the row says the person will be asked to finish signing up |
| **Member — new device** | Issues an enrollment grant, shown at once as a QR code and twelve characters: "read this to them, or let them scan it" |
| **Returning member — removed 14 March** | Issues a rejoin grant, presented the same way, and the row spells out what it will create: a new active membership as a volunteer unless a role is chosen |

7.17 Denying asks for no reason and tells the person only what 9.22 tells them; the
row disappears.

7.18 An address matching no member and no removal shows as "New volunteer", and a
typo looks exactly like a newcomer. Say so once — "Check the address with them
before approving" — rather than pretending the screen knows.

7.19 A grant issued here stays readable from its row for its 48-hour life
(§16.45), because a text message and a photograph of a screen are how it will
actually travel, and nothing is emailed anywhere in this flow.

## C8 — Camera and permissions

8.1 Camera permission is requested at the moment of scanning, with a sentence
explaining that it is used only to read the enrollment code.

8.2 Denial, a broken camera, or an old device without a working autofocus must
fall through to the typed path without a dead end.

8.3 The store listing declares camera use for enrollment only. There is no photo
capture, no file access and no other permission added by this feature.

8.4 **No deep links.** The QR is scanned inside the app. A custom URL scheme is
squattable, and a universal link would require associated domains on a hostname
the app cannot know in advance — the same constraint that rules out passkeys.

## C9 — Joining a room

9.1 Three screens: **Join** (organisation name, host and expiry, read from
`GET /v1/join-tickets/{code}` — the code from the scanned payload, which is the
only identifier a fresh device holds; there is no ticket id to find), **Register**
(display name, email, device label),
and **Waiting** (organisation name, the person's own name, and who they are
waiting for).

9.2 The scanner accepts both payloads and distinguishes them by scheme:
`hourly-enroll:1` is a grant for one device, `hourly-join:1` is a door. Sending a
join ticket to the enrollment route, or a grant to the join route, is an app bug
and not a message to show.

9.3 The Join screen shows the organisation name and host **before** the form
appears, under §16.17. A host in the payload that differs from the host actually
contacted is refused, never confirmed.

9.4 Registration sends `{ticket, displayName, email, deviceLabel}` to
`POST /v1/auth/join`. The display name is the person's own, and it is corrected by
that person, not by anyone else: their account screen edits `displayName` and the
address at `PATCH /v1/me` (§16.54, D-087), and no administrator can change either
— the same `PATCH` reaches the address, which is a sign-in door, so an
administrator edit would be one person rewriting another's way in. The app must not
prefill the name from the device account, which on a shared phone belongs to
somebody else.

9.5 The email is validated only as non-empty with one `@`. Normalisation and
uniqueness are the server's, and the app must not apply its own test. A
`409 EMAIL_IN_USE` shows "That address is already registered here. Ask an
administrator to add you." — and does not immediately invite a second address,
so a squatter's conflict is read rather than typed past.

9.6 A `403 JOIN_CLOSED` shows "This code has closed. Ask your coordinator for a
new one." It is a closed door, not an authentication failure, and must not be
styled as one. It is also all the app is told: a closed door says the ticket is
shut, never that an application is behind it, so the screen adds no "we have your
application" and no other word about a row or an approval.

9.7 A `5xx`, a timeout or no network leaves the form populated and offers a retry
with the same ticket **and the same address**. Admission may have committed without
the reply reaching the phone, so the retry is the recovery rather than a
duplicate: sent within two minutes of the server's commit it answers `200` with
`Idempotency-Replay: true` carrying the first attempt's session and tokens, which
is the ordinary token path (5.1) and a success — not a second registration, and
not an error because a `201` was expected (§16.46 rule 4). Send it at once, on the
failure itself or at the next foreground, because the window runs from the commit
and not from the retry. The address is what makes it the same admission, so a
retry with a typed-over address is not one and belongs to 9.5. Later than the
window, the answer is 9.5's `409 EMAIL_IN_USE` or 9.6's closed door, and neither
one tells the app whether the first attempt landed: a `409` says the address now
has an identity, which may be this person's own admission and may be somebody
else's, and a closed door says only that the ticket is shut. So the app reports
what came back and makes no claim it cannot check — it does not say the person is
on the roll, does not say an administrator will approve them, and does not promise
the code of 7.14. What it can say is true either way: the attempt may already have
gone through, and the coordinator in the room can see whether it did. It does not
invite a second address.

9.8 The Waiting screen is a real session: it survives a restart, appears in the
device list, and refreshes on foreground. It must reach no other screen — no
tabs, no empty lists, no "0 hours" — and must not poll faster than foreground.

While the membership is pending, every business route answers
`403 MEMBERSHIP_PENDING` with the organisation's name in `details` (§16.46
rule 5).
**That answer is the Waiting screen's normal state, not an error.** The app must
not show a failure message, must not retry the refused request in a loop, must not
clear the token store, and must not return to the Join screen. The distinction is
carried by `code` alone, because `403` is shared with `FORBIDDEN`: a `403` with
any other code is an error under C1's rules, and a `401` follows 9.10. A client
that branches on the status instead of the code will show a volunteer a network
failure on a screen that is working exactly as designed.

9.9 Approval is discovered, not pushed: on the next foreground refresh the app
sees an active membership and shows the organisation. There is no notification to
receive and none to wait for.

9.10 A rejected or expired application ends the session with a `401`. The app
clears storage and returns to the Join screen with a neutral message: the person
did nothing wrong.

9.11 The form's fields leave memory and logs when the request completes. The
address is never written to the token store, a file, a log line or a crash
report; only tokens go to the Keychain (C4).

9.12 The QR an administrator draws for a join ticket uses `hourly-join:1` and
states the headcount and the expiry on the screen, as C3.3 requires of a grant.

### The sign-in ticket

The same camera, the same screen, a different door (§16.47). The app chooses by
payload prefix before it sends anything: `hourly-join:1` opens registration,
`hourly-signin:1` signs a device in. It must never probe an address to decide which
screen to show.

9.13 **The entry screen owns the address field** (9.18–9.24). A scanned sign-in
ticket fills that same field; with a ticket it is submitted to
`POST /v1/auth/sign-in`, without one to `POST /v1/auth/access-requests`. There is no
second screen and no second address field, and the app must not render the field
twice when a ticket is already held.

9.14 With a ticket the screen asks only for the address and a device label, and
**not** a display name: the identity already has one, and inviting a stranger to
type one would suggest they were setting it.

9.15 `409 SIGN_IN_UNAVAILABLE` belongs to the **ticket path only** — an address
submitted *with* a scanned ticket. It reads as one message — "No membership here
matches that address. Ask your coordinator, or scan the join code if you are new."
— and must not reveal whether the address exists, offer suggestions or auto-retry.
The address-only path never produces it: that route answers the same `202` for
every address (9.19), so showing this message there would be the leak the uniform
answer exists to prevent.

9.16 The ticket path's waiting state shows the four digits large, "show this to the
person helping you", and the expiry. When the response carries `intent: "rejoin"`
it also says what was found — "we found your old membership; Nadia can let you back
in" — and shows the removal date. A rejoin must never look like a first
registration. The request token is held in the Keychain beside nothing else, so a
relaunch resumes the wait; it is deleted the moment a session arrives and is never
used for any other request.

9.17 Collecting a ticket-path session: poll
`POST /v1/auth/access-requests/{id}/session` on foreground and no faster than
every 5 seconds. `202` means keep waiting and is not an error; `201` hands the body to the
same token pipeline as any refresh (C5.1), and a `201` lost to the network is
recovered by resubmitting the same request token at once or at the next
foreground, which inside two minutes answers `200` with `Idempotency-Replay: true`
and that same body — 9.21's recovery, on this route (§16.47 rule 6);
`403 SIGN_IN_CLOSED` means denied, expired, swept, or collected and past that
window — return to the entry screen with "they could not let this phone
in — ask for a code", which is 7.14's path. The order of the inputs is fixed
(§16.47 rule 10 as amended by D-082): a live session offers transfer and no screen
at all, a scanned ticket offers its door, a code redeems, and the address alone
comes last — it is the only input that needs a person to look, and the only one
that may wait a day.

### The address alone

9.18 **One field, and a request the app keeps.** With no ticket and no code, the
address typed on the entry screen, with a device label, is sent to
`POST /v1/auth/access-requests` and nothing else is. The `202` carries
`{requestId, requestToken, expiresAt}`, and all three go to the Keychain beside
nothing else, so a relaunch resumes the wait instead of asking for the address
again (§16.49 rule 2). The address itself is not stored (9.11): the request already
knows it, and a second copy is a second place to leak it from.

9.19 **The answer is the same for everyone, and the screen must not imply
otherwise.** The status, the body and the timing class do not change based on whether the
address is unknown, an active member's or a removed one's (§16.49 rule 2), so the
app shows "asked" and never "found", "not found", "welcome back" or a name. It
must not infer a kind from a later difference, must not retry the same address to
see whether the answer changes, and must not tell the person to try another
address — each of those rebuilds the roster the uniform answer exists to hide.

9.20 **Waiting is a poll with a floor.** `GET /v1/auth/access-requests/{id}`,
carrying the request token as query parameter (this instance is not covered by §16.23 rule 1), is read on foreground and no faster than every 5
seconds — 9.16's rule and 9.17's floor. `202` means keep waiting and is the normal
state: not an error, not a reason to retry faster, and not a reason to clear the
token. A transport failure keeps the request and retries on the next foreground or
when the network returns.

9.21 **Approval hands over a credential, never a session** (§16.49 rule 4), so what
the phone sees depends on what the administrator decided, and the app has one
answer for each:

- The poll turns to `204`: a new volunteer's registration is authorised. The form
  opens with the address already known to the server, and `POST
  /v1/auth/access-requests/{id}/register` submits it once, creating the person, the
  active membership and the session (9.4's fields, 9.8's waiting rules absent
  because nothing is pending). It is submitted once, and a second submission is
  never a second registration: a lost answer is recovered by resubmitting the same
  body with the same request token, at the failure itself or at the next
  foreground, and inside two minutes of the server's commit that answers `200`
  with `Idempotency-Replay: true` carrying that registration's session and tokens
  — the ordinary token path (5.1) and a success, which is 9.7's recovery of the
  join door applied to this one (§16.49 rule 6). Later than the window the answer
  is `409 EMAIL_IN_USE`, because the address it created now has an identity: 9.5's
  message is shown, and the way in is a code from the coordinator (§16.45 rule 7),
  never a second address and never a second request.
- No `204` arrives and no session does either: a member needing a device or a
  returning member was approved with a **grant** (§16.45 rule 7, §16.49 rule 4),
  shown as a QR code and twelve characters on the administrator's screen. The
  person scans it or types it in the code field they are already looking at (C2),
  and the app must say so rather than waiting for a session the request token can
  never collect.

9.22 **A denial is a closed door with no explanation.** The poll answers
`403 SIGN_IN_CLOSED`; the app shows one neutral sentence — "they could not let this
phone in — ask for a code" — clears the request token, leaves the address field
empty rather than prefilled, and returns to the entry screen. It must not say why,
and must not distinguish a denial from an expiry (9.23) or a sweep: the person is
told nothing the roster knows.

9.23 **An expiry looks like a denial the person can retry.** Past the `202`'s
`expiresAt`, or after the sweep, the poll is refused as 9.22 is; the app clears the
request and may offer the entry screen again with a new attempt, which is a new
request and a new row. It must not hold a waiting state past `expiresAt` on its own
clock, and must not present the expiry as a failure of theirs.

9.24 **The request token has one job.** It is deleted the moment a session arrives —
for a registration that is when the answer arrives, not when the request went out,
because a lost answer is recovered with this token (9.21) — a denial or an expiry
is read, or the person leaves the screen deliberately; it is never used for another
request and never written to a log or a crash report (9.11, C4). A relaunch before
any of those resumes the same wait. After a denial, an expiry, or a deliberate exit,
a relaunch starts at the entry screen. After a session arrives — including on the
replay of a lost registration answer — a relaunch resumes that session (9.17).

## C10 — Non-requirements

- No password entry, change or reset screen; no credential storage of any kind.
- No open self-registration screen. The Join screen exists only behind a join ticket; an address alone reaches nothing.
- No email sending or address verification.
- No second factor, no recovery codes.
- No WebAuthn, no associated-domains entitlement, no third-party identity SDK.
- No server-rendered QR images.

## C11 — Acceptance checks

These are the assertions that prove the feature, not a substitute for a test
suite:

1. Scan a QR, confirm the host, and land in the app with a working session whose
   first screen names the account it became (2.2).
2. Type the same code with lower case and hyphens removed, and succeed.
3. Reuse a spent code once two minutes have passed, and again at once with a
   different device label: each shows the single "cannot be used" message, and
   the session the first redemption created is still listed and still working.
4. Lose the redemption's reply — kill the network as it is sent — then restore
   it and retry the same code with the same label inside two minutes: the answer
   is `200` with `Idempotency-Replay: true`, carrying the first attempt's session
   and tokens, the device list shows one session rather than two, and no new
   grant is needed. Repeat after the window and confirm 2.4's single `401` with
   its way out offered, and the first session still working.
5. Force an Android backup and restore onto a second device: the app must be
   signed out, not signed in.
6. Delete and reinstall on iOS: the app must be signed out.
7. Deny the camera: the typed path completes enrollment.
8. Let an access token expire while offline with entries queued: after a
   successful refresh the queue drains and nothing is lost.
9. End a session from the device list and confirm the other device is refused on
   its next request.
10. Issue a grant as an administrator, cancel it, and confirm redemption now
    fails with the same `401`.
11. From a fresh install, scan a join QR, register, and land on the Waiting
    screen rather than the app: the Join screen resolves the door from the scanned
    code alone, with no ticket id available to the app, and shows the organisation
    and host before the form. Before approval, every business route must answer
    `403 MEMBERSHIP_PENDING`, and the app must render that as 9.8's waiting state —
    no error, no Join screen, no cleared tokens — surviving a relaunch.
12. Approve the membership from the administrator's device, and confirm the
    volunteer's next foreground refresh shows the organisation with no re-login
    and no second scan.
13. Register a second account with the same address and confirm
    `409 EMAIL_IN_USE` with the message of 9.5.
14. Let a ticket expire, then register and confirm `403 JOIN_CLOSED`, styled as a
    closed door rather than a failed sign-in.
15. Leave an application unapproved past its window and confirm the app is refused
    on refresh and returns to the Join screen.
16. Open a ticket with 20 places and one hour: the QR displays and stays scannable
    with the network off, the payload scheme is `hourly-join:1`, and headcount and
    closing time appear in words beside a running countdown.
17. With the ticket on screen, register two people: both appear on the roll within
    one poll interval with name, address, device label and time, and neither needs
    a manual refresh.
18. Approve one row and confirm that person's app shows the organisation on next
    foreground while the other stays pending. Then use "approve all shown" and
    confirm one request per person, with a forced failure on a single row reported
    against that row only.
19. Revoke the ticket: a further registration gets `403 JOIN_CLOSED`, the two
    people already on the roll can still be approved, and the screen shows closed
    while keeping the roll readable.
20. Ask for 101 places and for a five-hour life: the form refuses both before any
    request is sent, and the server refuses a forced request with
    `400 VALIDATION_FAILED`.
21. Approve one row, then approve the same row again from a second administrator
    device: the second call gets `409 INVALID_TRANSITION`, the row reads approved,
    and no error is shown.
22. Register a person, approve them from another device, then look at the first
    device's roll: the row reads "already a member" with Approve disabled and its
    reason, and Delete available.
23. Delete a pending row: it leaves the roll at once, the confirmation says the
    person is not a member and may register again, and the same address then
    registers successfully a second time.
24. Run "approve all shown" across three rows with one forced `429` and one forced
    `404`: the run continues, the throttled row stays undecided, the missing row
    disappears, and the third is approved.
25. From a signed-in phone, add a second device by scanning the transfer QR: the
    new device lands signed in, and both sessions appear in the device list.
26. Scan a sign-in ticket as a member with no session: the four digits appear on
    the phone and in the roll, approval lands a session without a second scan, and
    the request token is gone afterwards.
27. Scan a sign-in ticket with an address that is not a member, and with one that
    does not exist: both answer `409 SIGN_IN_UNAVAILABLE` with the same message,
    and no row appears on the roll.
28. Deny a sign-in request: the phone's next poll gets `403 SIGN_IN_CLOSED`, it
    returns to the sign-in screen with the "ask for a code" message, and the row
    leaves the roll.
29. Let a sign-in ticket expire with a request pending: the poll gets
    `403 SIGN_IN_CLOSED`, no session row was ever created, and the sweep removes
    the request.
30. Scan a join payload on the sign-in screen and a sign-in payload on the join
    screen: each is routed by prefix and no request is sent.
31. Scan a sign-in ticket as a person who was removed in March: the response is
    `201` with `intent: "rejoin"` and the removal date, the waiting screen says
    the old membership was found, and the roll marks the row accordingly.
32. Approve that rejoin: a new active membership appears for the person beside the
    old `removed` one, the session lands on the phone, and the identity, the old
    entries and their authors are untouched. Deny a second one and confirm nothing
    is created and the phone gets `403 SIGN_IN_CLOSED`.
33. Type a stranger's address on the entry screen and note the exact response;
    repeat with an active member's and a removed member's. All three are `202` with
    identical response body types, and no digits appear on any of them (§16.49 rule 2).
34. Approve the stranger's request: the phone shows the registration form, and
    submitting it creates one active membership and signs the phone in — no second
    approval, no pending state.
35. Approve an active member's request: the roll shows a grant; redeeming it in the
    code field signs the second device in and leaves the first session running.
36. Approve a removed member's request and redeem the rejoin grant: exactly one new
    active membership appears beside the removed one, and every old entry keeps its
    author and its date.
37. Deny a request: the phone gets `403 SIGN_IN_CLOSED` with the same words as an
    expiry, and a second tap afterwards cannot resurrect the denied row.
38. Request the same address twice while it is open: one roll row, and the phone
    that tapped last is the one that can complete.
39. Kill the app while waiting and relaunch it: the waiting state returns rather
    than a blank form, and the poll resumes.
40. Let an access token expire with the roll open, then approve a row: the app
    refreshes once and the approval lands, with no error and no re-enrollment
    (5.6). Then end that session from another device and approve again: the refresh
    is refused, the app signs out once, names the rows it left undecided, and never
    resends the write (5.6, 7.12).
41. Cut the network while a refresh is in flight and restore it inside two
    minutes: the app retries the same refresh token at once, the answer is `200`
    with `Idempotency-Replay: true` and the same pair, and the device list still
    shows that session alive (§16.23 rule 6). Repeat with the retry arriving after
    two minutes: the app sends nothing at all, so the session is not revoked by a
    reuse, and the person is shown the enrollment screen (5.2).
42. Kill the app after a refresh answers but before the atomic keystore write,
    then relaunch within 120 seconds: the old pair is still present, the app
    retries the same refresh token, the answer is `200` with the same pair, and
    the device list shows one session (5.2). Repeat with the kill after the
    write: the new pair is present, no request carries the old token, and the
    device list shows one session rather than two (5.2).
43. Shorten both limits before enrolling — say 120 days absolute and 90 idle — and
    confirm the app shows those numbers rather than 400 and 180: the renewal offer
    appears thirty days before the absolute deadline (day 90), the idle banner at
    thirty days before the idle deadline (60 days without a refresh), and after
    renewing the device list shows one session with a fresh expiry and the person
    was never signed out (5.5, 3.4).
44. Lose the join reply — kill the network as `POST /v1/auth/join` is sent — then
    restore it and retry the same ticket with the same address inside two minutes:
    the answer is `200` with `Idempotency-Replay: true` carrying the first
    attempt's session and tokens, the roll shows one application, the ticket has
    consumed one place, and the phone lands on the Waiting screen. Repeat with the
    retry after the window: the answer is `409 EMAIL_IN_USE`, the app says the
    attempt may already have gone through and points at the coordinator rather
    than claiming a row or an approval (9.7), and still only one place has been
    consumed (§16.46 rule 4).
45. Lose the register reply — kill the network as `POST
    /v1/auth/access-requests/{id}/register` is sent — then restore it and resubmit
    the same body with the same request token inside two minutes: the answer is
    `200` with `Idempotency-Replay: true` carrying that registration's session and
    tokens, the roll shows one person with one active membership, the device list
    shows one session, and the phone lands in the app rather than back on the form.
    Repeat with the retry after the window: the answer is `409 EMAIL_IN_USE`, the
    app shows 9.5's message and points at the coordinator for a code, and the roll
    and the device list still show one of each (§16.49 rule 6).
46. Lose the collected session — sign a device in through a ticket, let the
    administrator approve it, and kill the network as `POST
    /v1/auth/access-requests/{id}/session` answers — then restore it and resubmit
    the same request token inside two minutes: the answer is `200` with
    `Idempotency-Replay: true` carrying that collection's session and tokens, the
    device list shows one session, and a sweep run at that moment leaves the
    request row where it is. Repeat with the retry after the window: the answer
    is `403 SIGN_IN_CLOSED`, the app returns to the entry screen with "they could
    not let this phone in — ask for a code", and the device list still shows the
    one session (§16.47 rule 6). Run a sweep a day after the approval and confirm
    the row is gone (§16.40 rule 4).
