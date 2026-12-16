# Agent Instructions

Instructions for AI agents and assistants working in this repository.

## Source of truth

- `DESIGN_DOC.md` is the only source of truth. It currently records decisions `D-001`–`D-092`, the decision register in `§12`, the outstanding-decisions list at the head of `§15`, and detailed rules and shapes in `§16`.
- `CLIENT_REQS.md` is the mobile app checklist. Where it differs, the design doc wins.
- `README.md` is a generated summary that may lag behind the design doc. Where it differs, the design doc wins.
- `specs/hourly-v1.yaml` is the OpenAPI 3.2.1 contract.
- `specs/rules.md` has one contract rule: field names are camelCase.
- `specs/routes.pdf` is an ignored reference PDF, not a source of truth.
- If the spec or client docs conflict with the design doc, fix those files to match it. If the design doc contradicts itself, report the conflict. Do not choose silently unless the user asks.
- Do not invent contract decisions. If the design doc does not decide a shape, mark it open with a `description` starting `Open:` on the schema, parameter, or operation, and cite the section. Remove the note only when the design doc settles it. Do not add vendor extensions.

## Project status and tooling

- The project is in the design phase. `src/` and tests do not exist yet, so `dev`, `start`, `build`, `type-check`, `test`, `test:run`, and `coverage` cannot run until code exists. Do not assume an implementation exists.
- Chosen stack: TypeScript, Node.js 22 (`.nvmrc`: `v22.20.0`), Express 5, PostgreSQL, Vitest, ESLint 10 with typescript-eslint, Prettier.
- `package.json` sets `"type": "module"`, but `tsconfig.json` sets `"module": "commonjs"` and targets ES2020. Confirm or resolve this before writing code.
- Use only libraries and tools the project already uses. Do not add dependencies unless asked.

## Repository map

- `DESIGN_DOC.md` — decision record and specifications (about 12,200 lines; `§16` runs through `16.59`).
- `CLIENT_REQS.md` — client requirements and acceptance checks.
- `specs/hourly-v1.yaml` — the `/v1` OpenAPI spec (42 path items, 48 operations).
- `specs/rules.md` — contract drafting rules.
- `specs/routes.pdf` — reference PDF, ignored by git; do not rely on it unless asked.
- `tools/check-design-doc.mjs` — structural checker for the design doc.
- `README.md` — summary; may lag behind the design doc.

## Working rules

- Read the relevant files before editing. Do only what the user asked for. A question gets an answer, not a change.
- Do not create extra files, docs, tests, or configuration unless asked. Prefer editing existing files.
- Keep diffs small and scoped. Do not refactor or polish unrelated work.
- Preserve the user's existing files, branches, credentials, configuration, and uncommitted changes.
- Ask only when blocked on information you cannot find. Otherwise choose reasonably, say what you chose, and continue.
- Stay inside the project folder. Do not read files outside it unless the user gives the path.
- Put temporary files in the system temp folder, not the repository. Remove them when done.
- Never commit secrets, tokens, `.env` files, or credentials. Never write credentials into logs or chat.
- Do not write tests for routine doc or spec changes. Do not edit `package-lock.json` by hand; use npm when dependencies change.

## Design doc rules

- `§16` is append-only. New sections take the next number at the end; section numbers never decrease or get reused.
- Record amendments in place with the date and the decision that made them. Do not silently rewrite older decisions.
- New decisions use the next `D-###` ID in a new `§16` section and are added to the list in `§12`. Decision IDs from `D-035` onward have no gaps, and every cited `D-###` and `§x.y` must exist.
- Keep enforced counts aligned: audit actions, entity types, notification types, performance and uniqueness indexes, unauthenticated routes, and registered error codes.
- When a decision changes a field, route, response shape, error code, or rule, update every file that describes it: `DESIGN_DOC.md` (including examples, table rows, and related counts), `CLIENT_REQS.md`, `README.md`, and `specs/hourly-v1.yaml`.

## Contract invariants

These are reminders. Check the cited sections before changing a shape.

- Every route starts with `/v1`. The nine unauthenticated routes are listed in `§16.23` rule 1; other routes require a bearer access token.
- Errors use the `ErrorResponse` envelope with a machine-readable `code`. Clients branch on `code`, not `message` (`§16.4`).
- Lists use `{items, nextCursor, pageSize}` with no total. The cursor is bound to the collection and filters (`§16.5`, `§16.21`).
- Mutations return the changed resource: `201` + `Location` on create, `200` on other writes, `204` only when nothing remains. Replays return `200` + `Idempotency-Replay: true`. No mutation returns counts (`§16.22`).
- Resource writes use a client-minted UUID and an integer `version`. A stale write is `409 VERSION_MISMATCH` with `details.changedFields` and the current resource (`§16.16`, `§16.28`).
- Entries have four `approvalStatus` values. Entry deletion uses `deletedAt`, `deletedBy`, and `deleteReason`, not a status (`§16.25`, `§16.30`).

## OpenAPI spec rules

- Use OpenAPI 3.2.1 and JSON Schema 2020-12.
- Nullability is `type: [string, 'null']`. Do not use `nullable: true`.
- Field names are camelCase.
- Include only routes the design doc decides. Do not invent routes, parameters, or response shapes.
- `operationId` values are not assigned yet. Redocly reports 48 `operation-operationId` warnings; accept them unless the user asks to add names.
- OpenAPI forbids two path templates that differ only by parameter name. The join-ticket read and delete share one path item, and each operation says which key it takes. Keep that pattern.
- When changing a route or schema, re-check it against the design doc and client requirements. Also check the spec's descriptions against its schemas and responses.

## Checks

Run the smallest check that covers the change. For doc or spec text changes, a parse or a read is usually enough. Do not run broad test suites, audits, or browser checks unless asked or a specific risk needs them.

```bash
npx --yes js-yaml specs/hourly-v1.yaml > /dev/null
npx --yes @redocly/cli@latest lint specs/hourly-v1.yaml
npm run check:docs
```

- YAML parse: exit code 0.
- Redocly: "valid", 0 errors, and 48 pre-existing `operationId` warnings.
- Design doc check: 0 problems. The design doc checker checks structure and counts only. It does not check the OpenAPI spec against the design doc.

When application code exists, use the project scripts as needed: `npm run type-check`, `npm run lint`, `npm run test:run`, `npm run build`. If a check fails, fix the cause. Do not weaken checks or hide errors.

## Git and commits

- Do not commit, stage, push, reset, amend, force-push, deploy, or discard changes unless the user asks.
- Stage only the files that belong to the requested change.
- Commit messages: short imperative subject; body states why in one or two sentences.
- Every commit message you draft must include attribution to the AI agent, even when the user will run the commit themselves, unless the user explicitly says not to:

```text
🤖 Generated with Codebuff
Co-Authored-By: Codebuff <noreply@codebuff.com>
```

## Safety and environment

- Never use `sudo`. Ask the user for admin access only when needed.
- Do not run commands that are hard to undo unless the user asks.
- Do not change database data or send email or messages unless asked.
- Do not move the mouse, send key presses, switch windows, or close or restart the user's apps unless asked.
- On a Windows checkout, the shell is Git Bash. Use POSIX syntax and forward slashes in paths.
- Background servers must bind to `127.0.0.1`, never `0.0.0.0`. Check their logs.

## Communication

- Write briefly and in plain English. Use short sentences and the active voice.
- In the final message, say what changed first. Report what you checked, what failed, and what you could not verify.
- Do not claim behaviour you did not observe. A build, lint, or parse proves only that check.
- If the user asks for a commit message, provide one that follows the Git rules above.
