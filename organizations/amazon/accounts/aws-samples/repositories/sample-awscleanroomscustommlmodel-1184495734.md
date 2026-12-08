# aws-samples/sample-AWSCleanRoomsCustomMLModel

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-AWSCleanRoomsCustomMLModel](https://github.com/aws-samples/sample-AWSCleanRoomsCustomMLModel)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-AWSCleanRoomsCustomMLModel/blob/main/README.md)
- README blob SHA: 1bc22f80e518d94f50d2311eadb4cf5ed76e8174
- README bytes captured: 34485
- README truncated at capture limit: False
- Repository ID: 1184495734
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:19:12+00:00

### Short excerpt (up to 300 words)

> The demo uses two **AWS Clean Rooms Mode:** flowchart TB subgraph S3_Source["Amazon Python 3.10+ with boto3, This demo implements the

### README headings

- Predict Purchase Intent from Advertiser Ad Engagement data and Retailer Purchase Data using AWS Clean Rooms ML
- Table of Contents
- Use Case: Customer Purchase Propensity Scoring
- End-to-End Setup Guide
- Approximate Timing
- Prerequisites
- Step 0: Configure Your Account
- Step 1: Generate Synthetic Data
- Step 2: Upload Data to S3
- Step 3: Build & Push Docker Containers
- Step 4: Set Up AWS Clean Rooms Infrastructure
- Step 5: Train Model & Run Inference
- Step 6: Create QuickSight Dashboard
- Dashboard Screenshots
- Architecture Diagram
- Architecture Notes
- Undeploy Resources
- Step 1: Scan for Resources Across Regions
- Step 2: Undeploy Resources
- Undeploy from the region configured in config.py
- Undeploy from a specific region (override config.py)
- What Gets Deleted
- Dataset Overview
- Data Overview
- Population
- Party A — Advertiser Engagement Data
- Party B — Retailer Purchase Data
- Latent Propensity Model (Data Generation)
- Feature Engineering
- Features Used (AWS Clean Rooms Mode)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Data Overview

> The demo uses two

### Features and capabilities: Feature Engineering

> **AWS Clean Rooms Mode:**

### Architecture and design: Architecture Diagram

> flowchart TB subgraph S3_Source["Amazon

### Technology and requirements: Prerequisites

> Python 3.10+ with boto3,

### Limitations and security: Security Considerations

> This demo implements the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 151,812 |
| Dockerfile | 1,634 |
| Mermaid | 1,018 |
| Shell | 541 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: joblib, numpy, pandas, scikit-learn
- containers/inference/Dockerfile (capture: captured)
- containers/inference/requirements.txt (capture: captured) — dependency clues: joblib, numpy, pandas, python-dateutil, scikit-learn, scipy, six, threadpoolctl, tzdata
- containers/training/Dockerfile (capture: captured)
- containers/training/requirements.txt (capture: captured) — dependency clues: joblib, numpy, pandas, python-dateutil, scikit-learn, scipy, six, threadpoolctl, tzdata

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-10-15T04:54:28Z
- Last pushed: 2026-07-08T10:41:46Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-AWSCleanRoomsCustomMLModel)
- [README](https://github.com/aws-samples/sample-AWSCleanRoomsCustomMLModel/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-AWSCleanRoomsCustomMLModel/issues)
- [Releases](https://github.com/aws-samples/sample-AWSCleanRoomsCustomMLModel/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
