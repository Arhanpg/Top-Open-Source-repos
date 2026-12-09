# aws-samples/sample-eks-hybrid-nodes-gpu-burst-scaling

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-hybrid-nodes-gpu-burst-scaling](https://github.com/aws-samples/sample-eks-hybrid-nodes-gpu-burst-scaling)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-hybrid-nodes-gpu-burst-scaling/blob/main/README.md)
- README blob SHA: b285c59c4a9f0301171b4017c5b17626e5b53562
- README bytes captured: 31788
- README truncated at capture limit: False
- Repository ID: 1249679273
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:01:36+00:00

### Short excerpt (up to 300 words)

> This sample follows the

### README headings

- EKS Hybrid Nodes + Burst Scaling — LLM Inference Platform (VMware vSphere on-premises)
- Architecture
- How Burst Scaling Works
- Hybrid Nodes Gateway — Network Flow
- Request Flow: VPC Pod → Hybrid Pod
- Gateway Failover: Leader → Standby
- Amazon EKS Hybrid Nodes Gateway
- Deployment Instructions
- Prerequisites
- Phase 1: AWS Infrastructure
- Edit terraform.tfvars (region, onprem_node_cidr, remote_pod_cidr,
- customer_gateway_ip, customer_gateway_bgp_asn)
- Phase 2: On-premises vSphere hybrid node
- On the vSphere VM (after provisioning), run the bootstrap:
- Phase 2 alternative: `onprem_mode = "nested-hyperv"`
- Phase 3: Deploy Burst Scaling
- Phase 4: Verify
- Phase 5: Run Demo
- Manifests Documentation
- KEDA Scaling Triggers
- Observability
- Access Grafana
- Login: admin / <grafana_admin_password>
- Queue depth ratio (KEDA trigger)
- TTFT P95
- Is the burst tier actually serving? (should be > 0 while burst pods are Ready)
- GPU utilization
- Cost Analysis
- Troubleshooting
- On-premises hybrid node not joining (NotReady / not registered)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> This sample follows the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 198,002 |
| HCL | 95,974 |
| Go Template | 16,225 |
| Smarty | 9,383 |
| Python | 8,629 |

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
- Stars at capture: 0
- Forks at capture: 2
- Last updated: 2026-10-20T21:16:13Z
- Last pushed: 2026-10-20T21:16:07Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-hybrid-nodes-gpu-burst-scaling)
- [README](https://github.com/aws-samples/sample-eks-hybrid-nodes-gpu-burst-scaling/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-hybrid-nodes-gpu-burst-scaling/issues)
- [Releases](https://github.com/aws-samples/sample-eks-hybrid-nodes-gpu-burst-scaling/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
