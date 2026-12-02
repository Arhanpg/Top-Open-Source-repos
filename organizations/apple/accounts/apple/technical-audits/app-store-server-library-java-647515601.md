# apple/app-store-server-library-java

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/app-store-server-library-java
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-26T07:07:09+00:00

## Project purpose

A Java server-side library for Apple's App Store Server API, App Store Server Notifications, Retention Messaging API and Advanced Commerce API. Apple also publishes equivalent libraries for Swift, Python and Node.js.

## Why this project is used

Use this library from a Java server to make App Store server API requests and verify/decode signed server notifications and related signed data.

## Core features

- **App Store Server API client:** the README demonstrates constructing `AppStoreServerAPIClient` with the private key, key ID, issuer ID, bundle ID and environment, then requesting a test notification.
- **Notification signature verification:** `SignedDataVerifier` verifies and decodes signed notification payloads using Apple's root certificates.
- **Receipt / signed-data handling:** the README has a separate receipt usage section and examples for verifying signed payloads.
- **Promotional-offer signature creation:** a dedicated usage section documents creating promotional-offer signatures.
- **API coverage:** the project explicitly targets App Store Server API, App Store Server Notifications, Retention Messaging API and Advanced Commerce API.

Feature scope comes from upstream API usage examples and project description; API calls were not executed in this audit.

## Technology stack

- Languages: Java (implementation language); Lua also appears in repository language statistics.
- Frameworks/libraries: Apple App Store Server Library; documented entry points include `AppStoreServerAPIClient`, `SignedDataVerifier` and StoreKit models.
- Dependencies: Transitive dependencies not established from the inspected README.
- Build/package tools: Gradle and Maven coordinates are documented.
- Runtimes: Java 11 or later (upstream README requirement)
- Databases/storage: Not established
- Infrastructure: Java server-side integration; no hosting provider established
- Platforms: JVM

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/apple/itunes/storekit/advancedcommerce/AdvancedCommerceInAppSignatureCreator.java, src/main/java/com/apple/itunes/storekit/client/APIError.java, src/main/java/com/apple/itunes/storekit/client/APIException.java, src/main/java/com/apple/itunes/storekit/client/AppStoreServerAPIClient.java

## Setup and usage

- API Usage: import com.apple.itunes.storekit.client.APIException;
- API Usage: import com.apple.itunes.storekit.client.AppStoreServerAPIClient;
- API Usage: import com.apple.itunes.storekit.model.Environment;
- API Usage: import com.apple.itunes.storekit.model.SendTestNotificationResponse;
- API Usage: import java.io.IOException;
- API Usage: import java.nio.file.Files;
- API Usage: import java.nio.file.Path;
- API Usage: public class APIExample {

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/apple/app-store-server-library-java/blob/main/README.md
- README SHA: 640dc46e75d60c02dba76320e21f837800d686d9
- Manifests: build.gradle
- Sampled source files: src/main/java/com/apple/itunes/storekit/advancedcommerce/AdvancedCommerceInAppSignatureCreator.java, src/main/java/com/apple/itunes/storekit/client/APIError.java, src/main/java/com/apple/itunes/storekit/client/APIException.java, src/main/java/com/apple/itunes/storekit/client/AppStoreServerAPIClient.java
- Git tree state: captured
- Evidence fingerprint: d878a0e433a2479966e61786e993db6a15e9367c9116c688c6aa440bfd4686b6

## Unverified / unknown

- README-backed feature summaries have been added; complete source-code behaviour has not been exhaustively reviewed.
- Build, runtime, deployment and security testing were not performed; unestablished stack categories remain unknown.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
