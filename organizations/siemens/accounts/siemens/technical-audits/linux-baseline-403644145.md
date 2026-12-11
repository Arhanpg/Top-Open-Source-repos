# siemens/linux-baseline

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/linux-baseline
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:34:33+00:00

## Project purpose

DevSec Linux Baseline =====================

## Why this project is used

DevSec Linux Baseline - InSpec Profile

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Ruby
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Bundler manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: controls/os_spec.rb, controls/package_spec.rb, controls/sysctl_spec.rb, libraries/suid_blacklist.rb

## Setup and usage

- Standalone Usage: This Compliance Profile requires InSpec for execution:
- Standalone Usage: $ git clone https://github.com/dev-sec/linux-baseline
- Standalone Usage: $ inspec exec linux-baseline
- Standalone Usage: You can also execute the profile directly from Github:
- Standalone Usage: $ inspec exec https://github.com/dev-sec/linux-baseline

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/linux-baseline/blob/master/README.md
- README SHA: 8aa8c3a14d87bd893076751c5994759a6af1fe0d
- Manifests: Gemfile
- Sampled source files: controls/os_spec.rb, controls/package_spec.rb, controls/sysctl_spec.rb, libraries/suid_blacklist.rb
- Git tree state: captured
- Evidence fingerprint: f3840812c72bed4bd1487254f80f43000394a84acf065d834f3d4b1e6c50bb62

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
