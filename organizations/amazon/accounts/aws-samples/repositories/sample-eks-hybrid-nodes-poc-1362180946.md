# aws-samples/sample-eks-hybrid-nodes-poc

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-hybrid-nodes-poc](https://github.com/aws-samples/sample-eks-hybrid-nodes-poc)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-hybrid-nodes-poc/blob/main/README.md)
- README blob SHA: 35cf1a3482b7730ad1ee7df4a311affe6bce72ca
- README bytes captured: 20950
- README truncated at capture limit: False
- Repository ID: 1362180946
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

EKS Hybrid Nodes proof-of-concept (PoC) template

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:02:00+00:00

### Short excerpt (up to 300 words)

> First render the node curl -OL 'https://hybrid-assets.eks.amazonaws.com/releases/latest/bin/linux/amd64/nodeadm' # Have these ready before

### README headings

- EKS Hybrid Nodes proof-of-concept (PoC) template
- Layout
- 0. Prerequisites
- 1. Create an EKS cluster enabled with EKS Auto Mode and EKS Hybrid Nodes
- Existing VPC subnets (from step 0)
- On-prem networks
- 2. Prepare SSM credentials and join the on-prem nodes
- 2a. Create the Hybrid Nodes IAM role (using CloudFormation template)
- Download the official template from the aws/eks-hybrid repo
- Render the parameters and deploy
- 2b. Create the SSM hybrid activation
- Capture SSM Activation ID and Code values
- Print both once so you can copy them to a safe place.
- 2c. Grant the role cluster access (EKS access entry)
- 2c.1. Add the access-entry read permission to the role
- verify
- 2d. Install `nodeadm` and join each on-prem host
- 1. Download the hybrid-nodes CLI (pick your architecture)
- curl -OL 'https://hybrid-assets.eks.amazonaws.com/releases/latest/bin/linux/arm64/nodeadm' # ARM
- 2. Install dependencies (containerd, kubelet, kubectl, SSM agent).
- Replace <K8S_VERSION> with your cluster's Kubernetes minor version,
- e.g. 1.36  -  it must match the K8S_VERSION used in step 1.
- 3. Join the cluster using the rendered config
- 2e. Verify and label the nodes
- 3. Install kube-proxy + CoreDNS (managed add-ons, mixed-mode)
- kube-proxy first
- CoreDNS with mixed-mode placement + same-zone routing
- Watch both add-ons (CoreDNS pods stay Pending until Cilium is up)
- 4. Install Cilium (AWS-maintained build)
- 5a. OPTION A  -  Cilium BGP Control Plane

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 2d. Install `nodeadm` and join each on-prem host

> First render the node

### Architecture and design: 1. Download the hybrid-nodes CLI (pick your architecture)

> curl -OL 'https://hybrid-assets.eks.amazonaws.com/releases/latest/bin/linux/amd64/nodeadm' #

### Technology and requirements: 0. Prerequisites

> Have these ready before

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| YAML | 11,573 |
| JSON | 1,988 |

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
- Last updated: 2026-09-29T14:47:58Z
- Last pushed: 2026-09-09T07:10:38Z
- Topics: amazon-eks, cilium, eks-hybrid-nodes, hybrid-cloud, kubernetes-networking, vxlan

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-hybrid-nodes-poc)
- [README](https://github.com/aws-samples/sample-eks-hybrid-nodes-poc/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-hybrid-nodes-poc/issues)
- [Releases](https://github.com/aws-samples/sample-eks-hybrid-nodes-poc/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
