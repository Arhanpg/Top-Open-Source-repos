# aws-samples/aws-parallelcluster-monitoring

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-parallelcluster-monitoring](https://github.com/aws-samples/aws-parallelcluster-monitoring)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-parallelcluster-monitoring/blob/main/README.md)
- README blob SHA: ee398aabafd630a9f85f77e0a2eeb47070787904
- README bytes captured: 52497
- README truncated at capture limit: False
- Repository ID: 303421638
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Monitoring Dashboard for AWS ParallelCluster AWS ParallelCluster & AWS PCS + Amazon RES virtual desktops

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T11:17:50+00:00

### Short excerpt (up to 300 words)

> High-level cluster view: Slurm **Dual-platform**: works on both In your pcluster.yaml, add ParallelCluster HeadNode / PCS ParallelCluster 3.10–3.13 are past **Grafana password**: random 32-char

### README headings

- HPC Cluster Monitoring Dashboard <br/> for AWS ParallelCluster & AWS PCS <br/> + Amazon RES virtual desktops
- Features
- Dashboards
- Screenshots
- Landing page
- Dashboard list
- Cluster Summary
- Compute Node List
- Compute Node Details
- GPU Node List
- Cluster Costs
- Quickstart — ParallelCluster
- Native Slurm metrics (ParallelCluster 3.15 and later)
- Quickstart — AWS PCS
- 1. Enable Slurm OpenMetrics on your cluster
- 2. Install on your node groups
- Standard configuration (node lifecycle actions)
- Launch template configuration (user data)
- 3. IAM instance profile permissions
- Access Grafana
- Optional: Cognito SSO
- 1. Create a Grafana app client in your existing Cognito user pool, which
- needs a prefix or custom domain. <grafana-host> is localhost:8443 for
- SSM port forwarding, or your ALB's host name, such as
- grafana.example.com.
- 2. Store the config as an SSM SecureString. The name is
- /parallelcluster/<cluster-name>/grafana/cognito on ParallelCluster and
- /pcs/<cluster-id>/grafana/cognito on AWS PCS.
- 3. Re-run the installer on the head/login node (or create the cluster)
- Testing from a fork

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Cluster Summary

> High-level cluster view: Slurm

### Features and capabilities: Features

> **Dual-platform**: works on both

### Getting started and usage: Quickstart — ParallelCluster

> In your pcluster.yaml, add

### Architecture and design: Architecture

> ParallelCluster HeadNode / PCS

### Technology and requirements: Supported platforms

> ParallelCluster 3.10–3.13 are past

### Limitations and security: Security

> **Grafana password**: random 32-char

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 538,397 |
| Shell | 183,901 |
| HTML | 7,455 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- .github/ci/requirements.txt (capture: captured) — dependency clues: pathspec, pyyaml, yamllint

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 41
- Forks at capture: 30
- Last updated: 2026-11-27T01:46:41Z
- Last pushed: 2026-11-27T11:47:28Z
- Topics: aws, aws-parallelcluster, gpu, grafana-dashboard, hpc, metrics, monitoring, parallelcluster, res, slurm

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-parallelcluster-monitoring)
- [README](https://github.com/aws-samples/aws-parallelcluster-monitoring/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-parallelcluster-monitoring/issues)
- [Releases](https://github.com/aws-samples/aws-parallelcluster-monitoring/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
