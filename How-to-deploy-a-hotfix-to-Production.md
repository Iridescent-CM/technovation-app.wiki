# How to deploy a hotfix to Production

A hotfix is an urgent production fix that cannot wait for the next regular release from `qa`. This guide covers how to prepare, deploy, verify, and roll back a hotfix using the [Deploy Production](https://github.com/Iridescent-CM/technovation-app/actions/workflows/deploy-production.yml) GitHub Actions workflow.

For standard (non-urgent) production releases, see the [Deployment Guide](https://github.com/Iridescent-CM/technovation-app/wiki/Deployment-Guide).

## When to use a hotfix

Use a hotfix when:

- Production is broken or severely degraded
- The fix is small and well-understood
- Waiting for the normal `qa` → production release cycle is unacceptable

Do **not** use a hotfix for large features, refactors, or changes that have not been tested on QA.

## Quick reference — hotfix deploy

1. [Identify the production baseline](#identify-the-production-baseline) and branch from the latest release tag.
2. [Implement the fix](#implement-the-fix) with tests.
3. [Open a PR](#review) and wait for green CircleCI.
4. [Port the fix to `qa`](#port-the-fix-to-qa) via a separate PR.
5. [Test on QA](#test-on-qa) if time allows.
6. [Capture a database backup](#capture-a-database-backup).
7. [Deploy to production](#deploy-to-production).
8. [Verify and clean up](#verify-and-clean-up).

If the hotfix fails, see [Rollback](#rollback).

## Prerequisites

- You have **write access** (or higher) on the `technovation-app` repository.
- The hotfix commit has a **green CircleCI build** (`ci/circleci: build`) before you deploy.
- You branch from the **latest production release tag**, not from `qa` (which may contain unreleased changes).

## Identify the production baseline

Find the release tag currently running in production:

```bash
git fetch origin --tags
git tag -l | sort -V | tail -5
```

Or check [GitHub Releases](https://github.com/Iridescent-CM/technovation-app/releases) for the latest tag.

Branch from that tag:

```bash
git switch -c fix/<issue-number>-<short-slug> <release-tag>
# Example:
git switch -c fix/6309-brute-force-protection 7.20.3
```

## Implement the fix

- Keep the change as small as possible — only what is needed to fix the production issue.
- Add or update tests that cover the bug.
- Avoid unrelated changes, refactors, or new features.

```bash
# ... make changes ...
git add <files>
git commit -m "fix(<issue-number>): <imperative description>"
git push -u origin fix/<issue-number>-<short-slug>
```

## Review

Open a PR for team review. Even under time pressure, a second pair of eyes on a production hotfix is valuable.

- Title: clearly indicate it is a hotfix (e.g. `[hotfix] fix brute-force protection bypass`)
- Description: what broke, what the fix does, how it was verified locally

Wait for **CircleCI to pass** on the hotfix commit before deploying. The production deploy workflow requires a green `ci/circleci: build` status on the exact commit being deployed.

## Port the fix to qa

The hotfix must also land on `qa` so it is not lost or reverted in the next regular production release.

Cherry-pick the hotfix commit onto a branch from `qa`:

```bash
git fetch origin
git switch -c fix/<issue-number>-<short-slug>-qa origin/qa
git cherry-pick <hotfix-commit-sha>
git push -u origin fix/<issue-number>-<short-slug>-qa
```

Open a PR targeting `qa`. You can open this PR while the hotfix PR is in review, but **do not skip it** — merge it before the next regular production release.

## Test on QA

If the hotfix can be reproduced on QA, merge the QA PR first (CircleCI auto-deploys `qa` → `technovation-qa`) and verify the fix there **before** deploying to production.

If the issue is production-only and not reproducible on QA, document that in the PR and proceed with extra care.

## Capture a database backup

Every production deploy runs `db:migrate`. Take a backup before deploying:

```bash
heroku pg:backups:capture DATABASE_URL -a technovation
```

Verify the backup completed:

```bash
heroku pg:backups -a technovation
```

## Deploy to production

1. Go to [Deploy Production workflow](https://github.com/Iridescent-CM/technovation-app/actions/workflows/deploy-production.yml).
2. Click **Run workflow**.
3. Set inputs:

| Input               | Value                                                                                      |
| ------------------- | ------------------------------------------------------------------------------------------ |
| **deploy_ref**      | Your hotfix branch name (e.g. `fix/6309-brute-force-protection`) or the exact commit SHA |
| **version_bump**    | `patch` (hotfixes are always patch releases)                                               |
| **release_version** | Leave empty                                                                                |
| **dry_run**         | `true` first if you want to validate guard checks without deploying                        |

4. Run again with `dry_run: false` for the real deploy.

The workflow will verify your access and CI status, push to Heroku, wait for the release phase, smoke-test production, and create a new patch version tag (e.g. `7.20.4`) with a GitHub Release. See the [Deployment Guide](https://github.com/Iridescent-CM/technovation-app/wiki/Deployment-Guide#what-the-workflow-does-automatically) for full details.

## Verify and clean up

**Verify on production:**

- Confirm the original issue is resolved.
- Smoke-test critical flows (login, registration, submissions, judging, etc.).
- Monitor [Airbrake](https://airbrake.io) and Heroku logs for new errors.
- Note the new release tag for your records.

**Clean up:**

- Merge or close the hotfix PR(s).
- Delete the hotfix branch(es) after the QA PR is merged.
- Notify relevant stakeholders if the issue was user-visible.
- Update the incident/ticket tracker.

## Rollback

If the hotfix made things worse:

1. [Run the Deploy Production workflow](https://github.com/Iridescent-CM/technovation-app/actions/workflows/deploy-production.yml) with **deploy_ref** set to the pre-hotfix release tag (e.g. `7.20.3`). No new tag will be created.
2. If a migration caused data issues, redeploying code alone is not enough. Restore the database from the pre-deploy backup:

   ```bash
   heroku pg:backups:restore <backup-id> DATABASE_URL -a technovation --confirm technovation
   ```

   Coordinate with the team before restoring — this affects live data.
3. Revert or fix the hotfix branch, and ensure `qa` does not contain the broken change.

See also the [Deployment Guide rollback section](https://github.com/Iridescent-CM/technovation-app/wiki/Deployment-Guide#rollback).