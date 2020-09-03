This is intended to be an up-to-date reference for our deployment procedures.

## Quick reference

A deployment typically follows this pattern:

1. Look at a diff (in most cases [this should do](https://github.com/Iridescent-CM/technovation-app/compare/production...qa)), scan for correctness and extra steps needed
2. Any pre-deployment config changes or actions
3. `git checkout qa`
4. `git pull`
5. `heroku pg:backups capture DATABASE_URL -a technovation`
6. `bundle exec rails release [major|minor|patch]`
7. Wait for [CI](https://app.circleci.com/pipelines/github/Iridescent-CM/technovation-app)
8. Do any final post-deployment config changes or actions
9. Update Huboard

## Details

### Look at a diff

I like to sanity-check the deployment by comparing `production` against `qa` somehow (in Github or git) and checking that diff against the tickets ready for deployment in Huboard. Look for things like config you need to add, config you can remove, scheduled jobs you need to set up, etc.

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
