## Technovation Girls
- Setup Technovation Girls app
    * GitHub repo: https://github.com/Iridescent-CM/technovation-app
    * Get an env file from someone on the team (make sure to name/rename this to `.env`)
    * [Import staging data](https://github.com/Iridescent-CM/technovation-app/wiki/Onboarding---Agility/_edit#how-to-import-staging-data)
- Staging URL: https://technovation-qa.herokuapp.com/
- Production URL: https://my.technovationchallenge.org/

## Technovation Families
- Setup Technovation Families app
    * GitHub repo: https://github.com/Iridescent-CM/curiosity-machine
    * [Import staging data](https://github.com/Iridescent-CM/technovation-app/wiki/Onboarding---Agility/_edit#how-to-import-staging-data)
- Staging URL: https://curiositystaging.herokuapp.com/
- Production URL: https://www.curiositymachine.org/

## Technovation Girls WordPress
- Staging URL: http://technovation.staging.wpengine.com/
- Production URL: https://technovationchallenge.org

## Technovation Wordpress
- Production URL: https://technovation.org

## Setup Accounts & Get Access
- Heroku
- Slack
    - Roxana to invite
- ZenBoard
    - Roxana to invite
- CircleCI
    - Sigin with GitHub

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