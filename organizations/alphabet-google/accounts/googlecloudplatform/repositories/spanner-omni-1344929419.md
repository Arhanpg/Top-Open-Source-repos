# GoogleCloudPlatform/spanner-omni

- Company: Alphabet (Google)
- GitHub account: [https://github.com/GoogleCloudPlatform](https://github.com/GoogleCloudPlatform)
- Mapping status: official-project-linked
- Repository: [GoogleCloudPlatform/spanner-omni](https://github.com/GoogleCloudPlatform/spanner-omni)
- Default branch: main
- README: [Open upstream README](https://github.com/GoogleCloudPlatform/spanner-omni/blob/main/README.md)
- README blob SHA: 4c94b274528d528544181aef083268786f2d3001
- README bytes captured: 31106
- README truncated at capture limit: False
- Repository ID: 1344929419
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T18:05:55+00:00

### Short excerpt (up to 300 words)

> helm upgrade --install spanner-omni The Spanner Omni Helm Eligibility for the Google

### README headings

- Spanner Omni
- Supported Platforms
- Sample Configurations
- Quickstart
- Prerequisites
- 1. Deploying Single-Server Mode (Development / Testing)
- Pre-create the monitoring namespace if enabling the observability stack
- 2. Deploying to a Single Zone
- Pre-create the monitoring namespace if enabling the observability stack
- 3. Deploying Regional & Scaleout High Availability (Production)
- Pre-create the monitoring namespace if enabling the observability stack
- Regional deployment (3 zones, 1 server per zone)
- Or Scaleout HA deployment (3 zones, 5 servers & 3 root servers per zone)
- 4. Deploying Multi-Cluster / Multi-Region & Multi-Cloud Spanner Omni
- Pre-create the monitoring namespace on the primary cluster hosting the observability stack
- 1. Install chart in us-west1 (with monitoring enabled)
- 2. Install chart in us-west2
- 3. Install chart in us-west3
- Configure cross-cluster DNS resolution so the bootstrap job can reach all servers
- 1. Install chart on Amazon EKS cluster (us-east-1)
- 2. Install chart on GKE cluster (us-central1)
- Configure cross-cluster DNS resolution between EKS and GKE
- 5. Verifying the Deployment & Connecting
- Enabling TLS and mTLS
- 1. Create the `tls-certs` Secret
- 2. Configure TLS & Authentication Options
- 3. Exporting Traces to the Bundled Jaeger in Secure Mode
- Create a CA for the trace collector, with its own private key directory.
- Issue a certificate for Jaeger. Its SANs must include the Jaeger service DNS name.
- Add only ca-otlp.crt to the existing tls-certs Secret, keeping its other keys.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install chart in us-west1 (with monitoring enabled)

> helm upgrade --install spanner-omni

### Technology and requirements: Supported Platforms

> The Spanner Omni Helm

### Limitations and security: Security

> Eligibility for the Google

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go Template | 16,882 |
| Shell | 15,795 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- SpannerOmni/helm/Chart.yaml (capture: captured)
- SpannerOmni/helm/charts/monitoring/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 4
- Forks at capture: 2
- Last updated: 2026-11-12T17:12:25Z
- Last pushed: 2026-11-21T12:40:24Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/GoogleCloudPlatform/spanner-omni)
- [README](https://github.com/GoogleCloudPlatform/spanner-omni/blob/main/README.md)
- [Issues](https://github.com/GoogleCloudPlatform/spanner-omni/issues)
- [Releases](https://github.com/GoogleCloudPlatform/spanner-omni/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
