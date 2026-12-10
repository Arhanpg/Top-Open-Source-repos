# aws-samples/sample-multi-region-job-routing-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-region-job-routing-on-eks](https://github.com/aws-samples/sample-multi-region-job-routing-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-region-job-routing-on-eks/blob/main/README.md)
- README blob SHA: ea1584c802bedb7cde53c62e3268f602b14a5861
- README bytes captured: 25586
- README truncated at capture limit: False
- Repository ID: 1267238818
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T08:58:33+00:00

### Short excerpt (up to 300 words)

> make chaos-region-dry # All-cells-dry: docs/security/threat-model.md — STRIDE-style threat

### README headings

- Isaac Sim Multi-Region Platform (POC)
- What this is
- What this is NOT
- Security
- Data security & encryption
- Per-service security guidelines (other services)
- Quick start
- 1. Render the gitignored tfvars from the .example template + env vars.
- The state-bucket name is derived from your account ID; the Grafana
- admin password is fetched from your secret store of choice.
- 2. Bootstrap remote state (one-time, per AWS account).
- Creates the S3 tfstate bucket. State locking uses S3 native locks
- (use_lockfile=true) — no DynamoDB table is provisioned.
- 3. (Optional) Edit the rendered 00.global/vars/dev.tfvars to add cells,
- tune quotas, etc. Never commit this file — it's gitignored.
- 4. Apply every module in sequence. The Makefile passes -backend-config
- flags at terraform-init time, so account IDs never enter source control.
- Local development setup
- macOS / Linuxbrew
- Repo layout
- Versions
- Adding a new cell
- What Plan 2 enables
- What Plan 3 enables
- What Plan 4 enables
- Stress testing (flooding the cells with real load)
- What to watch (open these before submitting)
- Karpenter node scale-out, both cells, with capacity-type
- NodeClaims — watch spot InsufficientCapacity / MaxSpotInstanceCountExceeded appear
- Burst state + on-demand NodePool presence (the headline)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture §Data Flow Happy path, §Verification test 1.

> make chaos-region-dry # All-cells-dry:

### Limitations and security: Security

> docs/security/threat-model.md — STRIDE-style threat

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 204,795 |
| Shell | 150,423 |
| Go | 79,700 |
| Makefile | 11,509 |
| Dockerfile | 5,924 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- controllers/go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/fsnotify/fsnotify
- controllers/cmd/burst-coordinator/Dockerfile (capture: captured)
- controllers/cmd/isaac-sim-job-runner/Dockerfile (capture: captured)
- controllers/cmd/kueue-manager-with-aws/Dockerfile (capture: captured)
- controllers/cmd/spot-routing/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 2
- Last updated: 2026-10-17T23:36:45Z
- Last pushed: 2026-07-03T16:03:52Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-region-job-routing-on-eks)
- [README](https://github.com/aws-samples/sample-multi-region-job-routing-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-region-job-routing-on-eks/issues)
- [Releases](https://github.com/aws-samples/sample-multi-region-job-routing-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
