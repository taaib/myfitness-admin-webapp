# myfitness-admin-webapp

Internal ops console for MyFitness/Uppra. **Status: scoped 2026-11-22, backend prerequisites live
since 2026-12-05, application build deferred by the owner on 2026-12-09 — no application code
yet.** This repository holds the scaffold, the governing spec and the build-start checklist below.
Decisions are registered in `myfitness-api-backend/docs/decisions/README.md` (entries 89 and 90).

## Scope (v1)

The OTP admin console only:

- Look up an account by uid or email.
- See OTP status: enabled/disabled, enrollment date, email at enrollment, backup codes remaining,
  trusted-device count and last trust date, plus account email, verification and last sign-in.
- Disable OTP — identity-checked, mandatory reason, audit row (actor, target, before/after,
  timestamp); the user must re-enroll afterwards.
- Revoke one trusted device or all of them — mandatory reason, audit row.
- View the recent audit rows for the account.

Never in the UI: displaying, recovering or resetting codes or backup codes. Regeneration happens only
from the user's own verified session.

Out of scope for v1: entitlements and the wider ops console (those stay on the Retool/RBAC path per
Decision 18), admin email change, bulk actions, non-English copy.

## Spec

[`docs/email-otp-second-factor.md`](docs/email-otp-second-factor.md) — the cross-surface OTP spec,
mirrored from `myfitness-webapp/docs/email-otp-second-factor.md`. The Phase 4 section is this
app's functional spec. Where the two copies disagree, the `myfitness-webapp` copy wins and this
one is re-synced.

## Access

- Sign in with Google only.
- Every callable enforces the existing `ops_staff` claim server-side (`canAdministerOtp` in
  `myfitness-api-backend/src/domain/otp.ts`); the client checks the claim only for routing.
- A staff account gets `ops_staff` set through the Admin SDK (one-off, documented script); the claim
  appears after a fresh sign-in. No self-service and no UI for it.

## Planned stack

- Next.js App Router + TypeScript + Tailwind, deployed on its own Firebase App Hosting backend in
  `myfitness-test` (mirrors the trainer webapp's pipeline).
- Firebase web SDK for sign-in only; no direct Firestore access. All reads and writes go through
  callables behind one BFF route (`status` / `disable` / `revoke`) that forwards machine failure
  codes only — upstream prose never reaches the browser.

## Backend prerequisites

Deployed in `myfitness-test` on 2026-12-05, backend PR #97 (contract **0.21.0** published):
`adminGetOtpStatus`, `adminDisableOtp` and `adminRevokeTrustedDevices`
(`AdminGetOtpStatusRequest/Response`, `AdminOtpDevice`, `AdminOtpAuditRow`), plus the six
coach-facing OTP callables (contract 0.17.0) and the `auditLogs` composite index
(target ASC + `at` DESC). `adminGetOtpStatus` takes exactly one of `uid`/`email`, answers
`not-found` for an unknown account and never returns hashes or codes. The Phase 4 section of the
spec is the functional contract for this app; what remains is the application itself.

## Starting the build

The checklist for turning the scaffold into the console — all of it is dictated by the spec's
Phase 4 section and the decisions register; none of it overrides them.

1. **Scaffold.** Next.js App Router + TypeScript + Tailwind, English-only (no locale machinery).
   Follow `myfitness-webapp` conventions where they transfer: `'use client'` pages behind one BFF
   route, no direct Firestore access from the browser.
2. **Contract pin.** `@taaib/contract` **0.21.0** (published). GitHub Packages auth for the
   `@taaib` scope in local installs and CI (`NODE_AUTH_TOKEN` from `GH_PKG_TOKEN`).
3. **Sign-in.** Firebase web SDK, Google only. Route on the `ops_staff` claim; the server enforces
   it again on every callable — a client-side check alone is not a gate.
4. **BFF.** One route (spec names it `/api/otp-admin`) with closed actions `status | disable |
   revoke`. Forward machine failure codes only — `unauthorized`, `forbidden`, `not-found`,
   `invalid`, `unavailable`, `failed` — and never upstream prose.
5. **Screens.** `/signin`, `/` account lookup (uid or email), `/accounts/[uid]` detail. Disable and
   revoke dialogs take a mandatory reason (≤500 characters) and state the consequence; destructive
   buttons are red and right-aligned. No screen ever displays, recovers or resets codes or backup
   codes.
6. **Provisioning.** A one-off Admin SDK script sets `ops_staff`; the claim appears after a fresh
   sign-in. Document the script (and how to run it) in this README when it exists — the spec
   requires that.
7. **Hosting and CI.** Its own Firebase App Hosting backend in `myfitness-test` (europe-west4),
   with its own reCAPTCHA Enterprise key for App Check — monitoring first, enforce after a clean
   window. CI gate mirrors the webapp: PR lane runs lint/typecheck, unit and the security audit;
   the build runs on the push lane.
8. **Acceptance.** The spec's test plan: BFF unit tests for every mapped branch, plus an E2E pass
   with one staff account and one disposable target account covering lookup, disable, revoke one,
   revoke all, audit rows, and the `forbidden` path for a non-staff caller.

## Repository conventions

Branch model follows Decision 31 (`main` + long-lived `offset`, `offset` as the sole development
base) once development starts. Pushes, PRs and merges each need the owner's explicit go-ahead.
