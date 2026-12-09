# aws-samples/sample-eks-aurora-writer-az-affinity

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-aurora-writer-az-affinity](https://github.com/aws-samples/sample-eks-aurora-writer-az-affinity)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-aurora-writer-az-affinity/blob/main/README.md)
- README blob SHA: 63c8bb1ddf8b05d3941055a6b1df64cd67ba49c7
- README bytes captured: 14691
- README truncated at capture limit: False
- Repository ID: 1470509940
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:53:37+00:00

### Short excerpt (up to 300 words)

> kubectl -n demo get az-rebalancer (one long-running pod, See CONTRIBUTING for more

### README headings

- Pods follow the RDS writer, without risking availability
- Deploy the demo
- Try it
- How it works
- What's here
- Opting a workload in
- Demo-grade choices
- Troubleshooting
- Manual deploy, step by step
- 1. Deploy the AWS resources (`./demo.sh deploy`)
- 2. Build and push the two images (`./demo.sh build`)
- 3. Apply the Kubernetes half (`./demo.sh apply`)
- The namespace, and the az-rebalancer's cluster-wide pieces (once per cluster).
- Karpenter: controller, then the resources it reconciles.
- The demo app and its own az-rebalancer.
- 4. Open the demo page (`./demo.sh ui`)
- Day-to-day
- Follow every decision (one JSON line each; routine status lines only when they change)
- Capacity grabbers: Pending = waiting for capacity in the writer AZ; Running = about to be used
- Pause / resume the rebalancer (pods stay where they are while it's stopped)
- Teardown
- render.sh needs these set, but a delete doesn't use their values.
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Capacity grabbers: Pending = waiting for capacity in the writer AZ; Running = about to be used

> kubectl -n demo get

### Architecture and design: How it works

> az-rebalancer (one long-running pod,

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 106,624 |
| Shell | 15,155 |
| Dockerfile | 907 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.lambda-layer-kubectl-v36, cdk-nag, constructs
- demo/Dockerfile (capture: captured)
- demo/requirements.txt (capture: captured) — dependency clues: Flask, PyMySQL, boto3, gunicorn, pg8000
- rebalancer/Dockerfile (capture: captured)
- rebalancer/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-30T12:30:25Z
- Last pushed: 2026-11-30T11:32:36Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-aurora-writer-az-affinity)
- [README](https://github.com/aws-samples/sample-eks-aurora-writer-az-affinity/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-aurora-writer-az-affinity/issues)
- [Releases](https://github.com/aws-samples/sample-eks-aurora-writer-az-affinity/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
