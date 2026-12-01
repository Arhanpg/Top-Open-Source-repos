# Azure/sonic-buildimage-msft

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/sonic-buildimage-msft](https://github.com/Azure/sonic-buildimage-msft)
- Default branch: master
- README: [Open upstream README](https://github.com/Azure/sonic-buildimage-msft/blob/master/README.md)
- README blob SHA: 6440eca0487893aa161cb80e2ec825abee4f287e
- README bytes captured: 26473
- README truncated at capture limit: False
- Repository ID: 378285855
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

To gain access, please finish setting up this repository now at: 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T06:50:44+00:00

### Short excerpt (up to 300 words)

> *master builds*: *202605 builds*: For convenience, you can sudo apt-get install --allow-downgrades For convenience, you can

### README headings

- SONiC Image Azure Pipelines
- sonic-buildimage
- Build SONiC Switch Images
- Description
- Hardware
- Automated prerequisites installation and repository cloning
- Manual prerequisites installation
- Manual clone the repository with all the git submodules
- Usage
- Ensure the 'overlay' module is loaded on your development system
- Enter the source directory
- (Optional) Checkout a specific branch. By default, it uses master branch.
- For example, to checkout the branch 201911, use "git checkout 201911"
- Execute make init once after cloning the repo,
- or after fetching remote repo with submodule updates
- Execute make configure once to configure ASIC
- Build SONiC image with 4 jobs in parallel.
- Note: You can set this higher, but 4 is a good number for most cases
- and is well-tested.
- Build performance tips
- Add to rules/config.user (persists across rebases):
- Usage for ARM Architecture
- Execute make configure once to configure ASIC and ARCH
- Execute make configure once to configure ASIC and ARCH for cross-compilation build
- Execute Arm32 build using cross-compilation environment
- Execute make configure once to configure ASIC and ARCH
- example:
- build debian stretch required targets
- build ONIE image
- build EOS image

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> *master builds*: *202605 builds*:

### Getting started and usage: Automated prerequisites installation and repository cloning

> For convenience, you can

### Architecture and design: Usage for ARM Architecture

> sudo apt-get install --allow-downgrades

### Technology and requirements: Automated prerequisites installation and repository cloning

> For convenience, you can

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C | 49,766,075 |
| Python | 28,047,713 |
| Jinja | 5,331,688 |
| Shell | 2,940,095 |
| Makefile | 1,222,271 |
| C++ | 580,120 |
| Rust | 223,991 |
| M4 | 20,092 |
| Assembly | 6,905 |
| Perl | 5,949 |
| HTML | 1,408 |
| Dockerfile | 486 |
| Linker Script | 395 |
| Vim Script | 234 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- dockers/docker-basic_router/Dockerfile (capture: captured)
- platform/s3ip-sysfs/Makefile (capture: captured)
- src/bash/Makefile (capture: captured)
- src/dash-sai/Makefile (capture: captured)
- src/flashrom/Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 13
- Forks at capture: 153
- Last updated: 2026-10-30T15:15:47Z
- Last pushed: 2026-11-29T03:17:14Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/sonic-buildimage-msft)
- [README](https://github.com/Azure/sonic-buildimage-msft/blob/master/README.md)
- [Issues](https://github.com/Azure/sonic-buildimage-msft/issues)
- [Releases](https://github.com/Azure/sonic-buildimage-msft/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
