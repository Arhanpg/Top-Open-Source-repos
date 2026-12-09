# aws-samples/sample-bedrock-whisper-pii-audio-summarizer

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-whisper-pii-audio-summarizer](https://github.com/aws-samples/sample-bedrock-whisper-pii-audio-summarizer)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-whisper-pii-audio-summarizer/blob/main/README.md)
- README blob SHA: d085fd78536118356153ee58e9f25d131740a4e5
- README bytes captured: 18079
- README truncated at capture limit: False
- Repository ID: 957686227
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This project provides a simple audio upload interface with automatic transcription, PII redaction, and summary generation. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T20:56:25+00:00

### Short excerpt (up to 300 words)

> npm install AWS CLI installed and

### README headings

- Sample Bedrock Whisper PII Audio Summarizer
- Project Structure
- User Flow
- File Requirements
- WAV Format Required
- Converting MP4 to WAV
- Install FFmpeg (if not already installed)
- macOS
- Ubuntu/Debian
- sudo apt-get install ffmpeg
- Convert MP4 to WAV
- Features
- Simple User Interface
- Privacy Protection
- AWS Integration
- Complete Deployment Guide
- Prerequisites
- Step 1: Clone and Prepare the Repository
- Clone the repository
- Navigate to the project directory
- Step 2: Configure and Deploy the Backend Infrastructure
- Navigate to the backend CDK directory
- Install dependencies
- Bootstrap CDK (only needed once per AWS account/region)
- Deploy the stack after configuring the required values
- Step 3: Configure and Deploy the Frontend
- Navigate to the frontend directory
- Install dependencies
- Build the production version of the app
- Get the S3 bucket name from the CDK output

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install dependencies

> npm install

### Technology and requirements: Prerequisites

> AWS CLI installed and

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 70,700 |
| TypeScript | 24,601 |
| JavaScript | 22,580 |
| Shell | 4,498 |
| HTML | 1,721 |
| CSS | 1,323 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: argparse, awscli, boto3, botocore, ffmpeg-python, numpy, pandas, pydub, pytest, pytest-mock, python-dotenv, requests
- backend-cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- frontend-ui/package.json (capture: captured) — dependency clues: @babel/core, @babel/plugin-proposal-private-property-in-object, @babel/plugin-syntax-class-static-block, @babel/plugin-transform-modules-commonjs, @babel/preset-env, @babel/preset-react, @emotion/react, @emotion/styled, @mui/icons-material, @mui/material, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, axios, babel-jest, jest, lucide-react, nth-check, postcss
- backend-cdk/lambda-layer-modules/requirements.txt (capture: captured) — dependency clues: numpy, scipy
- backend-cdk/lambda/package.json (capture: captured) — dependency clues: @aws-sdk/client-s3, @aws-sdk/s3-request-presigner, uuid
- backend-cdk/layer/requirements.txt (capture: captured) — dependency clues: numpy, python-ffmpeg, scipy

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 10
- Forks at capture: 3
- Last updated: 2026-07-22T15:40:10Z
- Last pushed: 2026-02-14T07:46:36Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-whisper-pii-audio-summarizer)
- [README](https://github.com/aws-samples/sample-bedrock-whisper-pii-audio-summarizer/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-whisper-pii-audio-summarizer/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-whisper-pii-audio-summarizer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
