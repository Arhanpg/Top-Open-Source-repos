# Azure/cyclecloud-pbspro

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/cyclecloud-pbspro](https://github.com/Azure/cyclecloud-pbspro)
- Default branch: master
- README: [Open upstream README](https://github.com/Azure/cyclecloud-pbspro/blob/master/README.md)
- README blob SHA: 0869681c39ee63c39c61aecc0b6dc7f09819dbcc
- README bytes captured: 16665
- README truncated at capture limit: False
- Repository ID: 144634186
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Example Azure CycleCloud PBSpro cluster type

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T17:37:19+00:00

### Short excerpt (up to 300 words)

> Note: When using the

### README headings

- Azure CycleCloud OpenPBS project
- Versions
- Installing Manually
- Prerequisite: python3, 3.11 or newer, must be installed and in the PATH
- Optional, but recommended. Adds relevant resources and enables strict placement
- Optional. Sets up workq as a colocated, MPI focused queue and creates htcq for non-MPI workloads.
- Creates the azpbs autoscaler
- If you have jetpack available, you may use the following:
- ./generate_autoscale_json.sh --install-dir /opt/cycle/pbspro \
- --url $(jetpack config cyclecloud.config.web_server) \
- --cluster-name $(jetpack config cyclecloud.cluster.name)
- Otherwise insert your username, password, url, and cluster name here.
- lastly, run this to understand any changes that may be required.
- For example, you typically have to add the ungrouped and group_id resources
- to the /var/spool/pbs/sched_priv/sched_priv file and restart.
- [root@scheduler cyclecloud-pbspro]# azpbs validate
- ungrouped is not defined for line 'resources:' in /var/spool/pbs/sched_priv/sched_config. Please add this and restart PBS
- group_id is not defined for line 'resources:' in /var/spool/pbs/sched_priv/sched_config. Please add this and restart PBS
- Autoscale and scalesets
- Hooks
- Autoscale Hook
- Submission Hooks
- Configuring Resources
- Dynamic Resources
- azpbs cli
- azpbs buckets
- azpbs demand
- azpbs create_nodes
- azpbs delete_/remove_nodes
- azpbs shell

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installing Manually

> Note: When using the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 148,123 |
| Shell | 32,394 |
| Dockerfile | 122 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pbspro/setup.py (capture: captured)
- util/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 16
- Forks at capture: 30
- Last updated: 2026-10-15T21:22:09Z
- Last pushed: 2026-11-17T11:44:39Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/cyclecloud-pbspro)
- [README](https://github.com/Azure/cyclecloud-pbspro/blob/master/README.md)
- [Issues](https://github.com/Azure/cyclecloud-pbspro/issues)
- [Releases](https://github.com/Azure/cyclecloud-pbspro/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
