# awslabs/aws-lc-verification

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-lc-verification
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:22:00+00:00

## Project purpose

This repository contains specifications, proof scripts, and other artifacts required to formally verify portions of AWS libcrypto. Formal verification is used to locate bugs and increase assurance of the correctness and security of the library.

## Why this project is used

This repository contains specifications, proof scripts, and other artifacts required to formally verify portions of AWS libcrypto. Formal verification is used to locate bugs and increase assurance of the correctness and security of the library.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rocq Prover, OCaml, Shell, Go, Python, CMake, Makefile, Dune
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Coq/docker_entrypoint.sh, NSym/scripts/build_aarch64.sh, NSym/scripts/docker_entrypoint.sh, NSym/scripts/docker_install.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-lc-verification/blob/master/README.md
- README SHA: feeb7b24afbe1f8a37801635c9974f69bc9c2331
- Manifests: Coq/Makefile, Coq/EC/Makefile, NSym/proof/Makefile, SAW/proof/go.mod
- Sampled source files: Coq/docker_entrypoint.sh, NSym/scripts/build_aarch64.sh, NSym/scripts/docker_entrypoint.sh, NSym/scripts/docker_install.sh
- Git tree state: captured
- Evidence fingerprint: 149984b26ecd51ac3cca601d272a3f8c6c0c36260c3d1790f835e69125227e34

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
