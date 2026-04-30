## Technovation Girls
- Setup Technovation Girls app
    * GitHub repo: https://github.com/Iridescent-CM/technovation-app
    * For the most up-to-date ENV settings, copy them from the Heroku QA environment (make sure this is named `.env`)
    * [Import staging data](https://github.com/Iridescent-CM/technovation-app/wiki/Onboarding-Guide#how-to-import-stagingqa-data)
- Staging URL: https://technovation-qa.herokuapp.com/
- Production URL: https://my.technovationchallenge.org/

## Technovation Families
- Setup Technovation Families app
    * GitHub repo: https://github.com/Iridescent-CM/curiosity-machine
    * [Import staging data](https://github.com/Iridescent-CM/technovation-app/wiki/Onboarding-Guide#how-to-import-stagingqa-data)
- Staging URL: https://curiositystaging.herokuapp.com/
- Production URL: https://www.curiositymachine.org/

## Setup Accounts
- Google
  - Update email account to default to `technovation.org`
- 1Password
  - Invite from Kate Y
- Heroku
  - Setup the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)
- GitHub
- Slack
- Basecamp
- ZenBoard
- CircleCI

## Access
- Get added to:
  - GitHub organization
  - Heroku group
  - Basecamp groups
  - Slack
  - 1Password group
  - OOO calendar

## HR Stuff
- Benefits, direct deposit, etc.

### Training/Courses
- Reporter Training
- Security Awareness, and Privacy & Data Protection
- Data Security & Privacy
- Harassment & Discrimination Prevention

## Miscellaneous
- Meeting invites
- Email signature

## How to Import Staging/QA Data
- Download a backup of staging/qa data
    - Log in to Heroku
    - Click `technovation-qa` for Technovation Girls
    - Click `curiositystaging` for Technovation Families
    - Click "Heroku Postgres" add-on
    - Click "Durability" tab
    - Download a backup
- Run the following command to import the backup locally:
    - For Technovation Girls:
      - `pg_restore --verbose --clean --no-owner --host localhost --username postgres --dbname technovation-app_development ~/Downloads/yourbackupfile`
    - For Technovation Families:
      - `pg_restore --verbose --clean --no-owner --host localhost --username postgres --dbname cm_local ~/Downloads/yourbackupfile`