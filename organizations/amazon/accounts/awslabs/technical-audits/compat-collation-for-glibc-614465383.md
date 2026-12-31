# awslabs/compat-collation-for-glibc

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/compat-collation-for-glibc
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:49:52+00:00

## Project purpose

glibc is the GNU C Library implementation, which is used on all major Linux distributions (e.g. CentOS/AlmaLinux/Rocky, Debian/Ubuntu, SuSE). The glibc library, libc.so, provides most of the foundational C routines such as open, read, write, malloc, printf, and literally thousands more. It also provides the interface to the Linux kernel via syscalls. For the purposes of this discussion, the facility of interest is the locale functionality, and more specifically the functions that provide string sorting according to localized collation rules.

## Why this project is used

glibc is the GNU C Library implementation, which is used on all major Linux distributions (e.g. CentOS/AlmaLinux/Rocky, Debian/Ubuntu, SuSE). The glibc library, libc.so, provides most of the foundational C routines such as open, read, write, malloc, printf, and literally thousands more. It also provides the interface to the Linux kernel via syscalls. For the purposes of this discussion, the facility of interest is the locale functionality, and more specifically the functions that provide string sorting according to localized collation rules.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Getting started: The code in this repository is organized such that each base glibc version (the version who's collation you want to preserve) has its own branch. Once you have cloned the repository, switch to appropriate branch based on your desired base glibc verion and follow the branch specific README.md.
- Getting started: If a branch does not exist for your desired base glibc version, create one starting with the RPM source of that glibc package. Lay it out using the pattern in the existing branches. Then merge the difference between the latest tag and the baseline for one of the existing branches, e.g. 2.17-326.el7-v1.2 diff'ed against 2.17-326.el7-BASELINE. The de

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/compat-collation-for-glibc/blob/main/README.md
- README SHA: b8d509d0b2426d10faef7e3ace00cf148123be3f
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 2d792da07433607d5ba6f146550a02eaf025b7360da4afb1a893c85f5ee350a7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
