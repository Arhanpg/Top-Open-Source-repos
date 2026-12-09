# aws-samples/sample-eks-hybrid-nodes-raspberry-pi

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-hybrid-nodes-raspberry-pi](https://github.com/aws-samples/sample-eks-hybrid-nodes-raspberry-pi)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-hybrid-nodes-raspberry-pi/blob/main/README.md)
- README blob SHA: 5e2410523299d0e99ffb298a39cf3ee102b446bd
- README bytes captured: 15272
- README truncated at capture limit: False
- Repository ID: 947757633
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:02:25+00:00

### Short excerpt (up to 300 words)

> Amazon EKS Hybrid Nodes Clone the repository: git **Raspberry Pi 4** or

### README headings

- EKS Hybrid Nodes on Raspberry Pi
- Table of Contents
- Introduction
- Architecture
- Prerequisites
- Hardware Requirements
- Software Requirements
- Getting Started
- Setup Process
- 1. AWS Infrastructure Setup
- Deploy AWS infrastructure using Terraform
- Setup Karpenter and Kube Proxy
- Replace "ap-southeast-1" with your AWS region
- VPN Server Setup
- Switch to root user
- Get the public key
- Get the client private key
- 2. Raspberry Pi Setup
- Public key from AWS server (/etc/wireguard/public.key)
- Your EC2 instance's public IP
- WireGuard server network, AWS VPC CIDR & EKS Service CIDR
- Verify connection
- View setup instructions from the folder containing your terraform files
- 3. Setup CNI
- New installation
- Or update existing
- First get the endpoint
- Then use it in the patch command
- Verification
- Check node status

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Amazon EKS Hybrid Nodes

### Getting started and usage: Getting Started

> Clone the repository: git

### Technology and requirements: Hardware Requirements

> **Raspberry Pi 4** or

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 18,859 |
| Smarty | 5,372 |
| Shell | 1,688 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- examples/ultrasonic-demo/ultrasonic-backend/Dockerfile (capture: captured)
- examples/ultrasonic-demo/ultrasonic-backend/requirements.txt (capture: captured) — dependency clues: boto3, lgpio
- examples/ultrasonic-demo/ultrasonic-frontend/Dockerfile (capture: captured)
- examples/ultrasonic-demo/ultrasonic-frontend/requirements.txt (capture: captured) — dependency clues: boto3, flask, flask-cors, gunicorn, python-dotenv

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 15
- Forks at capture: 4
- Last updated: 2026-09-08T15:33:28Z
- Last pushed: 2026-04-21T18:12:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-hybrid-nodes-raspberry-pi)
- [README](https://github.com/aws-samples/sample-eks-hybrid-nodes-raspberry-pi/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-hybrid-nodes-raspberry-pi/issues)
- [Releases](https://github.com/aws-samples/sample-eks-hybrid-nodes-raspberry-pi/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
