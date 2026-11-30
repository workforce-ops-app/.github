# CI and the PR report

**In short:** every pull request runs the same set of checks. The results appear as one comment on the PR that updates with each push. A PR can merge only when the overall result is green. Bypassing a check is possible but discouraged, needs a written reason and the teammate's approval, and always leaves a record.

## The report comment

```
Workforce Operations Backend — CI Report
python · commit 1e39397 · run log

| Operation        | Status | Summary                          | Time  |
| pr-policy        | ✅     | title, branch, description …     | 0.4s  |
| secret-scan      | ✅     | no secrets found                 | 3.1s  |
| audit            | ✅     | no known vulnerabilities         | 6.2s  |
| format-check     | ✅     | 42 files already formatted       | 0.3s  |
| lint             | ✅     | All checks passed!               | 0.5s  |
| typecheck        | ✅     | Success: no issues found         | 4.9s  |
| unit-test        | ✅     | 6 passed · coverage 94%          | 1.5s  |
| migration-check  | ⏭️     | no alembic.ini                   | —     |
| …                                                                         |
Overall: ✅ 7 passed · 0 failed · 4 skipped
```

| Icon | Meaning |
|---|---|
| ✅ | passed |
| ❌ | failed: blocks merging |
| ⏭️ | skipped: the files it needs do not exist yet (the summary says which) |
| ⚠️ | failed but bypassed with a label |

Warnings (for example "no linked issue", "code changed but docs did not", or a title or description that does not follow the template) are listed under the table and do not block merging. The reviewer asks for those fixes instead.

## Operations

| Operation | Backend | Frontend |
|---|---|---|
| pr-policy | fails on: a PR from `review/*`, anything but `main` into `production`, a `Co-authored-by` trailer, a bypass label without justification. Warns on: title, branch name, template sections ([0037](../decisions/0037-pr-format-rules-warn.md)) | same |
| secret-scan | gitleaks over the full history | same |
| audit | pip-audit | `scripts/audit.js`: npm audit, failing on high and critical advisories except those in `audit-allowlist.json` ([below](#accepting-an-advisory-with-no-fix)) |
| format-check | ruff format | prettier |
| lint | ruff (includes security rules) | eslint (includes the XSS rule), Biome for CSS, html-validate |
| typecheck | mypy | tsc on JSDoc types |
| unit-test | pytest `tests/unit` | vitest |
| migration-check | one Alembic head; upgrade/downgrade on a fresh MySQL | not applicable |
| security-test | pytest `tests/security` (cross-tenant, escalation) | header/CSP checks |
| build | Docker image | Docker image (nginx) |
| integration-test | compose up, health check, pytest `tests/integration` | Playwright |

Each repository lists its operations in `ci.toml` at its root. An operation switches on by itself once the files in its `requires` list exist, so nobody has to remember to enable checks as the project grows.

## How it is wired

- `.github/workflows/ci.yml` in each repository calls the shared `reusable-ci.yml` from the `.github` repository.
- **The one required status check is `ci / overall`.** It fails if any operation failed.
- **Software bill of materials:** after the operations, the checks job writes a CycloneDX list of every package and keeps it as the run's `sbom` artifact ([dependencies](dependencies.md#software-bill-of-materials)). It is not an operation, so it is not in the report table.
- **Cancelling:** on a pull request, a newer run replaces an older one that is still going, since only the latest commit matters. Runs on `main`, `production`, and `review/*` are never cancelled. GitHub shows a cancelled run as a red X on the commit, and every commit on those branches should get a complete result.
- **Skipped is not failed:** on `main`, `pr-policy` and the report comment are skipped because there is no PR to check or comment on. GitHub counts skipped checks as neutral, so the commit still shows green.
- `ci-comment.yml` posts the report as a PR comment after the run finishes. It runs separately so it can post even on Dependabot PRs, and it checks that the report belongs to the PR's current commit. Cancelled runs (replaced by a newer run, for example when labels are added) never post.
- `add-to-project.yml` in the frontend, the research repository, and this repository adds each new issue to the combined [project board](https://github.com/orgs/workforce-ops-app/projects/4) through the shared `reusable-add-to-project.yml`, skipping `post-merge-review` issues. The backend uses the board's built-in auto-add instead, since GitHub's free plan allows one per project.
- `sync-project.yml` in this repository runs `scripts/sync_project.py` every 30 minutes (and by hand from the Actions tab, with a dry-run option). It moves cards, fills a missing Tier, assigns pull request authors to the issues they close, and comments on pull requests that close no issue; the rules are in [the workflow guide](workflow.md#project-board). One run covers all four repositories. GitHub turns off scheduled workflows in a repository with no activity for 60 days; re-enable it from the Actions tab if that happens.
- **The `ADD_TO_PROJECT_TOKEN` organization secret** is used by both workflows. The built-in `GITHUB_TOKEN` cannot write to organization projects or to other repositories. It is a personal access token owned by an organization owner, available to this repository and the frontend, with:
  - organization **Projects**: read and write (moving cards, adding issues)
  - on all four repositories, **Issues** and **Pull requests**: read and write (assigning, comments), **Contents**: read (branches)

  A classic token needs the `project` and `public_repo` scopes instead. When the token expires, both workflows fail: new issues must be added by hand and the board stops updating until an owner replaces it.
- `deploy.yml` runs on pushes to `production`. Until a hosting target exists it builds the image and reports a dry run. Setting the repository variable `DEPLOY_ENABLED` to `true` switches to the real deployment step once one is written.

## Adding or changing a check

Edit `ci.toml` in the repository:

```toml
[[operation]]
name = "lint"                    # also the bypass label: bypass:lint
run = "ruff check ."             # {repo} expands to the repository root
requires = ["pyproject.toml"]    # skipped until these exist
pass_summary = "0 problems"      # optional; default is the last line of output
local = true                     # false = CI only
timeout_minutes = 15
```

**Summaries from the output.** Instead of a fixed `pass_summary`, an operation can pull values out of its output:

```toml
summary_patterns = ['(\d+) passed', 'TOTAL.* (\d+%)']   # regular expressions; first group of each
summary_format = "{0} passed · coverage {1}"           # how the values are shown
```

Coverage in the unit-test row is a map of what the tests ran, not a security score; see [testing](testing.md).

The summary cell shows `pass_summary` if set; otherwise `summary_format` filled with what `summary_patterns` found; otherwise the last line of output (also when any pattern is not found).

The report title uses a readable name for each repository (`DISPLAY_NAMES` in `scripts/ci_report.py`): Workforce Operations Backend, Workforce Operations Frontend, and Workforce Operations Shared Configuration.

A new operation name also needs a `bypass:<name>` label in `labels.yml`.

## Bypassing a check

Bypasses are **strongly discouraged** and are for cases like a broken third-party tool or a known false positive, not for merging failing code.

1. Add the label `bypass:<operation>` (for example `bypass:typecheck`).
2. Fill in **Bypass justification** in the PR description: what failed, why it is safe to merge anyway, and the follow-up issue.
3. The teammate's approval covers the bypass. They should comment that they agree.

The operation still runs. The report shows ⚠️ and the overall check can pass. `pr-policy` and `secret-scan` cannot be bypassed.

## Accepting an advisory with no fix

Sometimes the audit reports an advisory that no update can fix yet: the affected package has no patched release. A bypass label would turn the whole audit off for one PR and does nothing for `main`, so the frontend lists such advisories in `audit-allowlist.json` instead. The audit then accepts that one advisory and still fails on everything else.

Use it only when there is no fixed release and the vulnerable code cannot be reached by untrusted input (for example, it runs only in the test tools). Each entry is one exact advisory, and every field is required:

```json
{
  "id": "GHSA-xxxx-xxxx-xxxx",
  "package": "picomatch",
  "reason": "why it is safe to accept for now",
  "issue": "#81",
  "expires": "2026-12-17"
}
```

- `id` is the advisory, never a package name or a severity.
- `issue` is the issue that ends the exception: update the dependency and remove the entry once a fix ships.
- `expires` is at most 30 days ahead. On the day after, the audit fails again; renew it only with a new reason.
- The teammate reviews every change to the list, like any other code.

The audit prints each accepted advisory, and says when an entry is no longer needed.

## Emergency merges

If something must merge while the teammate is unavailable, an organization admin can use the ruleset bypass on the PR. GitHub logs every ruleset bypass.

After any merge with a `bypass:*` label or without an approving review, a workflow opens a **`post-merge-review`** issue for the teammate. That issue must be worked through like any other.
