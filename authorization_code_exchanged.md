# Info : Authorization_code exchanged

[https://www.oauth.com/oauth2-servers/server-side-apps/authorization-code/](https://www.oauth.com/oauth2-servers/server-side-apps/authorization-code/)

When an authorization_code is retreived in a redirect_uri, we have to exchange this code for an access_token with a POST request. This operation is called "authorization_code exchange". During this exchange, the authorization_code is invalidated, it can be used only once.
So, after "authorization_code exchange" we are in a "secure" environment.

Now, it seams the authorization_code has been used and invalidated. The access_token returned by the POST request is a valid session.