# Azure/kube-advisor

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/kube-advisor](https://github.com/Azure/kube-advisor)
- Default branch: master
- README: [Open upstream README](https://github.com/Azure/kube-advisor/blob/master/README.md)
- README blob SHA: 9539efaa6ccda8565d0f42b9521436f4728a5f28
- README bytes captured: 1177
- README truncated at capture limit: False
- Repository ID: 145158120
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Check if containers are using resource and request limits and other useful things.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T01:51:37+00:00

### Short excerpt (up to 300 words)

> kube-advisor is a diagnostic tool for Kubernetes clusters. At the moment, it returns pods that are missing resource and request limits.

### README headings

- kube-advisor
- Running in a Kubernetes cluster without RBAC enabled
- kubectl run --rm -i -t kube-advisor --image=mcr.microsoft.com/aks/kubeadvisor --restart=Never
- Running in a Kubernetes cluster with RBAC enabled
- Create the service account and cluster role binding
- kubectl apply -f https://raw.githubusercontent.com/Azure/kube-advisor/master/sa.yaml?token=ABLLDqUpCcBLHrAoMNOCwSahn4b-hwKKks5bl-0QwA%3D%3D
- Run the pod
- kubectl run --rm -i -t kube-advisor --image=mcr.microsoft.com/aks/kubeadvisor --restart=Never --overrides="{ \"apiVersion\": \"v1\", \"spec\": { \"serviceAccountName\": \"kube-advisor\" } }"
- If desired, delete the service account and cluster role binding
- kubectl delete -f https://raw.githubusercontent.com/Azure/kube-advisor/master/sa.yaml?token=ABLLDqUpCcBLHrAoMNOCwSahn4b-hwKKks5bl-0QwA%3D%3D

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: kube-advisor

> kube-advisor is a diagnostic tool for Kubernetes clusters. At the moment, it returns pods that are missing resource and request limits.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 5,758 |
| Dockerfile | 930 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 119
- Forks at capture: 31
- Last updated: 2026-11-26T08:08:10Z
- Last pushed: 2019-05-27T19:37:08Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/kube-advisor)
- [README](https://github.com/Azure/kube-advisor/blob/master/README.md)
- [Issues](https://github.com/Azure/kube-advisor/issues)
- [Releases](https://github.com/Azure/kube-advisor/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
