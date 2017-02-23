## REGISTRATION
First, register the app with the MIDAS SSO Application Registration.

## AUTH0
Next, integrate Auth0 authentication into the app.

Documentation for Auth0 is provided by [auth0.com](https://auth0.com/docs)

## Redirect to MIDAS ACCOUNTS
Have the application redirect to the deployed instance of MIDAS ACCOUNTS with the included appropriate parameters whenever authentication is required.

## Handle Callback and Authentication
After a user is successfully authenticated MIDAS ACCOUNTS will direct the browser back to the specified callback URL of the application. The application must then handle the authentication by storing and checking the authentication token, permitted roles, and client ID returned by auth0.