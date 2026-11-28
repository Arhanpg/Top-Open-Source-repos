# Azure/cyclecloud-slurm

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/cyclecloud-slurm](https://github.com/Azure/cyclecloud-slurm)
- Default branch: master
- README: [Open upstream README](https://github.com/Azure/cyclecloud-slurm/blob/master/README.md)
- README blob SHA: 362508f851cb7e2e973118475748e2e282e8e6da
- README bytes captured: 58098
- README truncated at capture limit: False
- Repository ID: 140768259
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Azure CycleCloud project to enable users to create, configure, and use Slurm HPC clusters.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T17:42:20+00:00

### Short excerpt (up to 300 words)

> CycleCloud Slurm Clusters in Nodeset=mydynamicns Feature=mydyn PartitionName=mydynamic Nodes=mydynamicns

### README headings

- Table of Contents:
- Managing Slurm Clusters in 4.0.12
- Making Cluster Changes
- First update a copy of the slurm template (shown as ./MODIFIED_SLURM.txt below)
- azslurm scale will configure the partition and restart slurmctld
- - this generally has no impact on the running workload
- No longer pre-creating execute nodes
- Creating additional partitions
- Any new parameters [SpecialGPUMachineType, MaxSpecialGPUCoreCount] should be added n the [[parameters]] section
- Custom Partition name
- Dynamic Partitions
- Creating dynamic nodeset and partition using slurm.dynamic_config=-Z --conf "Feature=mydyn"
- Using Dynamic Partitions to Autoscale
- Note for dynamic GPU partitions:
- Dynamic Scaledown
- Manual scaling
- Slurm Job Accounting
- Cost Reporting
- Topology
- Number of Nodes in sw00: 6
- Number of Nodes in sw01: 12
- Number of Nodes in sw02: 1
- Number of Nodes in sw03: 8
- Number of Nodes in block1: 18
- ClusterUUID and CliqueID: b78ed242-7b98-426f-b194-b76b8899f4ec 32766
- Number of Nodes in block2: 16
- ClusterUUID and CliqueID: cc79d754-915f-408b-b1c3-b8c3aa6668ab 32766
- Number of Nodes in block3: 8
- ClusterUUID and CliqueID: 0e568355-d588-4a53-8166-8200c2c1ef55 32766
- Number of Nodes in block4: 9

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> CycleCloud Slurm Clusters in

### Features and capabilities: Creating dynamic nodeset and partition using slurm.dynamic_config=-Z --conf "Feature=mydyn"

> Nodeset=mydynamicns Feature=mydyn PartitionName=mydynamic Nodes=mydynamicns

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 521,538 |
| Shell | 61,004 |
| Ruby | 4,973 |
| Lua | 1,907 |
| HTML | 563 |
| Dockerfile | 122 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- azure-slurm-exporter/pyproject.toml (capture: captured) — dependency clues: aiohttp, prometheus_client, pytest, pytest-asyncio, pyyaml
- azure-slurm-install/setup.py (capture: captured)
- azure-slurm/setup.py (capture: captured)
- util/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 84
- Forks at capture: 58
- Last updated: 2026-09-30T21:22:08Z
- Last pushed: 2026-11-18T18:05:11Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/cyclecloud-slurm)
- [README](https://github.com/Azure/cyclecloud-slurm/blob/master/README.md)
- [Issues](https://github.com/Azure/cyclecloud-slurm/issues)
- [Releases](https://github.com/Azure/cyclecloud-slurm/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
