# aws-samples/sample-llm-inference-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-llm-inference-on-eks](https://github.com/aws-samples/sample-llm-inference-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-llm-inference-on-eks/blob/main/README.md)
- README blob SHA: 4c25879425edebf9ae250c5b84644f3696046d95
- README bytes captured: 15882
- README truncated at capture limit: False
- Repository ID: 1293141512
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

LLM inference on Amazon EKS with NVIDIA GPUs — SGLang/vLLM, multi-node EFA, PD disaggregation

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:53:15+00:00

### Short excerpt (up to 300 words)

> aws service-quotas get-service-quota \ kubectl delete -f k8s-manifest/genai-perf/genai-perf-triton-2606.yaml kubectl apply -f k8s-manifest/infra/ See CONTRIBUTING for more

### README headings

- LLM Inference on Amazon EKS with NVIDIA GPUs
- Table of Contents
- Repository Layout
- Deployment Shapes
- Creating a Cluster
- "Running On-Demand G and VT instances" (vCPUs) — entry-level g6e manifests
- "Running On-Demand P instances" (vCPUs) — flagship p5/p5en examples (GLM-5.2, DeepSeek-R1/V3)
- Path A — EKS Auto Mode
- cluster prerequisites: GPU NodePool + PriorityClass
- Path B — Terraform
- Prerequisites
- Quick Start
- cluster prerequisites (Terraform path: priority-class.yaml only — see Prerequisites)
- deploy the model
- wait for weights download + engine start
- test the OpenAI-compatible endpoint
- Load Testing
- Operational Notes
- Cleanup
- the model(s) you deployed
- any LWS deployments
- optional components
- verify no GPU nodes remain (may take a few minutes to consolidate)
- path A (Auto Mode)
- path B (Terraform) — ordered destroy, not a bare `terraform destroy`
- Contributing
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: "Running On-Demand P instances" (vCPUs) — flagship p5/p5en examples (GLM-5.2, DeepSeek-R1/V3)

> aws service-quotas get-service-quota \

### Architecture and design: optional components

> kubectl delete -f k8s-manifest/genai-perf/genai-perf-triton-2606.yaml

### Technology and requirements: cluster prerequisites: GPU NodePool + PriorityClass

> kubectl apply -f k8s-manifest/infra/

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 35,267 |
| Shell | 2,595 |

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
- Stars at capture: 5
- Forks at capture: 2
- Last updated: 2026-10-03T11:50:01Z
- Last pushed: 2026-10-03T11:49:57Z
- Topics: aws, deepseek, efa, genai, glm, karpenter, llm-inference, nvidia-gpu, sglang, vllm

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-llm-inference-on-eks)
- [README](https://github.com/aws-samples/sample-llm-inference-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-llm-inference-on-eks/issues)
- [Releases](https://github.com/aws-samples/sample-llm-inference-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
