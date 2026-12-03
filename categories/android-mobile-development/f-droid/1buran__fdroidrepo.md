---
repository: 1buran/fdroidrepo
url: https://github.com/1buran/fdroidrepo
category: android-mobile-development
subcategory: f-droid
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, go.mod and MIT LICENSE inspected
---

# 1buran/fdroidrepo

**GitHub:** [https://github.com/1buran/fdroidrepo](https://github.com/1buran/fdroidrepo)  
**Category:** Android and mobile development / private F-Droid repository publishing  
**Default branch:** `main`  
**Audit status:** Manual static review of the APK inspection, index signing/publishing workflow, Go module and license. No APK was built, signed or uploaded.

## Technology stack

- **Language/runtime:** Go; `go.mod` declares Go 1.27.0.
- **Dependencies:** The README describes a single Go module with no dependencies beyond the standard library.
- **Android tooling:** Uses Android SDK build-tools including `aapt2` and `apksigner`; also requires JDK `jarsigner`. `qrencode` is optional.
- **Publishing protocol:** Produces F-Droid index-v1/index-v2 JSON and signed JAR files, then publishes them to a plain HTTP host.
- **License:** MIT.

## Core features

- Builds, signs and publishes a private F-Droid repository for one Android app.
- Reads package name, version code/name, permissions, native code and signing-certificate information from the release APK itself.
- Generates F-Droid index files and signed repository metadata.
- Uploads repository assets before the final entry JAR, avoiding an index that points to an asset not yet uploaded.
- Provides local-only build mode, repository serving and a check command to validate a published repository.
- Uses a configurable project root, APK, keystore properties, app listing and publish environment file.

## Why and how it is useful

fdroidrepo is useful for app developers or organizations that need to distribute an Android app through a private F-Droid-compatible repository rather than a public app store. It automates metadata generation and signing around an already-built release APK, while allowing the repository to be hosted on a general-purpose HTTP server.

## Evidence and verification status

- [Upstream README](https://github.com/1buran/fdroidrepo/blob/main/README.md)
- [Go module](https://github.com/1buran/fdroidrepo/blob/main/go.mod)
- [LICENSE](https://github.com/1buran/fdroidrepo/blob/main/LICENSE)
- Verified: Go version declaration, standard-library-only claim in README, Android signing/tooling requirements, index generation/publishing flow and MIT license.
- **Signing-key caveat:** The tool handles keystore paths and publishing credentials. Keep signing keys and publish environment files outside source control, restrict access and back them up securely.
- **Release-process caveat:** Publishing a repository does not validate the app's legal compliance, F-Droid inclusion criteria or APK correctness beyond the metadata/signing checks implemented by the tool.
- Not verified: repository interoperability with F-Droid clients, signature verification, server hosting, upload failure recovery or release reproducibility.
