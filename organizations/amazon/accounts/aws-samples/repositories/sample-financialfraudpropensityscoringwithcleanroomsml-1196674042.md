# aws-samples/sample-FinancialFraudPropensityScoringWithCleanRoomsML

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-FinancialFraudPropensityScoringWithCleanRoomsML](https://github.com/aws-samples/sample-FinancialFraudPropensityScoringWithCleanRoomsML)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-FinancialFraudPropensityScoringWithCleanRoomsML/blob/main/README.md)
- README blob SHA: 3ddeb4bd3d6d02b387cac4284058fda081689a94
- README bytes captured: 31682
- README truncated at capture limit: False
- Repository ID: 1196674042
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:12:27+00:00

### Short excerpt (up to 300 words)

> The demo uses two **Clean Rooms Mode:** When flowchart TB subgraph S3_Source["Amazon Python 3.10+ with boto3,

### README headings

- Improve Financial Fraud Propensity Prediction by Combining Bank Data and Payment Processor Data using AWS Clean Rooms ML
- Table of Contents
- Use Case: Cross-Institution Fraud Propensity Scoring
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
- Undeploy Resources
- Step 1: Scan for Resources Across Regions
- Step 2: Undeploy Resources
- Undeploy from the region configured in config.py
- Undeploy from a specific region (override config.py)
- What Gets Deleted
- Dataset Overview
- Data Overview
- Population
- Party A - Bank Account Behavior Data
- Party B - Payment Processor Transaction Signal Data
- Latent Fraud Propensity Model (Data Generation)
- Feature Engineering
- Features Used (Clean Rooms Mode)
- Features Used (Local/SageMaker Mode)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Data Overview

> The demo uses two

### Features and capabilities: Feature Engineering

> **Clean Rooms Mode:** When

### Architecture and design: Architecture Diagram

> flowchart TB subgraph S3_Source["Amazon

### Technology and requirements: Prerequisites

> Python 3.10+ with boto3,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 173,419 |
| Dockerfile | 1,630 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: joblib, numpy, pandas, scikit-learn
- containers/inference/Dockerfile (capture: captured)
- containers/inference/requirements.txt (capture: captured)
- containers/training/Dockerfile (capture: captured)
- containers/training/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-03-31T15:42:25Z
- Last pushed: 2026-05-11T17:53:07Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-FinancialFraudPropensityScoringWithCleanRoomsML)
- [README](https://github.com/aws-samples/sample-FinancialFraudPropensityScoringWithCleanRoomsML/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-FinancialFraudPropensityScoringWithCleanRoomsML/issues)
- [Releases](https://github.com/aws-samples/sample-FinancialFraudPropensityScoringWithCleanRoomsML/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
