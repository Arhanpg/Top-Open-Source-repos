# apple/app-store-server-library-swift

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/app-store-server-library-swift
- Default branch: main
- Repository ID: 647516197
- Audit status: manual_reviewed
- Manual review scope: upstream README and primary build/package manifest inspected; sampled implementation files recorded in the existing dossier but not line-by-line reviewed; no build, test, live API call or runtime integration executed.
- Confidence: high for README-described features; medium for dependency/runtime interpretation.

## Project purpose

A Swift 6 server library for Apple's App Store Server API, App Store Server Notifications, Retention Messaging API and Advanced Commerce API.

## Why this project is used

Swift server applications use it to call App Store server endpoints, verify signed notifications and transaction data, retrieve transaction history and create promotional-offer signatures.

## Core features

- **App Store Server API client:** AppStoreServerAPIClient creates authenticated requests; the README demonstrates sending a test-notification request with async/await.
- **Signed notification verification:** SignedDataVerifier validates and decodes signed notifications using Apple root certificates and environment configuration.
- **Receipt and transaction history support:** ReceiptUtility extracts a transaction identifier from an app receipt and the client retrieves transaction history with revision pagination.
- **Promotional-offer signature creation:** PromotionalOfferSignatureCreator generates a promotional-offer signature using the signing key and offer data.
- **Structured asynchronous results:** The examples use Swift concurrency and typed success/failure responses for API calls and verification.

## Technology stack

- Languages: Swift
- Frameworks/libraries: Swift Package Manager library; Swift concurrency
- Dependencies: swift-certificates, swift-asn1, swift-crypto, Vapor JWTKit, swift-nio, async-http-client
- Build/package tools: Swift Package Manager, Package.swift, Swift 6 toolchain
- Runtimes: Swift 6 or later
- Databases/storage: Not applicable / not established
- Infrastructure: Not established
- Platforms: macOS 13+ package platform; server environments supported by Swift package dependencies

## Setup and usage

- Add `https://github.com/apple/app-store-server-library-swift.git` as a Swift Package Manager dependency.
- Configure App Store Connect signing credentials and Apple root certificates.
- Use AppStoreServerAPIClient for API operations and SignedDataVerifier for signed data.

## Limitations and caveats

- The README requires Swift 6 and a signing key from App Store Connect for authenticated operations.
- Production verification requires the app Apple ID in the configuration shown by the README.
- No Swift package resolution, build, test, API call or cryptographic verification was executed in this review.

## Evidence and provenance

- Upstream README: https://github.com/apple/app-store-server-library-swift/blob/main/README.md
- README blob SHA recorded in the catalogue: `5e9de9ea5b72e438da8a9624dc050d77d0643597`
- Primary manifest inspected: [Package.swift](https://github.com/apple/app-store-server-library-swift/blob/main/Package.swift)
- Repository ownership: company association is verified from the configured account mapping (`apple`).
- Manual review scope is limited to the listed documentation and manifest evidence. No build, tests, runtime behaviour, deployment, benchmark or security scan was run.
