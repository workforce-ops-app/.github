# 0040. Password-only sign-in for this project, with the controls that make up for it

- **Status:** Accepted
- **Date:** 2026-11-29

## In short
People keep signing in with a password only. Two-factor sign-in stays a stretch item and is listed as future work in the report. This is a known deviation from OWASP ASVS Level 2 (V6.3.3), accepted for this project because of the time left and because the controls below already make a guessed password hard to find and a stolen one limited in what it can do.

## Context
ASVS 5.0 V6.3.3 asks Level 2 applications for multi-factor authentication. NIST SP 800-63B revision 4 also treats password-only sign-in as its lowest assurance level (AAL1). The backend midterm audit recorded the gap as finding A4 (workforce-ops-app/.github#71): sign-in uses a password only, and no decision said why.

[0023](0023-feature-tiers-and-audit-schedule.md) put two-factor sign-in in the stretch tier when the project was planned, and [0039](0039-final-target-and-cuts.md) keeps the remaining time for the demo features, the three audits, and the report. A second factor would need an enrolment screen, recovery codes, a way for an administrator to reset a lost factor (through the one-time links of [0027](0027-authentication-and-sessions.md)), a second step at sign-in, and tests for each. That is several pull requests, each with review rounds, in the last week before the presentation.

## Decision
- **Password-only sign-in is accepted for this project.** The deviation is recorded in the backend audit (V6.3.3) and in the report's threats to validity, and two-factor sign-in is listed as future work.
- **What makes up for it**, all built and tested (details in the backend's [authentication](https://github.com/workforce-ops-app/workforce-ops-backend/blob/main/docs/architecture/authentication.md) page):
  - **Hard to guess:** at least 15 characters; a blocklist of common passwords and of passwords containing the company's or the person's name; nothing cut off or composed by rules ([0027](0027-authentication-and-sessions.md)).
  - **Guessing is slow:** lockouts after 5, 10, and 15 wrong passwords (15 minutes up to 1 hour each time), counted per account across sign-in, re-entry, and password changes; 20 sign-in attempts per minute per address. Every failure takes the same time, so a lock does not reveal that the account exists.
  - **A stolen database is expensive to crack:** Argon2id at about 0.5 s per guess.
  - **A stolen password does less:** sensitive actions ask for the password again within the last 5 minutes ([0025](0025-sensitive-actions-and-security-settings.md)); sessions end after 1 hour idle and at most 30 days; changing the password signs out every other device.
  - **A break-in can be seen:** every sign-in, failed sign-in, and lockout is in the audit log (`auth.signed_in`, `auth.sign_in_failed`, `auth.locked`); failed and locked password re-entries are also security events on the security page.
- **When to revisit:** if the project continues after the course, or if a real company uses it, two-factor sign-in (an authenticator app, or passkeys) comes before any other stretch item.

## Consequences
- The backend audit's V6.3.3 row stays a deviation rather than a pass, and it points here.
- The report states the deviation and its reasons in its threats to validity, as the [report plan](../project/report-plan.md) asks ("design choices such as the password policy").
- Someone who learns a person's password, for example by phishing or because it was reused elsewhere, can still sign in as them until the password is changed or an administrator deactivates the account. The online leaked-password check (stretch, 0027) would reduce the reused-password case and is also future work.

## Alternatives considered
- **An authenticator app (TOTP) before the final:** the usual second factor, but it needs enrolment, recovery codes, an administrator reset, and its own tests: several pull requests that do not fit before 2026-12-08 next to the audits.
- **Passkeys (WebAuthn):** phishing-resistant, but they need device support on every demo phone and laptop, and the same reset path as TOTP.
- **A code sent by email:** there is no email service in this project (0027).
- **Leave the gap unrecorded:** the audit would keep a failed requirement with no reason, and the report would have nothing to point to.
