# aws-samples/sample-serverless-video-analytics-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-serverless-video-analytics-agent](https://github.com/aws-samples/sample-serverless-video-analytics-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-serverless-video-analytics-agent/blob/main/README.md)
- README blob SHA: 4eae998060ea4f823f25fe10bdb20df2772adfbd
- README bytes captured: 19998
- README truncated at capture limit: False
- Repository ID: 1510042622
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-28T00:41:45+00:00

### Short excerpt (up to 300 words)

> This is a **proof-of-concept**, **Auto-scaling** with Lambda concurrency Developed in a non-production Web / mobile app aws --version # AWS This reference architecture requires

### README headings

- Serverless Video Analytics with Dual Operating Modes
- ⚠️ Important Disclaimers
- 🔬 Demonstration & Educational Purpose Only
- 🔐 Security Notice
- 🏥 Health Data & Privacy
- ☁️ AWS Account Usage
- 🎯 Dual Operating Modes
- Mode 1: API Mode (Traditional REST)
- 1. Request a pre-signed upload (videos never pass through API Gateway)
- -> {"s3_key": "uploads/<id>_face.mp4", "upload": {"url": "...", "fields": {...}}}
- 2. Upload the file to S3 with the returned url and fields (multipart form POST)
- 3. Analyze (the uploaded video is deleted after analysis)
- Mode 2: Agent Mode (Conversational AI)
- Shared Processing Core
- 🏗️ Architecture Overview
- High-Level Architecture
- AWS Services Used
- ✨ Key Features
- Core Capabilities
- Technical Highlights
- 📊 Cost Estimate
- 🚀 Quick Start
- Prerequisites
- Check prerequisites
- Local Development
- 1. Clone repository
- 2. Install dependencies
- 3. Run local API server
- 4. Test endpoints
- AWS Deployment

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 🔬 Demonstration & Educational Purpose Only

> This is a **proof-of-concept**,

### Features and capabilities: Technical Highlights

> **Auto-scaling** with Lambda concurrency

### Getting started and usage: ☁️ AWS Account Usage

> Developed in a non-production

### Architecture and design: High-Level Architecture

> Web / mobile app

### Technology and requirements: Check prerequisites

> aws --version # AWS

### Limitations and security: 🔐 Security Notice

> This reference architecture requires

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 166,978 |
| Shell | 105,391 |
| Dockerfile | 1,077 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: flask, flask-cors, numpy, opencv-python, scipy, werkzeug
- deployment/Dockerfile (capture: captured)
- deployment/requirements.txt (capture: captured) — dependency clues: boto3, flask, flask-cors, numpy, opencv-python, scipy, werkzeug

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-24T12:02:34Z
- Last pushed: 2026-12-24T12:33:53Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-serverless-video-analytics-agent)
- [README](https://github.com/aws-samples/sample-serverless-video-analytics-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-serverless-video-analytics-agent/issues)
- [Releases](https://github.com/aws-samples/sample-serverless-video-analytics-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
