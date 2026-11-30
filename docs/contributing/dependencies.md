# Dependencies

**In short:** Dependabot checks weekly for new versions of our libraries, Docker images, and CI actions, and opens pull requests for them. They are reviewed and merged like any other PR. Major upgrades arrive one at a time so they get proper attention. A known vulnerability in a dependency is fixed within a set time that depends on its severity, and every CI run keeps a list of every package we use.

## Pinned versions

| Component | Version | Changed by |
|---|---|---|
| Python | 3.13 | a decision (Dependabot does not move it) |
| MySQL | 8.4 LTS | a decision; Dependabot applies 8.4.x patches only |
| Node.js | 24 LTS (tooling only; [0033](../decisions/0033-nodejs-24.md)) | a decision |
| Python / npm packages | pinned in lock files | Dependabot |
| Docker base images | pinned tags | Dependabot, within the versions above |
| GitHub Actions | pinned to exact commit SHAs, with the version in a comment | Dependabot |
| pre-commit hooks | `rev:` in `.pre-commit-config.yaml` | `pre-commit autoupdate` (monthly, in a `chore(deps)` PR) |
| SBOM tool (`cyclonedx-bom`) | `SBOM_TOOL` in `reusable-ci.yml` | by hand, in the same monthly PR |

Actions are pinned to commit SHAs instead of tags like `@v7` because a tag can be moved to different code. This protects the supply chain.

## Dependabot configuration

Each repository has `.github/dependabot.yml`:

- **Schedule:** weekly on Monday.
- **Grouping:** minor and patch updates for an ecosystem arrive as one PR; major updates get their own PR.
- **Format:** titles are `chore(deps): …` (or `chore(deps-dev): …`) with labels `type:chore` and `area:deps`, so they pass `pr-policy`.
- **Ecosystems:** backend `pip`, `docker`, `docker-compose`, `github-actions`; frontend `npm`, `docker`, `github-actions`; `.github` `pip`, `github-actions`.

Dependabot security updates are also enabled; those PRs arrive whenever an advisory is published.

## Reviewing a Dependabot PR

1. Read the release notes Dependabot includes, especially for major versions.
2. Check the CI report. Dependabot PRs are exempt from branch-name, template, and docs rules, but every other check applies.
3. Approve and squash-merge. For a major upgrade that needs code changes, push the fixes to the Dependabot branch or close it and do the upgrade in a normal branch.

## Fixing vulnerable dependencies

A vulnerable dependency is found by the `audit` operation in CI (pip-audit in the backend, npm audit in the frontend), by a Dependabot security update, or by an advisory someone reads. The time to fix it is counted from the day it is first reported to us, by whichever of those comes first:

| Severity (the advisory's) | Fixed within |
|---|---|
| Critical | 2 days |
| High | 7 days |
| Medium | 30 days |
| Low | the next regular weekly update |

- **Fixed** means the patched version is merged into `main`. A Dependabot security PR counts as the fix once it merges; when it needs code changes, those are made on its branch or in a normal branch ([above](#reviewing-a-dependabot-pr)).
- **Each critical or high finding gets an issue** (`chore(deps): ...`, label `area:deps`) unless its Dependabot PR merges the same day, so its deadline is tracked.
- **When no fix exists yet**, or the vulnerable code cannot be reached from our application, the finding is an **exception**: it gets an issue that says why, the teammate's agreement in that issue, and a review date at most 30 days ahead. In the frontend the exception is also an entry in `audit-allowlist.json` with the same reason and expiry date, so the audit fails again when it expires ([CI: accepting an advisory with no fix](ci.md#accepting-an-advisory-with-no-fix)). The picomatch advisory in workforce-ops-app/workforce-ops-frontend#81 was handled this way until GitHub withdrew it.
- **Severity** is the one the advisory gives. When an advisory gives none, the teammate who finds it proposes one in the issue.

## Software bill of materials

Every CI run writes a **software bill of materials (SBOM)**: a list of every package the repository installs, with its exact version, in the CycloneDX JSON format. It is kept as the `sbom` artifact of the run (Actions tab, the run, **Artifacts**), so for any commit on `main` we can answer "do we use the package in today's advisory, and which version?"

- **Backend and this repository:** `cyclonedx-py environment` reads the Python environment the CI operations ran in (runtime and development packages). The tool is pinned in the workflow (`SBOM_TOOL` in `reusable-ci.yml`) and installed in a venv of its own, so it does not list itself. It is pinned there rather than in a requirements file so the step runs nothing from the shared checkout (a CodeQL rule); Dependabot cannot see that pin, so it is updated by hand with the monthly `pre-commit autoupdate`.
- **Frontend:** `npm sbom --sbom-format cyclonedx --package-lock-only` reads `package-lock.json`. The frontend's npm packages are build and test tools only; the nginx image ships none of them.
- The step is in the shared `reusable-ci.yml`, so every repository gets it without changes of its own. GitHub keeps artifacts for 90 days; the SBOM for an older commit can be made again from its lock files.

## Changing Python, MySQL, or Node versions

Write a decision record, then update the `ignore` rules in `dependabot.yml`, the Docker base images, the versions in the reusable CI workflow, and [local setup](local-setup.md) in one PR.
