# Bug Explanation

**What was the bug?**  
When `oauth2_token` was a dictionary, the `Client.request()` method did not refresh it. This caused the Authorization header to be missing during API requests.

**Why did it happen?**  
The code only refreshed the token if it was missing or an `OAuth2Token` that had expired. Dict tokens were ignored.

**Why does your fix solve it?**  
The fix ensures that any token that is not a valid `OAuth2Token` (including dicts) triggers a refresh, guaranteeing that the Authorization header is always set.

**Edge case not covered**  
Tokens with missing keys (e.g., a dict without `access_token`) are not explicitly tested.
