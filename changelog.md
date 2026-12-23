## 0.8.0

Trust only auth's published key set for access tokens (micronaut-utility-beans 3.0.0): tokens signed with the former
shared HS512 key are refused, and the key set loads at startup and refreshes in the background, so requests never fetch
keys themselves.

## 0.7.0

Verify access tokens with the shared `TokenVerifier` (micronaut-utility-beans 2.3.0): RS256 tokens signed by a key in
auth's published key set are accepted alongside legacy HS512 tokens, which still need `signingKey`.

## 0.6.0

Update dependencies.

## 0.5.0

- Upgraded Micronaut from 4.x to 5.0.0
- Upgraded Java runtime from 17 to 25
- Upgraded Gradle wrapper to latest
- Upgraded shadow plugin to com.gradleup.shadow 9.4.1
- Added build workflow for pull requests
