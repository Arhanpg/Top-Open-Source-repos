# awslabs/benchmark-ai

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/benchmark-ai
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:43:24+00:00

## Project purpose

Copyright 2019 Amazon.com, Inc. or its affiliates. All Rights Reserved.

## Why this project is used

Anubis (formerly known as Benchmark AI), measures the goodness of machine learning workloads

## Core features

- Simple single _declarative__ input file that gives user full control of Model / Framework / Hardware dimensions: Simple single _declarative__ input file that gives user full control of Model / Framework / Hardware dimensions
  - Evidence: README.md#Features
- Simple command-line interface: Simple command-line interface
  - Evidence: README.md#Features
- Strong Reproducibility: Strong Reproducibility
  - Evidence: README.md#Features
- Efficient Dataset Caching: Efficient Dataset Caching
  - Evidence: README.md#Features
- Ease of use and deployment: Ease of use and deployment
  - Evidence: README.md#Features
- Encourages and enables self-service paradigm (anyone can spin up Anubis): Encourages and enables self-service paradigm (anyone can spin up Anubis)
  - Evidence: README.md#Features
- Designed to be future proof: Designed to be future proof
  - Evidence: README.md#Features
- Built around open standards: Built around open standards
  - Evidence: README.md#Features
- Cloud native, cloud ready and cloud scalable ++: Cloud native, cloud ready and cloud scalable ++
  - Evidence: README.md#Features
- benchmarks training and inference work loads: benchmarks training and inference work loads
  - Evidence: README.md#Features
- kubeflow support (MPI jobs).: kubeflow support (MPI jobs).
  - Evidence: README.md#Features
- horovod support: horovod support
  - Evidence: README.md#Features
- provides dashboard of operational metrics for runs: provides dashboard of operational metrics for runs
  - Evidence: README.md#Features
- provides capability to dashboard user defined metrics for runs: provides capability to dashboard user defined metrics for runs
  - Evidence: README.md#Features
- powerful query and alerting capabilities (leveraging Prometheus PromQL + Alert Manager): powerful query and alerting capabilities (leveraging Prometheus PromQL + Alert Manager)
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, Shell, HCL, Clojure, Makefile, Dockerfile, HTML, Smarty
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: anubis-cron-job/src/anubis_cron_job/__main__.py, cloudwatch-exporter/src/cloudwatch_exporter/__main__.py, executor/src/executor/__main__.py, executor/src/transpiler/__main__.py

## Setup and usage

- Usage: Anubis provides two fundamental scripts.
- Usage: One is the installer anubis-setup, that is used to...
- Usage: - create, configure, operate and destroy the Anubis infrastructure
- Usage: The other is the anubis client tool that allows users to...
- Usage: - run a benchmark: anbis --submit resnet50-descriptor.toml
- Usage: - monitor the progress of a run's activities anubis --status
- Usage: - obtain information from a benchmark that was run: anubis --results
- Usage: The envisioned use-case is that a team or group or org instantiates the service infrastructure to be be used by its constituents. As such only the "admin" needs to run anubis-setup. While all users of Anubis interact with it using the anubis client tool.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/benchmark-ai/blob/master/README.md
- README SHA: 3f6a404c6e30790cc3def97c4584ef33f302ca5f
- Manifests: Makefile, pyproject.toml, anubis-cron-job/Makefile, anubis-cron-job/requirements.txt, anubis-cron-job/setup.py, bai-bff/Makefile
- Sampled source files: anubis-cron-job/src/anubis_cron_job/__main__.py, cloudwatch-exporter/src/cloudwatch_exporter/__main__.py, executor/src/executor/__main__.py, executor/src/transpiler/__main__.py
- Git tree state: captured
- Evidence fingerprint: 916c4447f45884ea01cc6cad7535e9d85211a6849cffd456df1e61f46fb0feee

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
