# awslabs/amazon-emr-on-eks-custom-image-cli

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-emr-on-eks-custom-image-cli
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:22:49+00:00

## Project purpose

Amazon EMR on Amazon EKS provides support for Custom Images, a capability that enables you to customize the Docker container images used for running Apache Spark applications on Amazon EMR on EKS. Custom images enables you to install and configure packages specific to your workload that are not available in the public distribution of EMR’s Spark runtime into a single immutable container. An immutable container promotes portability and simplifies dependency management for each workload and enables you to integrate developing applications for EMR on EKS with your own continuous integration (CI) pipeline.

## Why this project is used

Amazon EMR on EKS Custom Image CLI

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Batchfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, altgraph, attrs, build, certifi, chardet, click, colorlog, coverage, docker, idna, iniconfig, macholib, packaging, pep517, pluggy, pyinstaller-hooks-contrib, pyparsing, pytest, pytest-cov, requests, six, toml, urllib3, wcwidth, websocket-client, zipp
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: custom_image_cli/__main__.py, custom_image_cli/cli/cli.py, custom_image_cli/__init__.py, custom_image_cli/cli/__init__.py

## Setup and usage

- Installation: Please follow the Installation Guide here.

## Limitations and caveats

- Security: If you discover a potential security issue in this project, or think you may have discovered a security issue, we request you to notify AWS Security via our vulnerability reporting page. Please do not create a public GitHub issue.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-emr-on-eks-custom-image-cli/blob/main/README.md
- README SHA: cb1ccec69a45e5dd0f777cd80351a3289786f65e
- Manifests: Makefile, requirements.txt
- Sampled source files: custom_image_cli/__main__.py, custom_image_cli/cli/cli.py, custom_image_cli/__init__.py
- Git tree state: captured
- Evidence fingerprint: 0522307134074785f7981d767b164fcd9ccb9d69f35000b5607821715aa59650

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
