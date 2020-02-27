# Danger : Access_token exposed

An access_token is a unique identifier for a user session. This token can be a UUID or a [JWT Token](https://tools.ietf.org/html/rfc7519).

This resource needs to be protected as much as you can. In this case, your access_token is exposed in a URL, so a browser can have it in its history.
[https://tools.ietf.org/id/draft-ietf-oauth-security-topics-12.html#browser_history](https://tools.ietf.org/id/draft-ietf-oauth-security-topics-12.html#browser_history).

The worst case is an access_token sent to an external server, this server can use the access_token and log in as the user (session theft).

Mostly use in webanalytics case. Sometimes, webanalytics Javascript libraries takes the "from" URI an encode with "url_encode" function. The access_token is sent with all context.

## Recommendation

Never send an access_token in URL.

> You should use POST rather than GET wherever possible, to avoid passing sensitive data to other locations via URLs.
[https://developer.mozilla.org/en-US/docs/Web/Security/Referer_header:_privacy_and_security_concerns](https://developer.mozilla.org/en-US/docs/Web/Security/Referer_header:_privacy_and_security_concerns)

It starts with :
- remove implicit flow, use authorization_code flow
- send access_token in Authorization header when you need to send it