## 0.11.1

Type-check the classes that call jasypt at compile time, so an upgrade that removes or renames a method there
fails the build instead of failing at runtime. No runtime change.

## 0.11.0

Use micronaut-utility-beans 3.0.3 (micronaut-security-utils 4.1.0): a request whose token arrives while a cold instance
is still loading the published key set waits for it instead of being rejected with 401. Start from a JDK AOT cache
trained at deploy time and compile with C1 only, so a cold instance is ready in about half the time without a burst of
compilation memory.

## 0.10.0

Use micronaut-utility-beans 3.0.2 and secure-http-utils 3.4.0: an app token is fetched once per process, shared by
concurrent callers, and refreshed a minute before it expires, so the acceptance suite mints one token per run instead of
one per scenario.

## 0.9.0

Upgrade to Micronaut platform 5.2.11 and Gradle 9.9.4, and run controllers on virtual threads
(`thread-selection: AUTO`), so a slow downstream call no longer holds up other requests on the instance. Libraries
aligned with the platform: micronaut-utility-beans 3.0.1. Acceptance tests use gson 2.15.0 and logback-classic 1.6.10.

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
