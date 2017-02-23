# Welcome to the MIDAS Accounts Wiki!

## MIDAS Accounts

This project consists of the centralized web services that can be used by other MIDAS-Network applications. It is a Java web application based on Spring Boot, Spring Security, Thymeleaf, Maven, and use Auth0 (http://auth0.com).

## Current implementation

An overview of the protocol (defined by Auth0 in [https://auth0.com/docs/protocols#oauth-server-side](https://auth0.com/docs/protocols#oauth-server-side)) is shown in the below picture:

![Midas Accounts Overview](https://camo.githubusercontent.com/e7de1a64b8c89476188f02c63f0a94e41bd04e2d/68747470733a2f2f646f63732e676f6f676c652e636f6d2f64726177696e67732f642f31525a594b78624f354c4d336642684c386873352d776566556b774467506f2d6c4f756f48574264633052492f7075623f773d37393326683d343337)

(For this example the app will be deployed with `/dev` as context and 9000 as port)

1. Authorize: The Auth0 script, `lock.js` ([https://github.com/auth0/lock](https://github.com/auth0/lock)), in [auth0Login.html](https://github.com/midas-isg/midas-hub/blob/master/src/main/resources/templates/auth0Login.html) prompts the user to sign in. After the user chooses an identity provider (e.g. Google, Facebook), `lock.js` sends an authorization request to Auth0.

2. Authenticate: Next, Auth0 redirects the user to the identity provider to authenticate the user. This step may be skipped if the user is already signed in with the provider.

3. Code: If the user is authenticated, Auth0 will redirect to the URL provided as the `callbackURL` field in [auth0Login.html](https://github.com/midas-isg/midas-hub/blob/master/src/main/resources/templates/auth0Login.html) ([http://localhost:9000/dev/callback](http://localhost:9000/dev/callback)) with `code` and `state` as query parameters.

4. Code: Then the `doGet` method of the configured servlet, `Auth0ServletCallback` (`com.auth0::auth0-servlet`), handles the redirection.

5. Get Access Token: The method fetches the token and the user profile from Auth0 and stores them into the HTTP Session. The browser will be redirected to the configured URL ([http://localhost:9000/dev/auth0](http://localhost:9000/dev/auth0)) by the `redirectCallback` Bean handled by method `processAuth0Login` of class `Auth0LoginController`. The method saves the user profile as `Auth0User`. This `Auth0User` is used as ModelAttribute in other Controllers. Finally, it redirects to [http://localhost:9000/dev/terms](http://localhost:9000/dev/terms).

## Instructions

### Development

#### Downloading source code

`$ git clone https://github.com/midas-isg/midas-hub`

#### Running the application

Run `Application.main` just as a Java application.

## Deployment

### Start

1. Download the source code (see [Downloading source code](https://github.com/midas-isg/midas-hub/wiki#downloading-source-code)).

2. Run `./start.sh`.
(If this is the first run, it _will_ fail because the previous step forces you to override the application properties, so
edit the `config/application.properties` file to match auth0.com and your application settings.)

3. Run `./start.sh` again.
