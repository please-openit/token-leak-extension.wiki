# Danger : access_token in URI

An access_token is a unique identifier for a user session. This token can be a UUID or a [JWT Token](https://tools.ietf.org/html/rfc7519).

This resource needs to be protected as much as you can. In this case, your access_token is exposed in a URL, so a browser can have it in its history
[https://tools.ietf.org/id/draft-ietf-oauth-security-topics-12.html#browser_history](https://tools.ietf.org/id/draft-ietf-oauth-security-topics-12.html#browser_history).

## Recommendation

Send a token in a header "Authorization".