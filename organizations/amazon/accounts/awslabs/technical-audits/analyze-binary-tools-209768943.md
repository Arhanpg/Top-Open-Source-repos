# awslabs/analyze-binary-tools

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/analyze-binary-tools
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T00:09:41+00:00

## Project purpose

This script analyzes input ELF binary and checks if any of the specified sections contain objects that are also referenced by functions from any other sections. By default the script checks for .init sections references from non-init sections.

## Why this project is used

Binary analysis tools and frameworks

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: check-init/check-init-references.sh, check-init/ida_plugin/check-init-references.py

## Setup and usage

- Usage: Usage: ./check-init-references.sh [OPTIONS]
- Usage: - FILE: input binary with symbols (e.g. vmlinux).
- Usage: -h ......... Print this help.
- Usage: -c ......... Enable terminal colors.
- Usage: -f FILE..... File with grep-supported patterns (one per line)
- Usage: -v ......... Increase verbosity level (can be specified multiple times).
- Usage: -s PATTERN.. Section name pattern to be checked against.
- Usage: -w FILE..... Whitelisted symbols file with entries (one per line)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/analyze-binary-tools/blob/master/README.md
- README SHA: 430f813c4c3798f860d21684cb68687d1cd2c6d5
- Manifests: none
- Sampled source files: check-init/check-init-references.sh, check-init/ida_plugin/check-init-references.py
- Git tree state: captured
- Evidence fingerprint: b069a8e8bb4ec2003d20a28b27cf99d15fd7956ef424012fbca10d66eb5b1d42

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
