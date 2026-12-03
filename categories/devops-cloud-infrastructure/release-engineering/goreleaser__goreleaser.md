---
repository: goreleaser/goreleaser
url: https://github.com/goreleaser/goreleaser
category: devops-cloud-infrastructure
subcategory: release-engineering
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, go.mod, MIT LICENSE.md and separate EULA.md presence inspected
---

# goreleaser/goreleaser

**GitHub:** [https://github.com/goreleaser/goreleaser](https://github.com/goreleaser/goreleaser)  
**Category:** DevOps, cloud and infrastructure / release automation  
**Default branch:** `main`  
**Audit status:** Manual static review of the Go release automation tool, dependency manifest, distribution/publishing scope and license. No release configuration was executed and no artifact was published.

## Technology stack

- **Language/runtime:** Go; root module `github.com/goreleaser/goreleaser/v2` declares Go 1.27.4.
- **Configuration:** Declarative YAML configuration for build matrices, archives, checksums, signing, changelogs and publishers.
- **Build/release integrations:** Go cross-compilation, Docker/container images, package formats, GitHub/GitLab releases, cloud storage and package registries.
- **CLI:** Go CLI with configuration validation and release execution commands.
- **License:** MIT for the open-source repository code; a separate `EULA.md` is present for product-specific terms.

## Core features

- Automates packaging and publishing software releases from a CI/CD pipeline.
- Builds binaries across target operating systems and architectures.
- Produces archives, checksums and release metadata.
- Supports signing and attestation-related release workflows.
- Publishes binaries and packages to GitHub/GitLab, container registries, package managers and cloud/object storage providers.
- Generates changelogs and can create/update release assets as part of a repeatable pipeline.

## Why and how it is useful

GoReleaser is useful for Go maintainers who want predictable, repeatable release engineering. It can turn a tagged commit into versioned binaries, archives, checksums and published release artifacts with one configuration-driven CI step, reducing custom shell scripts and release mistakes.

## Evidence and verification status

- [Upstream README](https://github.com/goreleaser/goreleaser/blob/main/README.md)
- [Go module](https://github.com/goreleaser/goreleaser/blob/main/go.mod)
- [MIT LICENSE](https://github.com/goreleaser/goreleaser/blob/main/LICENSE.md)
- [EULA.md](https://github.com/goreleaser/goreleaser/blob/main/EULA.md)
- Verified: v2 module path, Go version, release automation purpose, integration dependency families, MIT code license and separate EULA file.
- **Product/license caveat:** The MIT license applies to the inspected open-source code. Review the separate EULA for any GoReleaser commercial/Pro product or associated distribution; do not assume the repository's MIT license covers every product offering.
- **Release-security caveat:** Release automation has credentials capable of publishing software. Use short-lived CI tokens, protected tags/environments, signing-key isolation and reproducible build checks.
- Not verified: generated artifacts, signing chain, SBOM output, package registry publication, cross-compilation or CI workflow security.
