# aws-samples/sample-msk-cross-region-dr-custom-domain

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-msk-cross-region-dr-custom-domain](https://github.com/aws-samples/sample-msk-cross-region-dr-custom-domain)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-msk-cross-region-dr-custom-domain/blob/main/README.md)
- README blob SHA: cb1419ebbea084ea5ef593c3970ed37dbd2615e6
- README bytes captured: 23048
- README truncated at capture limit: False
- Repository ID: 1315456012
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Cross-region disaster recovery for Amazon MSK using a custom domain, Route 53 failover, and Application Recovery Controller (ARC)

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:49:39+00:00

### Short excerpt (up to 300 words)

> ./deploy.sh deploy.sh deploys the *Editable source: docs/architecture.drawio (open **One AWS account**, bootstrapped See CONTRIBUTING for more

### README headings

- Amazon MSK cross-region disaster recovery with a custom domain
- Architecture and how it works
- Limitation: source isolation depends on the source Region's control plane
- AWS services used
- Prerequisites
- Configuration
- Deployment
- Quick start (one command)
- Manual step-by-step
- 0a. Bootstrap TLS certificate. Generate the self-signed certificate and import
- it into ACM in both Regions, then pass the per-Region ARNs to EVERY cdk
- deploy below (the cluster stacks' NLB listeners reference them). Without
- these context keys the NLB falls back to TCP passthrough.
- 0b. ARC routing controls (standby Region). Deploy FIRST so the DNS + client stacks
- can reference the primary routing-control ARN.
- New routing controls default to Off. Set the primary control On (steady
- state) BEFORE the DNS health check points at it, or DNS will read the
- primary as unhealthy and fail over immediately:
- 1. Clusters (both regions) + client VPC. The cluster NLB listeners need the
- certificate ARNs; pass $CERT_CTX to every cdk deploy so the context is
- consistent across the app.
- 2. Transit Gateways, then peering, then acceptance
- 3. TGW route-table routes via the peering (must be 'available' first)
- 4. DNS/failover
- 5. Prepare the PRIMARY cluster as a cross-region replication SOURCE.
- MSK only allows enabling multi-VPC auth after a cluster is created, so this
- is a post-deploy step: it turns on SASL/IAM multi-VPC connectivity and
- attaches the Replicator resource policy. Run after the cluster is ACTIVE.
- Wait for the primary cluster to return to ACTIVE (it goes UPDATING briefly).
- 6. The cross-region replicator (now that the source is ready)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start (one command)

> ./deploy.sh deploy.sh deploys the

### Architecture and design: Architecture and how it works

> *Editable source: docs/architecture.drawio (open

### Technology and requirements: Prerequisites

> **One AWS account**, bootstrapped

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 87,389 |
| Shell | 64,123 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs, pytest
- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-08-03T03:35:37Z
- Last pushed: 2026-08-03T03:35:16Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-msk-cross-region-dr-custom-domain)
- [README](https://github.com/aws-samples/sample-msk-cross-region-dr-custom-domain/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-msk-cross-region-dr-custom-domain/issues)
- [Releases](https://github.com/aws-samples/sample-msk-cross-region-dr-custom-domain/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
