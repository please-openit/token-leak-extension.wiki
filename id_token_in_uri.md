# Warning : id_token in URI

An id_token contains user informations encoded in a [JWT Token](https://tools.ietf.org/html/rfc7519). It is part of openid connect.

This ressource need to be protected as much as you can. In this case, your id_token is exposed in a URL, so a browser can get it in its history.
[https://tools.ietf.org/id/draft-ietf-oauth-security-topics-12.html#browser_history](https://tools.ietf.org/id/draft-ietf-oauth-security-topics-12.html#browser_history).

## Recommendation

id_token is only for web app use. Never send it. An access_token with a call to /user_info if your backend needs personnal informations.