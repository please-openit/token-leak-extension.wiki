# Info : Authorization_code flow

This flow is a replacement of [https://github.com/please-openit/token-leak-extension/blob/master/recommandations/danger/implict_flow.md](implicit flow). It uses an authorization code which can be used only once, during only a few seconds after delivery.

[https://tools.ietf.org/html/rfc6749#section-1.3.1](https://tools.ietf.org/html/rfc6749#section-1.3.1)

After, the authorization_code is exchanged for an access_token using a POST request to the authentication server.