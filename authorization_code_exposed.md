# Danger : Authorization_code exposed

[https://www.oauth.com/oauth2-servers/server-side-apps/authorization-code/](https://www.oauth.com/oauth2-servers/server-side-apps/authorization-code/)

When an authorization_code is retreived in a redirect_uri, we have to exchange this code for an access_token with a POST request. This operation is called "authorization_code exchange". During this exchange, the authorization_code is invalidated, it can be used only once.
So, after "authorization_code exchange" we are in a "secure" environment.

If the authorization_code is sent before exchanged, it represents a potential session leak if someone else exchange this code for an access_token.

Nobody except the application needs to know the authorization_code before exchange

## Recommendation

Never send an authorization_code.