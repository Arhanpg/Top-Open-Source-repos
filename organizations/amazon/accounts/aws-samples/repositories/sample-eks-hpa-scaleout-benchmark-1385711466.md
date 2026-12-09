# aws-samples/sample-eks-hpa-scaleout-benchmark

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-hpa-scaleout-benchmark](https://github.com/aws-samples/sample-eks-hpa-scaleout-benchmark)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-hpa-scaleout-benchmark/blob/main/README.md)
- README blob SHA: 9410afa8b2723866ad4d68e850c3759c7d592371
- README bytes captured: 12436
- README truncated at capture limit: False
- Repository ID: 1385711466
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:00:48+00:00

### Short excerpt (up to 300 words)

> 1. Each matrix cell AWS account with permissions See SECURITY.md for the

### README headings

- HPA Scale-Out Latency Benchmark for Amazon EKS
- Repository layout
- How it works
- Prerequisites
- Quick start — run one cell
- 1. Create the cluster (Karpenter, NodePool, EC2NodeClass all wired in).
- Standard tier:
- Provisioned tier:  ./clusters/create-cluster.sh hpa-bench-xl tier-xl
- 2. (buffer arm only) add warm headroom — pick ONE:
- or: kubectl apply -f karpenter/capacity-buffer.yaml   # Karpenter v1.14+ alpha gate
- 3. Deploy the workload and wait for the 10-pod baseline to be Ready.
- 4. Run the benchmark IN THE FOREGROUND (same target on every cell for fairness).
- ... streams progress; prints "RESULTS CAPTURED" when data is on disk.
- 5. Validate data quality — only trust runs marked OK.
- Run the full matrix
- Interpreting the results
- Benchmark integrity rules
- Cleanup
- Security
- Version notes
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How it works

> 1. Each matrix cell

### Technology and requirements: Prerequisites

> AWS account with permissions

### Limitations and security: Security

> See SECURITY.md for the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 24,324 |
| Python | 5,926 |
| JavaScript | 1,338 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-10-06T13:05:44Z
- Last pushed: 2026-10-06T05:51:04Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-hpa-scaleout-benchmark)
- [README](https://github.com/aws-samples/sample-eks-hpa-scaleout-benchmark/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-hpa-scaleout-benchmark/issues)
- [Releases](https://github.com/aws-samples/sample-eks-hpa-scaleout-benchmark/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
