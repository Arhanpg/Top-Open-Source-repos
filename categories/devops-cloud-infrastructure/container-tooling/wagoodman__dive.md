---
repository: wagoodman/dive
url: https://github.com/wagoodman/dive
category: devops-cloud-infrastructure
subcategory: container-tooling
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, go.mod and MIT LICENSE inspected
---

# wagoodman/dive

**GitHub:** [https://github.com/wagoodman/dive](https://github.com/wagoodman/dive)  
**Category:** DevOps, cloud and infrastructure / container image inspection and optimization  
**Default branch:** `main`  
**Audit status:** Manual static review of the Go CLI, Docker/OCI image inspection model, CI mode and license. No image was analyzed and no size-efficiency score was calculated.

## Technology stack

- **Language/runtime:** Go; `go.mod` declares Go 1.26.8.
- **CLI/UI:** Terminal UI built with the Charmbracelet Bubble Tea ecosystem and supporting Go CLI packages.
- **Image analysis:** Uses container-image parsing and Docker/OCI client libraries to inspect image layers and file-system changes.
- **Inputs:** Existing image tags/IDs/digests or images built from a local Dockerfile/context.
- **License:** MIT.

## Core features

- Displays the contents of a container image grouped by image layer.
- Shows files added, modified or removed by each layer and the accumulated image filesystem.
- Estimates image efficiency and highlights possible wasted space from duplicated or moved files.
- Supports direct image inspection and a build-then-inspect workflow.
- Includes a non-interactive CI mode that can be used to track image-size waste in build pipelines.

## Why and how it is useful

Dive is useful for diagnosing unexpectedly large Docker/OCI images. It helps developers see which layer introduced large files, identify duplication and understand how Dockerfile layer ordering affects final image size. Its estimate can guide optimization but should not be interpreted as a precise measurement of reclaimable bytes.

## Evidence and verification status

- [Upstream README](https://github.com/wagoodman/dive/blob/main/README.md)
- [Go module](https://github.com/wagoodman/dive/blob/main/go.mod)
- [LICENSE](https://github.com/wagoodman/dive/blob/main/LICENSE)
- Verified: image-layer inspection model, CI mode, build-and-inspect flow, Go version and MIT license.
- **Maturity caveat:** README labels the tool “beta quality”; treat the image-efficiency estimate and UI behavior accordingly.
- **Container access caveat:** The documented Docker socket mount grants the tool access to the Docker daemon. Use the minimum required privileges and do not mount a sensitive host Docker socket into untrusted containers.
- Not verified: image parsing edge cases, CI exit-code behavior, size-estimation accuracy, Docker/Podman compatibility or performance.
