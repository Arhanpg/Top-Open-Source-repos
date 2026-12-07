# awslabs/ferret-scan-mobile

- Company: Amazon
- GitHub account: [https://github.com/awslabs](https://github.com/awslabs)
- Mapping status: official-directory-listed
- Repository: [awslabs/ferret-scan-mobile](https://github.com/awslabs/ferret-scan-mobile)
- Default branch: main
- README: [Open upstream README](https://github.com/awslabs/ferret-scan-mobile/blob/main/README.md)
- README blob SHA: e6d766eb21ddfdefb035f4106474651c6787d419
- README bytes captured: 28997
- README truncated at capture limit: False
- Repository ID: 1327854667
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

On-device scanner for PII, secrets and card numbers in your files and photos. Native iOS, macOS and Android apps built on the ferret-scan engine.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T23:39:33+00:00

### Short excerpt (up to 300 words)

> **Shared (both platforms) — make -f Makefile.macos test-ui

### README headings

- Ferret Scan Mobile
- Screenshots
- iOS
- Android
- What it detects
- Privacy
- Layout
- Docs
- Prerequisites
- Build
- iOS
- macOS
- Android
- Verify the dependency graph (go mod verify + go vet), either platform:
- Test
- Go facade — a normal module now, so just run them (no engine checkout needed):
- iOS — unit + UI tests. `make … test` binds the framework + regenerates the
- .xcodeproj (via xcodegen) first, so it works on a fresh clone. It defaults to
- SIMULATOR="iPhone 17" IOS_VERSION=26.5; pass a device and runtime from
- `xcrun simctl list devices available` / `xcrun simctl list runtimes` if yours differ:
- (equivalent raw run, once the framework + project exist:
- xcodebuild -project ios/FerretScan.xcodeproj -scheme FerretScan \
- -destination 'platform=iOS Simulator,name=iPhone 17,OS=26.5' test)
- macOS — unit tests run natively on this Mac. The Mac unit bundle also compiles and
- runs the whole iOS unit suite, so it is the quick cross-platform check:
- macOS UI suite — needs an unlocked, idle screen and, once, `sudo DevToolsSecurity -enable`:
- One test, RealDocScanTests, needs a local fixture and SKIPS in CI. Stage it outside
- ~/Downloads so the Simulator never stalls on a privacy consent prompt (see the test):
- Android — JVM unit tests + instrumented tests (engine runs in the Android runtime)
- Security scanning (pre-commit)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> **Shared (both platforms) —

### Limitations and security: macOS UI suite — needs an unlocked, idle screen and, once, `sudo DevToolsSecurity -enable`:

> make -f Makefile.macos test-ui

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Swift | 1,525,611 |
| Kotlin | 1,167,399 |
| Go | 122,624 |
| Shell | 13,934 |
| Python | 3,846 |
| Makefile | 502 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- go.mod (capture: captured) — dependency clues: github.com/awslabs/ferret-scan/v2, github.com/clipperhouse/uax29/v2, github.com/fatih/color, github.com/hhrutter/tiff, github.com/ledongthuc/pdf, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/pdfcpu/pdfcpu, github.com/richardlehane/mscfb, github.com/richardlehane/msoleps, github.com/rwcarlsen/goexif, github.com/xdg-go/stringprep, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/image, golang.org/x/mobile, golang.org/x/mod, golang.org/x/sync, golang.org/x/sys
- Makefile (capture: captured)
- android/build.gradle.kts (capture: captured)
- android/app/build.gradle.kts (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-12-05T21:39:59Z
- Last pushed: 2026-12-06T03:53:18Z
- Topics: android, data-loss-prevention, ferret-scan, gomobile, ios, jetpack-compose, macos, on-device, pii, pii-detection, privacy, secrets-detection, security-tools, sensitive-data, swiftui

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/awslabs/ferret-scan-mobile)
- [README](https://github.com/awslabs/ferret-scan-mobile/blob/main/README.md)
- [Issues](https://github.com/awslabs/ferret-scan-mobile/issues)
- [Releases](https://github.com/awslabs/ferret-scan-mobile/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
