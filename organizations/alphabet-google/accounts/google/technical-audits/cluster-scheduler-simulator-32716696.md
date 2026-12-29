# google/cluster-scheduler-simulator

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cluster-scheduler-simulator
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:33:09+00:00

## Project purpose

This simulator can be used to prototype and compare different cluster scheduling strategies and policies. It generates synthetic cluster workloads from empirical parameter distributions (thus generating unique workloads even from a small amount of input data), simulates their scheduling and execution using a discrete event simulator, and finally permits analysis of scheduling performance metrics.

## Why this project is used

Automatically exported from code.google.com/p/cluster-scheduler-simulator

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Scala, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/protocolbuffers/compile_protobufs.sh, src/main/python/cluster_simulation_protos_pb2.py, src/main/python/generate-txt-from-protobuff.py, src/main/python/generate-txt-from-protobuff.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Known issues: - The schedulePartialJobs option is used in the current implementation of the MesosScheduler class. Partial jobs are always scheduled (even if this flag is set to false). Hence the mesosSimulatorSingleSchedulerZeroResourceJobsTest currently fails to pass.

## Evidence and provenance

- README: https://github.com/google/cluster-scheduler-simulator/blob/master/README.md
- README SHA: 92ee5db9c0a21024715d49ba2947c8d26e6049c2
- Manifests: none
- Sampled source files: src/main/protocolbuffers/compile_protobufs.sh, src/main/python/cluster_simulation_protos_pb2.py, src/main/python/generate-txt-from-protobuff.py, src/main/python/generate-txt-from-protobuff.sh
- Git tree state: captured
- Evidence fingerprint: 24c5d4cdec310384ad7eeb549d4863941f0856cb7bcf330b1a0322551f7c6695

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
