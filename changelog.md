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
