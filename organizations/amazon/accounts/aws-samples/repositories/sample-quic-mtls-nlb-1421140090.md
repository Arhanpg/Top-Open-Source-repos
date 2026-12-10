# aws-samples/sample-quic-mtls-nlb

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-quic-mtls-nlb](https://github.com/aws-samples/sample-quic-mtls-nlb)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-quic-mtls-nlb/blob/main/README.md)
- README blob SHA: 65c4680c1ac52f6e14ef2bd8855fec643fec6c06
- README bytes captured: 13316
- README truncated at capture limit: False
- Repository ID: 1421140090
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A working reference implementation of mutual TLS authentication over QUIC, terminated at application pods on Amazon EKS behind an AWS Network Load Balancer running in passthrough mode.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:40:37+00:00

### Short excerpt (up to 300 words)

> bash scripts/install-lbc.sh kubectl -n Runtime data path (solid An AWS account with See CONTRIBUTING for more

### README headings

- mTLS over QUIC on AWS Network Load Balancer
- Architecture
- Prerequisites
- Walkthrough
- Step 1: Create the Amazon EKS cluster (~15 min)
- Step 2: Install the AWS Load Balancer Controller (~3 min)
- Step 3: Enable Server ID injection on the application namespace
- Step 4: Prepare the TLS material
- Step 5: Build and push the container image
- Step 6: Provision the QUIC-enabled NLB (~3 min)
- Step 7: Verify server-only TLS end-to-end
- Step 8: Enable mTLS
- Step 9: Test the mTLS handshake
- Case 1: valid client cert (should succeed)
- Case 2: no client cert (should fail)
- Case 3: untrusted client cert (should fail)
- Connection ID Requirements
- Optional: packet-level verification
- Cleaning up
- Repository layout
- Cost
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Step 2: Install the AWS Load Balancer Controller (~3 min)

> bash scripts/install-lbc.sh kubectl -n

### Architecture and design: Architecture

> Runtime data path (solid

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 14,712 |
| Go | 9,669 |
| Python | 7,048 |
| Dockerfile | 381 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- client/go.mod (capture: captured) — dependency clues: github.com/quic-go/quic-go, golang.org/x/crypto, golang.org/x/mod, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/tools
- server/Dockerfile (capture: captured)
- server/go.mod (capture: captured) — dependency clues: github.com/quic-go/quic-go, golang.org/x/crypto, golang.org/x/mod, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/tools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-11-10T21:05:35Z
- Last pushed: 2026-10-21T17:04:41Z
- Topics: eks, mtls, nlb, quic

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-quic-mtls-nlb)
- [README](https://github.com/aws-samples/sample-quic-mtls-nlb/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-quic-mtls-nlb/issues)
- [Releases](https://github.com/aws-samples/sample-quic-mtls-nlb/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
