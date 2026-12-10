# aws-samples/sample-self-Managed-Kubernetes-Cluster-to-Amazon-EKS-migration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-self-Managed-Kubernetes-Cluster-to-Amazon-EKS-migration](https://github.com/aws-samples/sample-self-Managed-Kubernetes-Cluster-to-Amazon-EKS-migration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-self-Managed-Kubernetes-Cluster-to-Amazon-EKS-migration/blob/main/README.md)
- README blob SHA: 8e821edb197d6366b18e3dfe3aa7b0407a5e7398
- README bytes captured: 14144
- README truncated at capture limit: False
- Repository ID: 1197411651
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A practical guide for migrating production Kubernetes clusters to Amazon EKS, covering planning frameworks, migration challenges from real enterprise deployments. Refer AWS APG post- https://docs.aws.amazon.com/prescriptive-guidance/latest/migrating-self-managed-kubernetes-clusters-to-amazon-eks/introduction.html

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:15:12+00:00

### Short excerpt (up to 300 words)

> graph LR A[Source Cluster<br/>Self-Managed **Persistent Volume data** is

### README headings

- Migrating a Large-Scale Enterprise-Grade Self-Managed Kubernetes Cluster to Amazon EKS
- How It Works
- Project Structure
- Generated at Runtime
- Prerequisites
- Target EKS Cluster Recommendations
- Step 1 — Extract from Source Cluster
- What It Extracts (10 Steps)
- Step 2 — Migrate to Amazon EKS
- Dry run — preview all phases without applying anything
- Full migration
- Resume from a specific phase (e.g., after fixing errors in phase 3)
- CLI Options
- Migration Phases & Validation
- Key Design Decisions
- Metadata Sanitization
- Secret Safety
- Storage Provisioner Remapping
- Networking Adaptations
- System Resource Filtering
- Migration Report
- Recommended Migration Workflow
- Limitations & Manual Steps
- Rollback / Cleanup Migrated Resources from EKS
- Switch kubectl to target EKS
- Preview what will be deleted (safe, no changes)
- Actually rollback (will ask for confirmation)
- Skip confirmation prompt
- Use a custom report path
- Security

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How It Works

> graph LR A[Source Cluster<br/>Self-Managed

### Limitations and security: Limitations & Manual Steps

> **Persistent Volume data** is

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 56,952 |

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
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-10-05T01:54:51Z
- Last pushed: 2026-06-11T07:15:59Z
- Topics: amazon-eks, kubernetes, migration-tool

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-self-Managed-Kubernetes-Cluster-to-Amazon-EKS-migration)
- [README](https://github.com/aws-samples/sample-self-Managed-Kubernetes-Cluster-to-Amazon-EKS-migration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-self-Managed-Kubernetes-Cluster-to-Amazon-EKS-migration/issues)
- [Releases](https://github.com/aws-samples/sample-self-Managed-Kubernetes-Cluster-to-Amazon-EKS-migration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
