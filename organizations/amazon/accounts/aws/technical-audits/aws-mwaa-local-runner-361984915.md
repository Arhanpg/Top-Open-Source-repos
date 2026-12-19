# aws/aws-mwaa-local-runner

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-mwaa-local-runner
- Default branch: v2.10.3
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:24:21+00:00

## Project purpose

**Starting from Airflow version 2.9, MWAA has open-sourced the original Docker image used in production deployments. You can refer to MWAA open-source image repository at https://github.com/aws/amazon-mwaa-docker-images to create a local environment identical to that of MWAA.**

## Why this project is used

This repository provides a command line interface (CLI) utility that replicates an Amazon Managed Workflows for Apache Airflow (MWAA) environment locally.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: apache-airflow-providers-mysql, apache-airflow-providers-snowflake
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: dags/example_dag_with_taskflow_api.py, docker/config/webserver_config.py, docker/script/bootstrap.sh, docker/script/entrypoint.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/aws-mwaa-local-runner/blob/v2.10.3/README.md
- README SHA: 4cd70084e4d2b26de3a761e9d3767013ef8f7ea9
- Manifests: docker/Dockerfile, requirements/requirements.txt
- Sampled source files: dags/example_dag_with_taskflow_api.py, docker/config/webserver_config.py, docker/script/bootstrap.sh, docker/script/entrypoint.sh
- Git tree state: captured
- Evidence fingerprint: 809a770b4d731b9203a2b9895dedff7eda74553206434fd07786a0dbe212cbf2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
