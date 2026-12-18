# siemens/ssh-baseline

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/ssh-baseline
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:44:20+00:00

## Project purpose

DevSec SSH Baseline ===================

## Why this project is used

DevSec SSH Baseline - InSpec Profile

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

Architecture is not interpreted in evidence-only mode. Sampled source files: controls/ssh_spec.rb, controls/sshd_spec.rb, libraries/ssh_crypto.rb

## Setup and usage

- Standalone Usage: This Compliance Profile requires InSpec for execution:
- Standalone Usage: $ git clone https://github.com/dev-sec/ssh-baseline
- Standalone Usage: $ inspec exec ssh-baseline
- Standalone Usage: You can also execute the profile directly from Github:
- Standalone Usage: $ inspec exec https://github.com/dev-sec/ssh-baseline

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/ssh-baseline/blob/master/README.md
- README SHA: 4392731c9195e76bb36161becbc76473d4be2e52
- Manifests: Gemfile
- Sampled source files: controls/ssh_spec.rb, controls/sshd_spec.rb, libraries/ssh_crypto.rb
- Git tree state: captured
- Evidence fingerprint: a422c2c24e172258496e2eab7f653a35b0bc0e1de284d8e5db5deb56b899142c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
