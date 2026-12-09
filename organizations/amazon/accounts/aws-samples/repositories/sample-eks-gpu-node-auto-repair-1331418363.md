# aws-samples/sample-eks-gpu-node-auto-repair

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-gpu-node-auto-repair](https://github.com/aws-samples/sample-eks-gpu-node-auto-repair)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-gpu-node-auto-repair/blob/main/README.md)
- README blob SHA: 71e8ddaa601b727023f632809131a0cd8eeb7e62
- README bytes captured: 35722
- README truncated at capture limit: False
- Repository ID: 1331418363
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:00:25+00:00

### Short excerpt (up to 300 words)

> make g6e-up # all The flow below is An AWS account with

### README headings

- sample-eks-gpu-node-auto-repair
- How it works
- Paths
- Prerequisites
- Cost warning
- Quickstart (g6e path)
- Prereqs: export your AWS context (both optional; region defaults to us-west-2).
- --- Quickstart: stand up, run the self-heal demo, tear down ---
- --- Or run the infra layers individually (same as g6e-up, step by step) ---
- --- Or drive the workload steps by hand (instead of g6e-demo) ---
- Watch the chain in another terminal:
- kubectl get nodes,nodeclaims -w
- kubectl get jobset -o wide -w
- Fault injection
- Diagnostics without SSH
- Preflight
- Quickstart (p5en/EFA path — multi-node H200 FSDP)
- Prereqs: your AWS context + the capacity reservation to provision p5en from
- (p5en.48xlarge is capacity-constrained; supply an ODCR or Capacity Block for ML).
- --- Quickstart: stand up, run the self-heal demo, tear down ---
- --- Or run the infra layers individually (same as p5en-efa-up, step by step) ---
- --- Or drive the workload steps by hand (instead of p5en-efa-demo) ---
- Watch the chain in another terminal:
- kubectl get nodes,nodeclaims -w
- kubectl get jobset -o wide -w
- Known issue: hugepages requests can block Karpenter node provisioning
- Quickstart (MNG paths)
- mng-g6e (single-GPU L40S, Managed Node Group)
- Prereqs: export your AWS context (both optional; region defaults to us-west-2).
- --- Quickstart: stand up, run the self-heal demo, tear down ---

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: --- Quickstart: stand up, run the self-heal demo, tear down ---

> make g6e-up # all

### Architecture and design: How it works

> The flow below is

### Technology and requirements: Prerequisites

> An AWS account with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 109,674 |
| HCL | 56,637 |
| Python | 16,014 |
| Makefile | 7,472 |
| Dockerfile | 1,330 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- src/g6e/Dockerfile (capture: captured)
- src/g6e/requirements.txt (capture: captured) — dependency clues: accelerate, datasets, peft, pytest, torch, transformers
- src/p5en-efa/Dockerfile (capture: captured)
- src/p5en-efa/requirements.txt (capture: captured) — dependency clues: datasets, pytest, torch, transformers

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 1
- Last updated: 2026-11-03T06:33:28Z
- Last pushed: 2026-11-03T06:38:16Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-gpu-node-auto-repair)
- [README](https://github.com/aws-samples/sample-eks-gpu-node-auto-repair/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-gpu-node-auto-repair/issues)
- [Releases](https://github.com/aws-samples/sample-eks-gpu-node-auto-repair/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
