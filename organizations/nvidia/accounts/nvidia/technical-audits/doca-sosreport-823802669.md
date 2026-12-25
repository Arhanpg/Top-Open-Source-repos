# NVIDIA/doca-sosreport

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/doca-sosreport
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:24:29+00:00

## Project purpose

Sos is an extensible, portable, support data collection tool primarily aimed at Linux distributions and other UNIX-like operating systems.

## Why this project is used

A unified tool for collecting system logs and other debug information

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Sphinx, coverage, packaging, pexpect, pycodestyle, pyyaml
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: plugins_overview.py, scripts/report.sh, setup.py, sos/__init__.py

## Setup and usage

- Manual Installation: You can simply run from the git checkout now:
- Manual Installation: $ sudo ./bin/sos report
- Manual Installation: The command sosreport is still available, as a legacy redirector,
- Manual Installation: and can be used like this:
- Manual Installation: $ sudo ./bin/sosreport
- Manual Installation: To see a list of all available plugins and plugin options, run
- Manual Installation: $ sudo ./bin/sos report -l
- Manual Installation: To install locally (as root):

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/doca-sosreport/blob/main/README.md
- README SHA: 92d07f8ba4e37e9e0df56a2d01065c95682211f3
- Manifests: Dockerfile, Makefile, requirements.txt, setup.py
- Sampled source files: plugins_overview.py, scripts/report.sh, setup.py, sos/__init__.py
- Git tree state: captured
- Evidence fingerprint: b25e7a187bb29c87036e9a96c3a10814d5437116f79fa9b91c8217dde78917f7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
