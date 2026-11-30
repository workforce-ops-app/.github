# Decision records

**In short:** a short record of each significant decision: what we chose, why, and what we gave up. When someone asks "why is it done this way?", the answer should be here.

New records start from [`../templates/decision.md`](../templates/decision.md) and take the next number. Records are never deleted; a decision that changes gets a new record, and the old one is marked *Superseded by NNNN*.

| # | Decision | Status |
|---|---|---|
| [0001](0001-record-decisions.md) | Record decisions as numbered files | Accepted |
| [0002](0002-repository-layout.md) | Separate backend and frontend repositories plus a shared `.github` repository | Accepted |
| [0003](0003-same-origin-deployment.md) | Serve frontend and API from one origin behind a reverse proxy | Accepted |
| [0004](0004-backend-feature-modules.md) | Organize the backend by feature module | Accepted |
| [0005](0005-frontend-multi-page-vanilla-js.md) | Multi-page frontend with plain ES modules and no build step | Accepted |
| [0006](0006-branching-and-promotion.md) | `main` → `production` with squash merges into `main` | Accepted |
| [0007](0007-review-integration-branch.md) | Automatically rebuilt `review/integration` branch | Accepted |
| [0008](0008-ci-pipeline-and-report.md) | Shared CI pipeline with a single PR report comment | Accepted; PR format rules made warnings by 0037 |
| [0009](0009-ci-bypass-policy.md) | Bypasses allowed but discouraged, justified, and followed up | Accepted |
| [0010](0010-runtime-versions.md) | Python 3.13, MySQL 8.4 LTS, Node.js 22 LTS | Accepted; Node.js superseded by 0033 |
| [0011](0011-dependency-updates-and-pinning.md) | Dependabot updates and SHA-pinned actions | Accepted |
| [0012](0012-extensibility-patterns.md) | Extension points for features not yet planned | Accepted |
| [0013](0013-documentation-structure.md) | Four documentation categories, docs in the same PR | Accepted |
| [0014](0014-markdown-issue-templates.md) | Markdown issue templates instead of issue forms | Accepted |
| [0015](0015-public-repositories.md) | Public repositories with private vulnerability reporting | Accepted |
| [0016](0016-tenant-isolation.md) | Keep companies separate in one shared database | Accepted |
| [0017](0017-scoped-role-assignments.md) | Attach scope to each role assignment | Accepted |
| [0018](0018-audit-log-chains.md) | Per-company audit chains sealed with HMAC-SHA256 | Accepted |
| [0019](0019-uuidv7-ids.md) | UUIDv7 primary keys | Accepted |
| [0020](0020-status-over-deletion.md) | Change status instead of deleting records | Accepted |
| [0021](0021-time-handling.md) | Store moments in UTC, schedule in the workplace's time zone | Accepted |
| [0022](0022-sqlalchemy-and-alembic.md) | SQLAlchemy 2.0 and Alembic for database access | Accepted |
| [0023](0023-feature-tiers-and-audit-schedule.md) | Feature tiers and security audit schedule | Accepted; midterm scope narrowed by 0036, final demo scope by 0038 |
| [0024](0024-authorization-model.md) | Authorization model: permissions, reporting lines, and escalation rules | Accepted |
| [0025](0025-sensitive-actions-and-security-settings.md) | Safeguards for sensitive actions and "stricter only" company security settings | Accepted |
| [0026](0026-api-conventions.md) | API conventions | Accepted |
| [0027](0027-authentication-and-sessions.md) | Authentication, sessions, and onboarding | Accepted; company sign-up changed by 0038; password-only sign-in accepted in 0040 |
| [0028](0028-backup-and-recovery.md) | Backup and recovery | Accepted |
| [0029](0029-request-approval-routing.md) | Request approval routing | Accepted |
| [0030](0030-security-study-method.md) | Security study method | Accepted |
| [0031](0031-demo-environment-and-data.md) | Demo environment, demo data, and logging | Accepted; error logging refined by 0035 |
| [0032](0032-delegation-limits.md) | Delegation limits: role editing, same-level grants, owner changes, and account changes | Accepted |
| [0033](0033-nodejs-24.md) | Node.js 24 LTS for frontend tooling | Accepted |
| [0034](0034-database-driver-ids-and-local-layout.md) | Synchronous SQLAlchemy with PyMySQL, `uuid6` for IDs, and the local run layout | Accepted |
| [0036](0036-midterm-scope-schedules.md) | Midterm demo: schedules on the security pieces it needs | Accepted |
| [0035](0035-logging-unexpected-errors.md) | Logging unexpected errors: an error ID and location, full details only in development | Accepted |
| [0037](0037-pr-format-rules-warn.md) | PR format rules warn instead of failing CI | Accepted |
| [0038](0038-final-demo-scope.md) | Final demo scope: five web features, the security study kept | Accepted; four items moved to stretch by 0039 |
| [0039](0039-final-target-and-cuts.md) | Finish the demo and the report by Dec 8, and move four items to stretch | Accepted |
| [0040](0040-password-only-sign-in.md) | Password-only sign-in for this project, with the controls that make up for it | Accepted |
