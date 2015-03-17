### Auth UX

1. Alice views a login form on a site or app and types in her username
1. Alice clicks "log in"
1. Alice gets a login request outside of the site or app (according to her preferences)
1. Alice approves the login request
1. Alice is logged in

#### Auth Requests with OAuth-style Redirects

Step 3 above involves Alice getting redirected to her auth provider (which she specified in her profile information) then approving the request, then getting redirected back to the app.

#### Auth Requests with Deep Linking On Mobile

Step 3 above involves Alice getting deep-link redirected to her auth app. She then approves the request on her app and gets deep-link redirected back to the original app and logged in.

#### Auth Requests with Push Notifications

Step 3 above involves Alice receiving a push notification on the auth app on her device. It is routed through her auth provider which powers the push notifications for her auth app.
