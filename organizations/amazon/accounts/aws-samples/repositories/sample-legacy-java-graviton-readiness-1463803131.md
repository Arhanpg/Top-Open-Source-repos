# aws-samples/sample-legacy-java-graviton-readiness

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-legacy-java-graviton-readiness](https://github.com/aws-samples/sample-legacy-java-graviton-readiness)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-legacy-java-graviton-readiness/blob/main/README.md)
- README blob SHA: 06ca4160db7c7942642fe8db5f41207ad8eb737e
- README bytes captured: 42100
- README truncated at capture limit: False
- Repository ID: 1463803131
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Lab scripts that measure which JDK 8 patch versions behave correctly on AWS Graviton4/5 hosts and in containers (EC2, Amazon EKS), plus a read-only self-check script.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:47:38+00:00

### Short excerpt (up to 300 words)

> The values below are bash 3.2 or later, The EC2 hosts have

### README headings

- Legacy JDK 8 readiness for AWS Graviton
- What the labs measure
- Measured minimum versions and settings
- Repository layout
- Prerequisites
- IAM permissions
- Quick start
- 0. Check a JDK you already run and the native libraries of your application
- (no AWS calls, read-only)
- 1. Download JDKs of the catalog on a host (checks SHA-256 before extracting)
- 2. Create the EC2 test hosts (dry run first)
- 3. Start your run script on a host; it calls the lab scripts and uploads results to
- $JVMLAB_RESULTS (see "Writing a run script" below)
- 4. EKS lab: create the cluster, run the Jobs on the m8g and the m9g nodes, delete the cluster
- 5. Delete everything of the run and verify
- Writing a run script
- Script reference
- lib/fetch-jdk.sh
- jdk-matrix/run-matrix.sh
- jdk-matrix/flags-to-csv.sh
- jdk-matrix/libjvm-lse.sh
- jdk-matrix/run-sanity.sh
- jdk-matrix/self-check.sh
- cgroup-lab/docker/run-docker-matrix.sh
- cgroup-lab/docker/run-thread-matrix.sh
- cgroup-lab/eks/eks-up.sh
- cgroup-lab/eks/run-eks-matrix.sh
- cgroup-lab/eks/eks-down.sh
- infra/ec2-up.sh
- infra/ec2-exec.sh

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> The values below are

### Technology and requirements: Prerequisites

> bash 3.2 or later,

### Limitations and security: Security considerations

> The EC2 hosts have

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 220,130 |
| Java | 43,435 |
| Python | 3,912 |
| Go Template | 2,724 |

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
- Forks at capture: 0
- Last updated: 2026-11-19T07:49:32Z
- Last pushed: 2026-11-19T07:48:56Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-legacy-java-graviton-readiness)
- [README](https://github.com/aws-samples/sample-legacy-java-graviton-readiness/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-legacy-java-graviton-readiness/issues)
- [Releases](https://github.com/aws-samples/sample-legacy-java-graviton-readiness/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
