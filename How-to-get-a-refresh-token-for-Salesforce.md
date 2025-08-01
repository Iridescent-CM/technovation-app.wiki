### Steps to get the Consumer Key and Consumer Secret

- Log in to Salesforce 
- Click the circular avatar in the upper-right corner
- Then click "Switch to Salesforce Classic"

In Salesforce Classic:

- Click "Setup" (in the upper navbar)
- On the next page, under "Build":
  - Click "Create"
  - Click "Apps"
- On the next page, click "Technovation Girls Platform"
- On the next page, click "Manage Consumer Details"
- On the next page you'll see "Consumer Key" and "Consumer Secret"

Consumer Key corresponds to the ENV/Heroku config setting: `SALESFORCE_CLIENT_ID`

Consumer Secret corresponds to the ENV/Heroku config setting: `SALESFORCE_CLIENT_SECRET`

### Steps to get a Refresh Token

The steps below are for our sandbox, for production remove `test` from the URLs.

1. Visit this URL:

`https://test.salesforce.com/services/oauth2/authorize?response_type=code &client_id=INSERT_CONSUMER_KEY_HERE
&redirect_uri=https://login.salesforce.com`

Make sure to enter the Consumer Key into the URL.

2. Log in to Salesforce

You will get redirected, the address bar should have a URL like this:

`https://login.salesforce.com/?code=SOME_CODE_HERE`

Copy the `code` from the URL.

3. Run this curl command to get an access token and refresh token

```
curl --location --request POST 'https://test.salesforce.com/services/oauth2/token?client_secret=INSERT_CONSUMER_SECRET_HERE&client_id=INSERT_CONSUMER_SECRET_HERE&grant_type=authorization_code&redirect_uri=https%3A%2F%2Flogin.salesforce.com&code=INSERT_CODE_FROM_STEP_2_HERE'
```

The response should have a refresh token:


```
{
... 
"refresh_token":"SOME_REFRESH_TOKEN"
...
}
```

The refresh token corresponds to the ENV/Heroku config setting: `SALESFORCE_REFRESH_TOKEN`
