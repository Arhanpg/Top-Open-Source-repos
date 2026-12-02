# apple/app-store-server-library-python

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/app-store-server-library-python
- Default branch: main
- Repository ID: 647516032
- Audit status: manual_reviewed
- Manual review scope: upstream README and primary build/package manifest inspected; sampled implementation files recorded in the existing dossier but not line-by-line reviewed; no build, test, live API call or runtime integration executed.
- Confidence: high for README-described features; medium for dependency/runtime interpretation.

## Project purpose

A Python server library for Apple's App Store Server API, App Store Server Notifications, Retention Messaging API and Advanced Commerce API.

## Why this project is used

Python server applications use it to issue App Store server requests, verify signed data, inspect app receipts and retrieve transaction history.

## Core features

- **App Store Server API client:** AppStoreServerAPIClient sends server API requests using the signing key, key ID, issuer ID, bundle ID and environment.
- **Signed notification verification:** SignedDataVerifier verifies and decodes notifications using Apple's root certificates.
- **Receipt and transaction history:** ReceiptUtility extracts a transaction identifier from an app receipt; the client retrieves paginated transaction history.
- **Promotional-offer signature generation:** PromotionalOfferSignatureCreator creates promotional-offer signatures from configured purchase and account parameters.
- **Asynchronous HTTP support:** The README documents an optional `async` extra using HTTPX and an AsyncAppStoreServerAPIClient.

## Technology stack

- Languages: Python
- Frameworks/libraries: App Store Server Library API client and signed-data verifier
- Dependencies: attrs, PyJWT, requests, cryptography, pyOpenSSL, asn1, cattrs, httpx (optional async extra)
- Build/package tools: pip, setuptools, wheel, pyproject.toml
- Runtimes: Python 3.8 or later
- Databases/storage: Not applicable / not established
- Infrastructure: Not established
- Platforms: Python server environments

## Setup and usage

- Install with `pip install app-store-server-library`; use the `[async]` extra for optional HTTPX support.
- Configure an App Store Connect signing key, key ID, issuer ID, bundle ID and environment.
- Download Apple root certificates and pass them to SignedDataVerifier for signed-payload verification.

## Limitations and caveats

- App Store API requests require valid credentials and the correct environment configuration.
- Production signed-data verification requires the app Apple ID as documented in the README.
- No package installation, tests, live API request or signature verification was executed in this review.

## Evidence and provenance

- Upstream README: https://github.com/apple/app-store-server-library-python/blob/main/README.md
- README blob SHA recorded in the catalogue: `8acdf5ceb1127bac8919d496d98ad376624aeedd`
- Primary manifest inspected: [pyproject.toml](https://github.com/apple/app-store-server-library-python/blob/main/pyproject.toml)
- Repository ownership: company association is verified from the configured account mapping (`apple`).
- Manual review scope is limited to the listed documentation and manifest evidence. No build, tests, runtime behaviour, deployment, benchmark or security scan was run.
