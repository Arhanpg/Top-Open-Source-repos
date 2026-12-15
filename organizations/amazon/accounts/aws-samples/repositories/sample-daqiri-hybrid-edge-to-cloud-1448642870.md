# aws-samples/sample-daqiri-hybrid-edge-to-cloud

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-daqiri-hybrid-edge-to-cloud](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/blob/main/README.md)
- README blob SHA: 82a8d82229e4a8c1141eb97572cd907d546406ed
- README bytes captured: 78946
- README truncated at capture limit: False
- Repository ID: 1448642870
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Closed-loop scientific instrument triage with NVIDIA DAQIRI on a DGX Spark and AWS. An edge gate decides known spectra locally and escalates the rest; Amazon EC2 and Claude on Amazon Bedrock label them, retrain, and publish a verified model back to the edge. Includes AWS CDK stack, benchmarks and tests. Synthetic data, sample code.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-15T08:55:48+00:00

### Short excerpt (up to 300 words)

> Large scientific instruments produce The editable diagram is An AWS account and **No GPU capacity in

### README headings

- DAQIRI Hybrid Edge-to-Cloud: closed-loop scientific instrument triage with NVIDIA DGX Spark and AWS
- Table of Contents
- Overview
- Explainer videos
- Architecture
- DAQIRI transport on the DGX Spark compared with NVIDIA's published results
- Multi-queue core scaling
- 200 Gb/s on one Spark: use both PCIe links
- Our edge pipeline over the same cable
- Optimizing the edge path
- Per-stage results and the FFT stage
- Cost
- Sample cost table
- Prerequisites
- Operating System
- Third-party tools
- AWS account requirements
- AWS CDK bootstrap
- Service limits
- Supported Regions
- Deployment Steps
- Deployment Validation
- Running the Guidance
- Inputs
- Offline rehearsal (no AWS, no Spark)
- Dry run
- Live closed loop
- Presenter TUI
- Expected output
- Transport-only proof

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> Large scientific instruments produce

### Architecture and design: Architecture

> The editable diagram is

### Technology and requirements: AWS account requirements

> An AWS account and

### Limitations and security: Known issues

> **No GPU capacity in

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 484,140 |
| Shell | 18,788 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: PyYAML, aws-cdk-lib, boto3, cdk-nag, constructs, moto, numpy, pillow, pytest, textual, torch
- requirements.txt (capture: captured) — dependency clues: Jinja2, MarkupSafe, PyYAML, Pygments, Werkzeug, boto3, botocore, certifi, cffi, charset-normalizer, cryptography, filelock, fsspec, idna, iniconfig, jmespath, linkify-it-py, markdown-it-py, mdit-py-plugins, mdurl
- infra/requirements.txt (capture: captured) — dependency clues: attrs, aws-cdk-lib, aws-cdk.asset-awscli-v1, aws-cdk.asset-node-proxy-agent-v6, aws-cdk.cloud-assembly-schema, cattrs, cdk-nag, constructs, jsii, publication, python-dateutil, typeguard, typing_extensions, tzdata

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-07T19:36:09Z
- Last pushed: 2026-11-20T01:45:29Z
- Topics: amazon-bedrock, autonomous-science, aws-cdk, daqiri, dgx-spark, edge-computing, mass-spectrometry, nvidia, scientific-instruments

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud)
- [README](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/issues)
- [Releases](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
