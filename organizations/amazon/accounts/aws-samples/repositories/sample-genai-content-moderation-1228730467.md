# aws-samples/sample-genai-content-moderation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-genai-content-moderation](https://github.com/aws-samples/sample-genai-content-moderation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-genai-content-moderation/blob/main/README.md)
- README blob SHA: c5a358644efc141fd162109e8198a1bf646fe405
- README bytes captured: 16386
- README truncated at capture limit: False
- Repository ID: 1228730467
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:48:27+00:00

### Short excerpt (up to 300 words)

> Upload (S3) │ ▼ pip install -r requirements.txt Upload (S3) │ ▼ Python 3.11+ Node.js 18+

### README headings

- GenAI Video Moderation Pipeline
- Disclaimer
- Architecture overview
- Data flow
- Prerequisites
- Deploying to AWS
- 1. Deploy the ffmpeg Lambda layer
- 2. Set your target AWS account and region
- 3. Create and activate a Python virtual environment
- .venv\Scripts\activate.bat     # Windows
- 4. Install Python dependencies
- 5. Build the frontend
- 6. Deploy the stack
- 7. Create a Cognito user
- Configuration
- Keyword configuration
- API reference
- Lambda function reference
- Running the frontend locally
- 1. Install dependencies
- 2. Create `frontend/public/aws_exports.json`
- 3. Start the dev server
- Database design
- Evaluation notebook (TikHarm)
- Prerequisites
- System — ffprobe for fast video duration probing
- Python — dataset download + duration fallback
- Setup
- Tearing down
- Useful CDK commands

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture overview

> Upload (S3) │ ▼

### Getting started and usage: 4. Install Python dependencies

> pip install -r requirements.txt

### Architecture and design: Architecture overview

> Upload (S3) │ ▼

### Technology and requirements: Prerequisites

> Python 3.11+ Node.js 18+

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 271,557 |
| Jupyter Notebook | 26,398 |
| JavaScript | 20,611 |
| CSS | 15,403 |
| HTML | 1,743 |
| Dockerfile | 1,534 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.aws-lambda-python-alpha, cdk-nag, constructs
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, react, react-dom, vite
- infra/lambdas/common_layer/requirements.txt (capture: captured)
- infra/lambdas/demucs_vocal_separation/Dockerfile (capture: captured)
- infra/lambdas/demucs_vocal_separation/requirements.txt (capture: captured) — dependency clues: boto3, demucs, numpy, soundfile
- infra/lambdas/image_prompt_moderation/requirements.txt (capture: captured) — dependency clues: pydantic

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-10-21T19:27:18Z
- Last pushed: 2026-10-19T10:53:38Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-genai-content-moderation)
- [README](https://github.com/aws-samples/sample-genai-content-moderation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-genai-content-moderation/issues)
- [Releases](https://github.com/aws-samples/sample-genai-content-moderation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
