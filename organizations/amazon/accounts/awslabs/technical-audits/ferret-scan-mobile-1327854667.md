# awslabs/ferret-scan-mobile

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/ferret-scan-mobile
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:49:37+00:00

## Project purpose

Native **iOS**, **macOS** and **Android** apps that find and review sensitive data (PII, secrets, credit cards, SSNs, document/image metadata) **on-device, no network**.

## Why this project is used

On-device scanner for PII, secrets and card numbers in your files and photos. Native iOS, macOS and Android apps built on the ferret-scan engine.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Swift, Kotlin, Go, Shell, Python, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/clipperhouse/uax29/v2, github.com/fatih/color, github.com/hhrutter/tiff, github.com/ledongthuc/pdf, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/pdfcpu/pdfcpu, github.com/richardlehane/mscfb, github.com/richardlehane/msoleps, github.com/rwcarlsen/goexif, github.com/xdg-go/stringprep, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/image, golang.org/x/mobile, golang.org/x/mod, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/tools, gopkg.in/yaml.v3
- Build/package tools: Gradle Kotlin build file, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: tools/changelog/main.go, android/app/src/androidTest/java/com/awslabs/ferretscan/EngineLogExposureTest.kt, android/app/src/main/java/com/awslabs/ferretscan/About.kt, android/app/src/main/java/com/awslabs/ferretscan/AIVerifier.kt

## Setup and usage

No setup information established.

## Limitations and caveats

- Verify the dependency graph (go mod verify + go vet), either platform:: make -f Makefile.ios verify
- Verify the dependency graph (go mod verify + go vet), either platform:: > **The engine pin lives in go.mod** — ferret-scan is an ordinary
- Verify the dependency graph (go mod verify + go vet), either platform:: > versioned Go module dependency, so a fresh clone builds the exact same engine and
- Verify the dependency graph (go mod verify + go vet), either platform:: > go mod verify (the verify target that gates every build) checks every
- Verify the dependency graph (go mod verify + go vet), either platform:: > dependency's contents against the hashes in go.sum. The same version is parsed
- Verify the dependency graph (go mod verify + go vet), either platform:: > out of go.mod for the About screen on both platforms, so what is displayed can
- Verify the dependency graph (go mod verify + go vet), either platform:: > never disagree with what was linked. To build against a different engine:
- Verify the dependency graph (go mod verify + go vet), either platform:: > go get github.com/awslabs/ferret-scan/v2@

## Evidence and provenance

- README: https://github.com/awslabs/ferret-scan-mobile/blob/main/README.md
- README SHA: cfc2ecef4eb4b8c9807a175e4c865edd25323f8b
- Manifests: go.mod, Makefile, android/build.gradle.kts, android/app/build.gradle.kts
- Sampled source files: tools/changelog/main.go, android/app/src/androidTest/java/com/awslabs/ferretscan/EngineLogExposureTest.kt, android/app/src/main/java/com/awslabs/ferretscan/About.kt, android/app/src/main/java/com/awslabs/ferretscan/AIVerifier.kt
- Git tree state: captured
- Evidence fingerprint: f70c785efbad0c924d836bc4243123bb4c1d031fefbd8af8b956d4ebc4fcb013

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
