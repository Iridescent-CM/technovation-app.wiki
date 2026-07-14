## Environments

| Environment    | Heroku app             | URL                              | How it deploys                                    |
| -------------- | ----------------------- | -------------------------------- | -------------------------------------------------- |
| **Preview**    | `technovation-preview`  | Heroku preview URL               | CircleCI auto-deploys on push to `preview`         |
| **QA**         | `technovation-qa`       | `technovation-qa.herokuapp.com`  | CircleCI auto-deploys on push/merge to `qa`        |
| **Production** | `technovation`          | `my.technovationchallenge.org`   | Manual via GitHub Actions (**Deploy Production**)  |

QA and preview deploys are defined in `circle.yml`. Production is **not** deployed by CircleCI or by pushing to a `production` branch.

## Development workflow (getting code to QA)

Before you can deploy to production, changes must reach `qa`:

1. Branch off `qa`: `feat/<issue>-<slug>`, `fix/<issue>-<slug>`, or `chore/<issue>-<slug>`
2. Open a PR targeting `qa`
3. After merge, CircleCI deploys to QA automatically (see [QA and preview deploys](#qa-and-preview-deploys))

## QA and preview deploys

These happen automatically via CircleCI after a successful build:

- Merge to `qa` → deploys to `technovation-qa`
- Merge to `preview` → deploys to `technovation-preview`

No manual action is needed beyond getting your changes onto those branches.

## Quick reference — production deploy

1. Confirm the intended commit is on `qa` and has passed review (see [Prerequisites](#prerequisites)).
2. [Review what will ship](#review-what-will-ship).
3. Complete [pre-deployment manual steps](#pre-deployment-manual-steps).
4. [Run the Deploy Production workflow](#run-the-workflow)
5. Wait for the workflow to finish (see [what the workflow does](#what-the-workflow-does-automatically)).
6. Complete [post-deployment steps](#post-deployment-steps).

### Review what will ship

Use either option below.

#### GitHub compare

Open a compare view between the latest production release tag and `qa`:

```
https://github.com/Iridescent-CM/technovation-app/compare/<latest-release-tag>...qa
```

Example (replace the tag with the current latest release):

```
https://github.com/Iridescent-CM/technovation-app/compare/7.20.3...qa
```

This shows the full commit list and file diff in the browser. Find the latest tag on [GitHub Releases](https://github.com/Iridescent-CM/technovation-app/releases).

#### Command line

```bash
git fetch origin --tags
git describe --tags --abbrev=0
git log --oneline $(git describe --tags --abbrev=0)..origin/qa
git diff $(git describe --tags --abbrev=0)...origin/qa
```

## Standard production deployment

### Prerequisites

- You have **write access** (or higher) on the `technovation-app` repository. The workflow blocks deploys from users without write access.
- The target commit is on `qa` (or is a specific branch, tag, or SHA you intend to deploy) and has passed review.
- The target commit has a **green CircleCI build** (`ci/circleci: build`). The workflow checks this before deploying.

### Pre-deployment manual steps

These are not automated. Do them before running the workflow.

**Database backup** (recommended before every production deploy):

Every production deploy runs `db:migrate` in the Heroku release phase (`Procfile`). A failed or destructive migration cannot be undone by redeploying old code — you need a database restore point.

```bash
heroku pg:backups:capture DATABASE_URL -a technovation
```

Verify the backup completed:

```bash
heroku pg:backups -a technovation
```

> Heroku may also run scheduled backups, but an on-demand capture taken immediately before deploy is the safest restore point.

### Run the workflow

1. Go to [Deploy Production workflow](https://github.com/Iridescent-CM/technovation-app/actions/workflows/deploy-production.yml).
2. Click **Run workflow**.
3. Fill in the inputs (see [Workflow inputs](#workflow-inputs) below; defaults are fine for a routine release from `qa`).

### Workflow inputs

| Input               | Default   | When to use                                                                                                                                                              |
| -------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **deploy_ref**       | `qa`      | Branch, tag, or SHA to deploy. Use `qa` for normal releases. Use a previous release tag (e.g. `7.20.3`) to roll back.                                                       |
| **version_bump**     | `patch`   | `patch` for bug fixes, `minor` for new features, `major` for large seasonal releases. Ignored when deploying an existing release tag or when `release_version` is set.     |
| **release_version**  | *(empty)* | Set an explicit version (e.g. `7.21.0`) to override `version_bump`. Must be greater than the latest tag and must not already exist.                                        |
| **dry_run**          | `false`   | `true` to run guard checks only — skips Heroku push, smoke test, tagging, and GitHub Release.                                                                               |

See [Version bump guidelines](#version-bump-guidelines) for help choosing a bump level.

### Version bump guidelines

| Bump      | Use for                                                                  |
| --------- | ------------------------------------------------------------------------ |
| **patch** | Bug fixes and small updates between features                             |
| **minor** | New features, backward-compatible changes                                |
| **major** | Large seasonal milestones (e.g. last release before registration opens)  |

### What the workflow does automatically

1. **Guard job**
   - Verifies the actor has write access on the repo.
   - Resolves `deploy_ref` to an exact commit SHA.
   - Requires a successful CircleCI build on that SHA.
   - Computes the next semantic version (or detects an existing tag for rollbacks).
2. **Deploy job**
   - Captures the current Heroku release version (for release-phase polling).
   - Force-pushes the resolved SHA to `technovation` on Heroku.
   - Waits up to **30 minutes** for the Heroku release phase to succeed.
     - Release phase runs: `db:migrate`, cache clear, asset clean, Airbrake deploy notification.
   - Runs an HTTP smoke test on `https://my.technovationchallenge.org/` (retries for up to 2 minutes).
3. **Release job**
   - Creates an annotated Git tag (e.g. `7.21.0`) on the deployed SHA.
   - Publishes a [GitHub Release](https://github.com/Iridescent-CM/technovation-app/releases) with generated release notes.
   - Skipped when redeploying an existing release tag (rollback case).

### Post-deployment steps

- Smoke-test critical user flows on production (login, registration, submissions, judging, etc.).
- Monitor [Airbrake](https://airbrake.io) and Heroku logs for errors after dynos restart.
- Notify relevant stakeholders if the release is user-visible.
- Update your project tracker — move tickets to Done.

## Rollback

To roll back production to a previous known-good release:

1. Find the last good release tag:

   ```bash
   git fetch origin --tags
   git tag -l | sort -V | tail -5
   ```

   Or browse [GitHub Releases](https://github.com/Iridescent-CM/technovation-app/releases).
2. [Run the Deploy Production workflow](#run-the-workflow) with:
   - **deploy_ref:** the release tag (e.g. `7.20.3`)
   - **version_bump / release_version:** leave defaults (ignored for rollbacks)
3. The workflow redeploys that exact commit. **No new tag or GitHub Release is created.**

> **Important:** Rolling back code does **not** undo database migrations. If a bad migration ran, you may need to restore from the pre-deploy backup (`heroku pg:backups:restore`) in addition to redeploying old code. Coordinate with the team before restoring a database.
