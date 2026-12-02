# apple/apple-ads-platform-api-java

- Company: Apple
- GitHub account: [apple](https://github.com/apple)
- Repository: https://github.com/apple/apple-ads-platform-api-java
- Default branch inspected: main
- Repository ID: 1334323442
- Licence: MIT
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/dependency metadata and selected implementation files inspected; no build, test, runtime, API call, deployment, inference or benchmark execution.
- Confidence: high for README/source-described features; medium for dependency and platform interpretation.

## Project purpose

Apple Ads Platform API Java is a Java 21+ client library that builds authenticated Retrofit clients for Apple's Ads Platform API, including campaign, ad group, ad, keyword, creative, reporting, recommendation and advertiser-resource endpoints.

## Why this project is used

Java applications use it to integrate with Apple Ads Platform API while delegating OAuth client-credentials handling, access-token attachment/refresh, HTTP serialization and endpoint binding to a reusable client library.

## Core features

- **Retrofit API client surface:** `AppleAdsApi` defines typed Retrofit endpoints for advertiser accounts, campaigns, ad groups, ads, creatives, keywords, locations, product pages, eligibility, reporting, recommendations and related resources.
- **OAuth client-credentials flow:** `AppleAdsApiClientBuilder` supports private-key client-secret generation, a caller-supplied ClientSecretProvider or a custom AccessTokenProvider.
- **Token refresh and bearer authentication:** AccessTokenFetcher requests OAuth access tokens with the `searchadsorg` scope; AccessTokenInterceptor attaches bearer tokens and AppleAdsAuthenticator refreshes stale tokens following 401 responses, with bounded retry attempts.
- **HTTP client customization:** Builder options customize OkHttp clients/interceptors, request logging and connect/read/write/call timeouts; credential-bearing auth request bodies cannot be logged at BODY level.
- **Typed API request/response models:** The generated API interface binds endpoints to typed model classes for campaigns, keywords, creatives, reports, advertiser resources and other API surfaces.
- **Thread-safe client construction:** The README documents the resulting client as thread-safe and recommends sharing one instance to benefit from connection pooling and reduce authorization-server calls.
- **Build, test and dependency-check tasks:** Gradle configures Java 21, Maven publishing/signing, Spotless, JaCoCo, JUnit 5, Mockito and OWASP dependency-check reporting.

## Technology stack

- Languages: Java
- Frameworks/libraries: Retrofit 3.0.0; OkHttp 5.4.0; Jackson; Nimbus JOSE + JWT; Bouncy Castle; SLF4J
- Dependencies: retrofit, retrofit Jackson/scalar converters, jackson-core/databind/annotations/jsr310, okhttp/logging-interceptor, nimbus-jose-jwt, bcprov/bcpkix-jdk18on, Jakarta Annotation/Validation APIs, Swagger annotations
- Build/package tools: Gradle; Java toolchain 21; Maven Publish; Gradle Signing; Spotless 6.25.0; JaCoCo; JUnit Jupiter 5.14.0; Mockito 5.23.0; OWASP Dependency-Check 12.2.2
- Runtimes: Java 21 or newer
- Databases/storage: Not established / not applicable
- Infrastructure: Apple Ads Platform API; Apple ID OAuth authorization endpoint
- Platforms: JVM applications

## Setup and usage

- Add the `com.apple.ads:apple-ads-platform` dependency from Maven Central using a pinned released version, as the README recommends.
- Create an `AppleAdsApi` client with `AppleAdsApiClientBuilder.withPrivateKey(...)`, `withPrivateKeyPath(...)`, `withClientSecretProvider(...)` or `withAccessTokenProvider(...)` depending on the application's credential model.
- Store client/private-key material in a secure secret-management mechanism; do not hard-code credentials in source code.
- Use the generated typed methods on `AppleAdsApi` for API operations such as campaigns, ad groups, keywords, creatives, reports and recommendations.
- The build uses Java 21 and Gradle; README, build.gradle, gradle.properties, AppleAdsApi.java, AppleAdsApiClientBuilder.java, AccessTokenFetcher.java, AppleAdsAuthenticator.java and AccessTokenInterceptor.java were inspected; no Gradle build, OAuth call or Ads API request was performed.

## Limitations and caveats

- The library requires Java 21 or newer and valid Apple Ads credentials/permissions; API operations remain subject to Apple's account access and API rules.
- Private keys and client secrets are high-value credentials; the README advises keeping them secure and the client deliberately restricts BODY logging for auth requests.
- The client handles authentication and HTTP requests but does not itself provide an advertising dashboard, data warehouse or database.
- The library's generated endpoint surface mirrors the Apple Ads API; feature availability and model requirements depend on the external API version.
- No Maven/Gradle build, unit test, OAuth authentication, campaign operation or live API request was executed.

## Evidence and provenance

- Upstream README: https://github.com/apple/apple-ads-platform-api-java/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `314f06c9c9c56c791d02a22ac3d77787192cdbdd`
- Build/dependency manifests inspected: build.gradle, gradle.properties
- Selected implementation files inspected: src/main/java/com/apple/ads/api/AppleAdsApi.java, src/main/java/com/apple/ads/factory/AppleAdsApiClientBuilder.java, src/main/java/com/apple/ads/auth/AccessTokenFetcher.java, src/main/java/com/apple/ads/auth/AppleAdsAuthenticator.java, src/main/java/com/apple/ads/auth/AccessTokenInterceptor.java
- Company/account mapping: verified in `config/company_accounts.csv`; project-specific attribution and licensing caveats are recorded above.
- This is a manual README/manifest/selected-source review, not an exhaustive code, build, test, security, deployment or performance audit.
