# microsoft/mu_crypto_release

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/mu_crypto_release](https://github.com/microsoft/mu_crypto_release)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/mu_crypto_release/blob/main/README.md)
- README blob SHA: 343a22b60ac12fe458659a1a2b659a989efa3af9
- README bytes captured: 6882
- README truncated at capture limit: False
- Repository ID: 461397921
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Release platform for Mu CryptoBin

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-21T03:16:05+00:00

### Short excerpt (up to 300 words)

> Use GetCryptoOpCapability() from Library/BaseCryptLib.h stuart_build -c OneCryptoPkg/DriverBuild.py TOOL_CHAIN_TAG=CLANGPDB stuart_ci_setup -c OneCryptoPkg/DriverBuild.py

### README headings

- Project Mu Crypto Release
- Repository Structure
- Crypto-operation capability reporting
- CI Setup
- One-time setup
- Packages: (OpensslPkg or MbedTlsPkg)
- CI Building
- CI Targets: (DEBUG, RELEASE, NO-TARGET)
- Host-Based Unit Tests
- Run host-based unit tests locally with GCC
- Packages: (OpensslPkg, MbedTlsPkg)
- OneCryptoPkg
- Setup
- Clone GetDependencies() repos (MU_BASECORE, MM_SUPV, mu_plus)
- Sync git submodules listed in .gitmodules (openssl, mbedtls)
- Fetch ext_deps (NuGet, web, etc.)
- Build
- Build all targets and architectures
- Build only X64 RELEASE
- Build only AARCH64 DEBUG
- Build Variants
- Non-accelerated build
- Packaging
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Crypto-operation capability reporting

> Use GetCryptoOpCapability() from Library/BaseCryptLib.h

### Architecture and design: Build all targets and architectures

> stuart_build -c OneCryptoPkg/DriverBuild.py TOOL_CHAIN_TAG=CLANGPDB

### Technology and requirements: Clone GetDependencies() repos (MU_BASECORE, MM_SUPV, mu_plus)

> stuart_ci_setup -c OneCryptoPkg/DriverBuild.py

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Assembly | 24,871,761 |
| C | 5,220,839 |
| C++ | 892,879 |
| Python | 103,293 |
| DenizenScript | 34,332 |
| Perl | 1,574 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 22
- Forks at capture: 25
- Last updated: 2026-12-06T09:17:51Z
- Last pushed: 2026-12-18T22:33:33Z
- Topics: crypto, projectmu, uefi

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/mu_crypto_release)
- [README](https://github.com/microsoft/mu_crypto_release/blob/main/README.md)
- [Issues](https://github.com/microsoft/mu_crypto_release/issues)
- [Releases](https://github.com/microsoft/mu_crypto_release/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
