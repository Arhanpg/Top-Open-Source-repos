# aws-samples/sample-eks-inference-on-trainium

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-inference-on-trainium](https://github.com/aws-samples/sample-eks-inference-on-trainium)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-inference-on-trainium/blob/main/README.md)
- README blob SHA: 70817d9936f1e97992436b702224481a0efc7588
- README bytes captured: 35890
- README truncated at capture limit: False
- Repository ID: 1431513381
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:04:25+00:00

### Short excerpt (up to 300 words)

> **Tools:** Terraform, kubectl, helm, See CONTRIBUTING for more

### README headings

- Deploy and Benchmark GPT-OSS-20B on AWS Trainium with Amazon EKS
- Prerequisites
- Section 1: Infrastructure
- 1. Reserve Trainium capacity
- 2. Apply Terraform
- 3. Export the outputs
- 4. Check the infrastructure
- Section 2: Serving inference
- 1. Compile ahead of time
- 2. Deploy the vLLM endpoint
- Send requests
- 3. (Optional) Deploy Ray Serve
- Section 3: Observability
- 1. Metrics
- 2. Collection
- 3. Dashboards
- Section 4: Benchmark
- 1. What to measure
- 2. Run the benchmark
- 3. Visualize the results
- 4. Use the results
- Section 5: Teardown
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> **Tools:** Terraform, kubectl, helm,

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 61,291 |
| Go Template | 24,612 |
| Python | 22,284 |
| Dockerfile | 4,213 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- rayserve-serving/Chart.yaml (capture: captured)
- vllm-serving/Chart.yaml (capture: captured)
- terraform/container-images/ray-gpu/Dockerfile (capture: captured)
- terraform/container-images/ray-neuron/Dockerfile (capture: captured)
- terraform/container-images/vllm-gpu/Dockerfile (capture: captured)
- terraform/container-images/vllm-neuron-perf/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-10-30T13:05:55Z
- Last pushed: 2026-10-30T13:05:51Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-inference-on-trainium)
- [README](https://github.com/aws-samples/sample-eks-inference-on-trainium/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-inference-on-trainium/issues)
- [Releases](https://github.com/aws-samples/sample-eks-inference-on-trainium/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
