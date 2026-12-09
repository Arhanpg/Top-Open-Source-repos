# aws-samples/sample-cloud-foundry-graviton

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cloud-foundry-graviton](https://github.com/aws-samples/sample-cloud-foundry-graviton)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cloud-foundry-graviton/blob/main/README.md)
- README blob SHA: c8b759120c730bffe2a2f7da86c0e12c6431378a
- README bytes captured: 20471
- README truncated at capture limit: False
- Repository ID: 1376425699
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:46:00+00:00

### Short excerpt (up to 300 words)

> Docker Desktop (Apple Silicon **macOS** on Apple Silicon

### README headings

- ARM64 BOSH-lite on Apple Silicon
- What this is and why it exists
- How this relates to Cloud Foundry
- Prerequisites
- Quick Start
- 1. Fetch/compile the ARM64 prerequisite binaries into bin/ (git-ignored)
- 2. Build images (first time only — ~5 min)
- 3. Start Director
- Ports are bound to 127.0.0.1: the Director API and the blobstore use HTTP
- basic auth over plaintext, so a bare "-p 25555:25555" would publish them on
- every host interface and leak those credentials to the local network.
- 4. Deploy sample app (wait ~25s for Director to start)
- What This Demonstrates
- Architecture
- Useful Commands
- Director status
- List deployments
- Check VM container (filtered to this Director's network, so an unrelated
- container named "c-something" on your machine is not picked up)
- Reach the app from the host browser (deploy-sample.sh sets this up for you)
- Monit status inside VM
- Director logs
- Cleanup (the c- filter is scoped to bosh-default so this cannot force-remove
- unrelated containers on your machine)
- Troubleshooting
- `Timed out pinging VM '<c-uuid>' with agent '<uuid>' after 600 seconds`
- Reading BOSH agent logs
- The deploy is taking longer than the README says
- `app not responding yet` after a successful deploy
- Dev Workarounds (Not Production)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Docker Desktop (Apple Silicon

### Technology and requirements: Prerequisites

> **macOS** on Apple Silicon

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 41,010 |
| Go | 2,074 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- sample-release/src/sample-app/go.mod (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-09-21T11:26:20Z
- Last pushed: 2026-09-18T21:47:16Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cloud-foundry-graviton)
- [README](https://github.com/aws-samples/sample-cloud-foundry-graviton/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cloud-foundry-graviton/issues)
- [Releases](https://github.com/aws-samples/sample-cloud-foundry-graviton/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
