# aws-samples/argocd-on-amazon-eks-workshop

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/argocd-on-amazon-eks-workshop](https://github.com/aws-samples/argocd-on-amazon-eks-workshop)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/argocd-on-amazon-eks-workshop/blob/main/README.md)
- README blob SHA: 6af3afb104b64a091633ad0de15c178ebd14942e
- README bytes captured: 11141
- README truncated at capture limit: False
- Repository ID: 691000676
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-29T10:54:04+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- ArgoCD on Amazon EKS Workshop
- Use Cases
- Module 1: Setup
- Module 2: Platform
- Deploy EKS Addons
- Deploy Tenants/Teams
- Verify Namespaces
- Module 3: Workloads in Stage
- Access Application UI
- TODO we need script to wait for url to be OK/200
- wait-lb http://$(kubectl --context prod-cluster get svc -n ui ui-nlb -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
- Module 4: Day 2 Operations
- Access Application UI in Prod
- TODO we need script to wait for url to be OK/200
- wait-lb http://$(kubectl --context prod-cluster get svc -n ui ui-nlb -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
- Update Workload in Production
- Clean
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 48,186 |
| Shell | 7,973 |
| Smarty | 2,354 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- gitops/platform/charts/teams/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 30
- Forks at capture: 22
- Last updated: 2025-10-10T09:37:00Z
- Last pushed: 2023-12-07T17:16:08Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/argocd-on-amazon-eks-workshop)
- [README](https://github.com/aws-samples/argocd-on-amazon-eks-workshop/blob/main/README.md)
- [Issues](https://github.com/aws-samples/argocd-on-amazon-eks-workshop/issues)
- [Releases](https://github.com/aws-samples/argocd-on-amazon-eks-workshop/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
