## What was the bug?

`Client.request` only refreshed the OAuth2 token when `oauth2_token` was falsy or an expired `OAuth2Token`. When `oauth2_token` was a non-empty `dict`, it skipped refresh and never set the `Authorization` header, even though tests and intended behavior expect a fresh bearer token.

## Why did it happen?

The condition combined a generic truthiness check (`not self.oauth2_token`) with a type-specific expiry check. A non-empty `dict` is truthy and not an `OAuth2Token`, so it bypassed both refresh and header-setting logic.

## Why does your fix solve it?

The new condition treats any non-`OAuth2Token` value as invalid and refreshes in that case, and also refreshes when an `OAuth2Token` is expired:
`if not isinstance(self.oauth2_token, OAuth2Token) or self.oauth2_token.expired: self.refresh_oauth2()`.
After this, the code always sets the `Authorization` header from the (now valid) `OAuth2Token`, making the dict case and missing-token case pass the tests.

## One realistic edge case not covered by tests

We do not currently test behavior exactly at the expiry boundary (when `expires_at` equals the current timestamp), or how `token_from_iso` behaves on malformed ISO strings or unusual time zones.
