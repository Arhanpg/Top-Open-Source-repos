# aws/cpuidle-graviton

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/cpuidle-graviton
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:57:29+00:00

## Project purpose

A cpuidle driver for AWS Graviton SOCs which adds a brief polling idle state before falling back to the default wfi (wait for interrupt) idle routine, to improve performance of latency sensitive workloads.

## Why this project is used

A cpuidle driver for AWS Graviton SOCs which adds a brief polling idle state before falling back to the default wfi (wait for interrupt) idle routine, to improve performance of latency sensitive workloads.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cpuidle-graviton-kunit.c, cpuidle-graviton.c, poll-until.h, run-kunit.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/cpuidle-graviton/blob/main/README.md
- README SHA: 7d50c94ccd1f40838cd04d1ade1ee4ab4998a4b2
- Manifests: Makefile
- Sampled source files: cpuidle-graviton-kunit.c, cpuidle-graviton.c, poll-until.h, run-kunit.sh
- Git tree state: captured
- Evidence fingerprint: 38a41491741de411ec6a070ec8b72e8e1575076e1642092e2c2dec2422b3bb40

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
