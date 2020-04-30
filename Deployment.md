This is intended to be an up-to-date reference for our deployment procedures.

## Quick reference

A deployment typically follows this pattern:

1. Look at a diff (in most cases [this should do](https://github.com/Iridescent-CM/technovation-app/compare/production...qa)), scan for correctness and extra steps needed
2. Any pre-deployment config changes or actions
3. `git checkout qa`
4. `git pull`
5. `git push --dry-run --all`
6. Clean up branches you don't want pushed during the deployment, e.g. `git branch -D 123-my-feature`
7. `heroku pg:backups capture DATABASE_URL -a technovation`
8. `bundle exec rails release [major|minor|patch]`
9. Wait for [CI](https://app.circleci.com/pipelines/github/Iridescent-CM/technovation-app)
10. Do any final post-deployment config changes or actions
11. Update Huboard

## Details

### Look at a diff

I like to sanity-check the deployment by comparing `production` against `qa` somehow (in Github or git) and checking that diff against the tickets ready for deployment in Huboard. Look for things like config you need to add, config you can remove, scheduled jobs you need to set up, etc.

### Cleaning up local branches

*Note*: having to do this is silly, and a good improvement would be figuring out how to get rid of this step.

In GitHub, we try to delete branches when we're done with them. The `release` task does a `git push --all`, which can sometimes push branches that were deleted from GitHub but still live in your local environment. This is not a big problem, but it's a minor pain and I've taken to doing a dry-run and using the opportunity to clean up my local branches to more closely resemble GitHub. 

However, **don't delete your local branches blindly**. If you have a work in progress, or a spike branch, or anything you want to keep, I think it's better to just let that get pushed up to GitHub.

### Capture a backup

Capturing a backup right before deployment is probably smart, especially if it involves migrations. The backup should automatically be timestamped, so it's probably possible to connect it to a particular deployment chronologically if we needed to in order to roll back or something. We have not done many rollbacks.

### The release task

The `release [major|minor|patch]` task does a bunch of stuff, but it's handy for updating and pushing both `qa` and `production` to CI. The `production` branch on CI will deploy to production on success. Choose which type of release you're doing with these guidelines:
* A patch release for bug fixes and small updates in between new features
* A minor release for entirely new features
* A major release on the last release before opening registration every season

### Wait for CI

Now you need to babysit the CI build and make sure it passes. If not, you need to address it. 

### Config changes or actions

Make sure any new config is set if that wasn't done beforehand, old config gets removed where appropriate, jobs get scheduled, etc. These things are easy to forget and not captured in an automated way right now, so take care with them. 
