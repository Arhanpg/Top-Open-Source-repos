---
repository: wagoodman/dive
url: https://github.com/wagoodman/dive
category: devops-cloud-infrastructure
subcategory: container-tooling
source_report: Batch 1 discovery queue
audit_status: preliminary_readme_review
---
# wagoodman/dive

**Repository:** [wagoodman/dive](https://github.com/wagoodman/dive)  
**Category:** devops-cloud-infrastructure / container-tooling  
**Dossier status:** Preliminary README review only.

## What it does
**A tool for exploring a Docker image, layer contents, and discovering ways to shrink the size of your Docker/OCI image.** To analyze a Docker image simply run dive with an image tag/id/digest: dive <your-image-tag> or you can dive with Docker directly: alias dive="docker run -ti --rm -v /var/run/docker.sock:/var/run/docker.sock docker.io/wagoodman/dive"

## Core features
- **dive** — README section; implementation details require deeper verification.
- **for example** — README section; implementation details require deeper verification.
- **Basic Features** — README section; implementation details require deeper verification.
- **Installation** — README section; implementation details require deeper verification.
- **or alternatively** — README section; implementation details require deeper verification.
- **CI Integration** — README section; implementation details require deeper verification.
- **KeyBindings** — README section; implementation details require deeper verification.
- **UI Configuration** — README section; implementation details require deeper verification.
- **where to load an image without a scheme from: docker, podman, docker-archive, oci-archive, oci-dir, registry,** — README section; implementation details require deeper verification.
- **containerd, containers-storage or auto** — README section; implementation details require deeper verification.
- **platform to select from a multi-platform image (e.g. linux/arm64), empty means the source's default** — README section; implementation details require deeper verification.
- **deprecated and has no effect (kept so existing configs still load), same for the --ignore-errors flag** — README section; implementation details require deeper verification.
- **Note: you can specify multiple bindings by separating values with a comma.** — README section; implementation details require deeper verification.
- **Note: UI hinting is derived from the first binding** — README section; implementation details require deeper verification.

## Technology stack
- Technologies/frameworks mentioned by README: Go, C, Docker, Nginx, Linux, Containerd, OCI, Shell, Bash, AI.
- These are README keyword matches, not verified direct dependencies or a complete implementation stack.

## Why / how it is useful
Potentially useful for infrastructure, observability, networking, container management or defensive security workflows in the subcategory above. Review operational requirements and security posture before deployment.

## Evidence
- [Upstream README](https://github.com/wagoodman/dive/blob/HEAD/README.md)
- README length: 15101 characters
- Headings sampled: dive; for example; Basic Features; Installation; or alternatively; CI Integration; KeyBindings; UI Configuration; where to load an image without a scheme from: docker, podman, docker-archive, oci-archive, oci-dir, registry,; containerd, containers-storage or auto

## Verification limits
No manifests, source code, deployments, scans, benchmarks, tests or license text were independently validated in this preliminary record.
