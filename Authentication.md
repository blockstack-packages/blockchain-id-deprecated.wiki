### Auth UX Overview

1. Alice views a login form on a site or app and types in her username
1. Alice clicks "log in"
1. Alice gets a login request outside of the site or app (according to her preferences)
1. Alice approves the login request
1. Alice is logged in

### Auth Request Types

#### OAuth-style Redirects

Alice is redirected to her auth provider (which she specified in her profile information) then approves the request, then is redirected back to the app and logged in.

#### Deep-linking On Mobile

Alice is deep-link redirected to her auth app. She then approves the request on her app and gets deep-link redirected back to the original app and logged in.

#### Push Notifications

Alice receives a push notification on the auth app on her device. It is routed through her auth provider which powers the push notifications for her auth app. She reviews the auth request, approves it, and is logged in.

#### Desktop Login w/ Browser App

If the app requires no data, Alice is simply logged in. Otherwise, Alice is shown a view where she approves the request and is logged in.

#### Manual Signatures

Alice is presented with a challenge message to sign. She signs it in her bitcoin wallet and then pastes it in the field and clicks enter.

*Note: this is included mainly to demonstrate that the auth request handling could be done manually, in a similar fashion to http://bitid.bitcoin.blue/login.*

### Auth Mechanics

1. the app with auth (the protected app) loads a library that generates the login form
1. the user types the username into the form and clicks submit
1. the library issues a call to the blockchain for the user's preferred auth type and auth details
1. if the auth type is "OAuth" and an auth URL is specified, an OAuth redirect is initiated and the user is taken to their auth page to receive the auth request
1. if the auth type is "notification" and an auth URL is specified, the library issues a POST request to the auth URL and the auth request is routed to the user via an app push notification on their mobile device
1. the user reviews the auth request on an app/site (the signing app) and confirms or denies the request, signing an appropriate message to prove the action chosen
1. the user's signing app then delivers the response to the protected app's request (the auth request includes instructions for return delivery, e.g. a POST request to a given response URL)
1. the protected app, connected via web sockets to a server receiving the POST requests, receives the response to the auth request
1. the protected app analyzes the auth response - if it includes an affirmation message that was signed by a private key that corresponds to one of the public keys listed in the user's profile, then the user is logged in - otherwise, the user is denied entry

### Verifying Auth Requests

1. the signing app reviews the signed auth request and determines the public key of the signer
1. the signing app looks up the public key in the blockchain and determines the identity of the app that corresponds to that public key
1. the signing app shows the user the profile information associated with the public key (including the name of the app and the app's image) in order to give user confidence in the app that it's about to log into

### Verifying Auth Responses

1. the protected app reviews the signed auth response and determines the public key of the signer
1. the protected app looks up the username of the original user that attempted to log in and checks to make sure that the signing public key is one of the user's authorized keys
1. the protected app briefly displays the user's digital passport to demonstrate to the user that he/she was properly authenticated and the app knows who he/she is
1. the protected app logs the user in