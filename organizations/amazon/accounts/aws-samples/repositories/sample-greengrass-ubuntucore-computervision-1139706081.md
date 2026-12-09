# aws-samples/sample-greengrass-ubuntucore-computervision

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-greengrass-ubuntucore-computervision](https://github.com/aws-samples/sample-greengrass-ubuntucore-computervision)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-greengrass-ubuntucore-computervision/blob/main/README.md)
- README blob SHA: a42ddfa52f6bb916d0306fdcefd14c06d3a05ff6
- README bytes captured: 11854
- README truncated at capture limit: False
- Repository ID: 1139706081
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Demo code to enable AWS IoT Greengrass running on Ubuntu Core, and using Intel OpenVINO, to run computer vision inference at edge and display inference results on a sample React web app.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:15:39+00:00

### Short excerpt (up to 300 words)

> The demo includes three Create an IAM user You can deploy using Ubuntu Core device with

### README headings

- Ubuntu Core Greengrass Demo
- Overview
- Prerequisites
- 1. AWS IAM User for Greengrass Installation
- 2. AWS IAM User for Deployment and Resource Setup
- 3. Device Requirements
- 4. AWS CLI Configuration
- Step-by-Step Setup
- Step 1: Install Greengrass on Device
- Step 2: Prepare Development Environment
- Step 3: Setup AWS Resources
- Step 4: Deploy Components
- Option A: Interactive Mode (Recommended)
- Option B: Command Line Mode
- Stage 1: Create components (run once) - creates S3 bucket if needed
- Stage 2: Deploy to devices (run for each device)
- Deployment Stages Explained
- Folder Structure
- Re-running Deployments and Force Updates
- When to Use Force Redeployment
- Force Redeployment Commands
- Recreate components with corrected configuration
- Or full redeployment (recommended)
- What the `--force` Flag Does
- Configuration Reset Behavior
- Without `--force` Flag
- Troubleshooting
- Common Issues and Solutions
- React Dashboard
- How the Dashboard Works

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The demo includes three

### Getting started and usage: 1. AWS IAM User for Greengrass Installation

> Create an IAM user

### Architecture and design: Step 4: Deploy Components

> You can deploy using

### Technology and requirements: 3. Device Requirements

> Ubuntu Core device with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 4,443,973 |
| TypeScript | 182,647 |
| CSS | 90,040 |
| HTML | 2,421 |
| Shell | 967 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- react-web/package.json (capture: captured) — dependency clues: @aws-sdk/client-cognito-identity, @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-iot, @aws-sdk/client-s3, @aws-sdk/credential-providers, @aws-sdk/s3-request-presigner, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/jest, @types/node, @types/react, @types/react-dom, @types/react-router-dom, @vitejs/plugin-react, @vitest/ui, assert, aws-iot-device-sdk-v2, buffer
- greengrass-components/artifacts/com.example.CameraHandlerCore/1.0.0/requirements.txt (capture: captured) — dependency clues: opencv-python-headless
- greengrass-components/artifacts/com.example.InferenceHandlerCore/1.0.0/requirements.txt (capture: captured) — dependency clues: numpy, opencv-python-headless, ovmsclient

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-10-06T13:03:23Z
- Last pushed: 2026-12-02T10:34:28Z
- Topics: aws, computer-vision, iot, ubuntu-core

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-greengrass-ubuntucore-computervision)
- [README](https://github.com/aws-samples/sample-greengrass-ubuntucore-computervision/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-greengrass-ubuntucore-computervision/issues)
- [Releases](https://github.com/aws-samples/sample-greengrass-ubuntucore-computervision/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
