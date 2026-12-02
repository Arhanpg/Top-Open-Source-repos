# apple/app-store-server-library-node

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/app-store-server-library-node
- Default branch: main
- Repository ID: 647515890
- Audit status: manual_reviewed
- Manual review scope: upstream README and primary build/package manifest inspected; sampled implementation files recorded in the existing dossier but not line-by-line reviewed; no build, test, live API call or runtime integration executed.
- Confidence: high for README-described features; medium for dependency/runtime interpretation.

## Project purpose

A Node.js/TypeScript server library for Apple's App Store Server API, App Store Server Notifications, Retention Messaging API and Advanced Commerce API.

## Why this project is used

Server applications use it to make authenticated App Store server requests, verify signed notification payloads, retrieve transaction history and create promotional-offer signatures.

## Core features

- **App Store Server API client:** AppStoreServerAPIClient signs and sends API requests; the README demonstrates requesting a test notification.
- **Signed notification verification:** SignedDataVerifier verifies and decodes notification payloads using Apple root certificates, with online checks configurable.
- **Receipt and transaction history support:** ReceiptUtility extracts a transaction ID from an app receipt; the API client retrieves transaction history using revision pagination.
- **Promotional-offer signature creation:** PromotionalOfferSignatureCreator creates the signed data used for promotional offers.
- **Published package and documentation:** The library is installed through npm or Yarn and ships TypeScript declarations and generated API documentation.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Node.js server library; no application framework required
- Dependencies: jsonwebtoken, jsrsasign, node-fetch, base64url
- Build/package tools: npm, Yarn, TypeScript compiler, Jest, TypeDoc
- Runtimes: Node.js 22 or later
- Databases/storage: Not applicable / not established
- Infrastructure: Not established
- Platforms: Node.js server environments

## Setup and usage

- Install with `npm install @apple/app-store-server-library` or `yarn add @apple/app-store-server-library`.
- Configure the App Store Connect in-app-purchase signing key, key ID, issuer ID and bundle ID.
- Provide Apple root certificates to SignedDataVerifier when validating signed notification data.

## Limitations and caveats

- Only the latest major version receives updates, including security updates, according to the README.
- The library requires Apple signing credentials and certificate configuration for protected API and verification workflows.
- No package install, unit tests, live API request or signature verification was executed in this review.

## Evidence and provenance

- Upstream README: https://github.com/apple/app-store-server-library-node/blob/main/README.md
- README blob SHA recorded in the catalogue: `6f662520d7c99529ae7e169c55b2cdfa0fae54b1`
- Primary manifest inspected: [package.json](https://github.com/apple/app-store-server-library-node/blob/main/package.json)
- Repository ownership: company association is verified from the configured account mapping (`apple`).
- Manual review scope is limited to the listed documentation and manifest evidence. No build, tests, runtime behaviour, deployment, benchmark or security scan was run.
