# aws-samples/sample-aws-iot-device-management-learning-path-advanced

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-iot-device-management-learning-path-advanced](https://github.com/aws-samples/sample-aws-iot-device-management-learning-path-advanced)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-iot-device-management-learning-path-advanced/blob/main/README.md)
- README blob SHA: c7f52e9a2e30169daafda61cf885a635eae1b9a2
- README bytes captured: 19689
- README truncated at capture limit: False
- Repository ID: 1384084838
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

ample code for the AWS IoT Device Management Advanced learning path, spanning device provisioning, fleet operations, software delivery, remote access, and observability. Pairs a boto3 control plane with the AWS IoT Device SDK for Python v2 device plane.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:45:59+00:00

### Short excerpt (up to 300 words)

> pip install -r requirements.txt **AWS Account** with administrative

### README headings

- AWS IoT Device Management - Learning Path - Advanced
- 🌍 Available Languages
- 🎯 Topics in This Learning Path
- 👥 Target Audience
- 🎯 Device Provisioning — Learning Objectives
- 🧩 Two-Plane Composition
- 📋 Prerequisites
- 💰 Cost Analysis — Device Provisioning topic
- 🚀 Quick Start
- 1. Clone and set up
- 2. Install BOTH planes (boto3 control plane + aws-iot-device-sdk-python-v2 device plane)
- 3. Configure AWS and confirm OpenSSL
- 4. Deploy the base infrastructure ONCE (creates the IAM roles + Lambda skeletons the scripts use)
- 5. Run a method (example: Fleet Provisioning by claim). See "Recommended workflow" below.
- 🏗️ Base Infrastructure — Device Provisioning (deploy this first)
- 📚 Available Scripts
- 📖 Recommended Workflow
- --- Fleet Provisioning by claim (Section 3) ---
- --- Multi-Account Registration (Section 5) ---
- --- Certificate rotation (Section 6) ---
- Device half of a backend-driven rotation. Add --pause to stop at each
- observable step (job IN_PROGRESS, the certificate overlap, the retirement)
- so you can inspect state in the console or with the AWS CLI before continuing.
- --- Cleanup (Section 7) ---
- ⚙️ Configuration
- 🌍 Internationalization
- 🧹 Resource Cleanup
- Preview (deletes nothing)
- Delete in your main Region (pauses for confirmation before CAs, templates, certificates)
- Delete the second Region used by Multi-Account Registration

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 2. Install BOTH planes (boto3 control plane + aws-iot-device-sdk-python-v2 device plane)

> pip install -r requirements.txt

### Technology and requirements: 📋 Prerequisites

> **AWS Account** with administrative

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 473,901 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: awsiotsdk, boto3, colorama, cryptography, hypothesis, jsonschema, pytest, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-10-07T12:30:16Z
- Last pushed: 2026-11-30T12:43:05Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-iot-device-management-learning-path-advanced)
- [README](https://github.com/aws-samples/sample-aws-iot-device-management-learning-path-advanced/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-iot-device-management-learning-path-advanced/issues)
- [Releases](https://github.com/aws-samples/sample-aws-iot-device-management-learning-path-advanced/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
