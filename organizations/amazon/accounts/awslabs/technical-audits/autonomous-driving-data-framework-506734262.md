# awslabs/autonomous-driving-data-framework

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/autonomous-driving-data-framework
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T23:58:45+00:00

## Project purpose

> [!WARNING] > **This repository has been archived and is no longer maintained.** > > Deprecation Notice: This repo is no longer being maintained, and contains known security issues. The repository has been made read-only for historical reference.

## Why this project is used

ADDF is a collection of modules, deployed using the SeedFarmer orchestration tool. ADDF modules enable users to quickly bootstrap environments for the process and analysis of autonomous driving data.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Jupyter Notebook, TypeScript, Dockerfile, Smarty, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: attrs, aws-cdk-asset-awscli-v1, aws-cdk-asset-node-proxy-agent-v6, aws-cdk-cloud-assembly-schema, aws-cdk-lib, boto3, botocore, cattrs, cdk-nag, constructs, exceptiongroup, importlib-resources, jmespath, jsii, publication, python-dateutil, s3transfer, seed-farmer, six, typeguard, typing-extensions, urllib3
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: modules/core/metadata-storage/app.py, modules/sensor-extraction/ros-to-parquet/src/main.py, modules/sensor-extraction/ros-to-png/src/main.py, modules/analysis/rosbag-image-pipeline-sfn/app.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/autonomous-driving-data-framework/blob/main/README.md
- README SHA: 2f4d2689d5e6c05bda04197bf377e7b27d75dac2
- Manifests: requirements.txt, modules/service-catalog/pyproject.toml, modules/service-catalog/requirements.txt, modules/analysis/rosbag-image-pipeline-sfn/pyproject.toml, modules/analysis/rosbag-image-pipeline-sfn/requirements.txt, modules/analysis/rosbag-image-pipeline/pyproject.toml
- Sampled source files: modules/core/metadata-storage/app.py, modules/sensor-extraction/ros-to-parquet/src/main.py, modules/sensor-extraction/ros-to-png/src/main.py, modules/analysis/rosbag-image-pipeline-sfn/app.py
- Git tree state: captured
- Evidence fingerprint: 9201576ab08bd7e081eb3aaffb948b7d8788d8af99edcd4b154e68229c011120

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
