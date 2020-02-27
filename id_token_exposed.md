# Danger : id_token exposed

An id_token contains user informations encoded in a [JWT Token](https://tools.ietf.org/html/rfc7519). It is part of openid connect.

[https://openid.net/specs/openid-connect-core-1_0.html](https://openid.net/specs/openid-connect-core-1_0.html)

This resource needs to be protected as much as you can. In this case, your id_token is exposed in a URL, so a browser can have it in its history.
[https://tools.ietf.org/id/draft-ietf-oauth-security-topics-12.html#browser_history](https://tools.ietf.org/id/draft-ietf-oauth-security-topics-12.html#browser_history).

The worst case is an id_token sent to an external server, this server can use the id_token and retreive personnal informations from it, with only base64_decode.

Mostly use in webanalytics case. Sometimes, webanalytics Javascript libraries takes the "from" URI an encode with "url_encode" function. The id_token is sent with all context.

## Recommendations

Never send an id_token in URL.

> You should use POST rather than GET wherever possible, to avoid passing sensitive data to other locations via URLs.
[https://developer.mozilla.org/en-US/docs/Web/Security/Referer_header:_privacy_and_security_concerns](https://developer.mozilla.org/en-US/docs/Web/Security/Referer_header:_privacy_and_security_concerns)

It starts with : 
- remove implicit flow, use authorization_code flow
- never send an id_token, it is only for a local use.