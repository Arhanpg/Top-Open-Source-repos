# aws-samples/sample-sensitive-data-redaction-tool

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-sensitive-data-redaction-tool](https://github.com/aws-samples/sample-sensitive-data-redaction-tool)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-sensitive-data-redaction-tool/blob/main/README.md)
- README blob SHA: 25b2259f5048dc3ee5f38aeed42da23d0ef2d4ed
- README bytes captured: 33315
- README truncated at capture limit: False
- Repository ID: 1468384332
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample that redacts PII from .pdf and .docx files, including text in embedded images, with Amazon Bedrock, Bedrock Guardrails, Amazon Textract and Bedrock AgentCore Runtime. AWS CDK (Python) backend, React frontend. Not for production use; a person must review every redacted document.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:18:00+00:00

### Short excerpt (up to 300 words)

> cd backend python3.12 -m 1. handle_job must stay cd backend python3.12 -m This sample shows one

### README headings

- Sample Sensitive Data Redaction Tool
- Repository layout
- Prerequisites
- Minimum IAM permissions for deployment
- or: aws iam attach-role-policy --role-name <YOUR_DEPLOY_ROLE> --policy-arn <POLICY_ARN>
- Data residency and compliance (read before deploying)
- 1. Bedrock model invocation logging (needs the most attention)
- Empty response: logging is off
- A loggingConfig with textDataDeliveryEnabled / imageDataDeliveryEnabled set to true:
- document content processed by this application is recorded in cloudWatchConfig.logGroupName or s3Config.bucketName
- 2. Amazon Textract and AI services opt-out policies
- 3. Data retention in the application
- Known limitations (read before any real use)
- 1. Deploy the backend
- 1.1 Create a virtualenv and install dependencies (first time only)
- PDF dependencies and licenses
- 1.2 Run the tests (optional, recommended)
- 1.3 Build the agent bundle
- 1.4 Deploy
- 1.5 Find the API endpoint and sign-in settings
- ApiUrl            https://xxxxxxxx.execute-api.us-west-2.amazonaws.com
- UserPoolId        us-west-2_XXXXXXXXX
- UserPoolClientId  xxxxxxxxxxxxxxxxxxxxxxxxxx
- 1.5.1 Roles and user management
- 1.6 CORS: allowed frontend origins
- 1.7 End-to-end check
- Get an access token (the user must already have set a permanent password)
- Upload (form field "file", .pdf or .docx, at most 4 MB, content must match the extension); returns {"jobId": ..., "status": "processing", "mode": ..., "fileName": ...}
- Poll until status becomes "completed" (or "failed")
- Download the redacted file

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1.1 Create a virtualenv and install dependencies (first time only)

> cd backend python3.12 -m

### Architecture and design: Design constraints (read before changing the code)

> 1. handle_job must stay

### Technology and requirements: 1.1 Create a virtualenv and install dependencies (first time only)

> cd backend python3.12 -m

### Limitations and security: Known limitations (read before any real use)

> This sample shows one

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,629,364 |
| TypeScript | 216,435 |
| CSS | 9,921 |
| HTML | 368 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/requirements.txt (capture: captured) — dependency clues: Pillow, aws-cdk-lib, bedrock-agentcore, constructs, pdfminer.six, pikepdf, pypdfium2, python-docx, strands-agents
- frontend/package.json (capture: captured) — dependency clues: @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, fast-check, jsdom, oxlint, react, react-dom, typescript, vite, vitest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-23T06:47:08Z
- Last pushed: 2026-11-23T06:40:53Z
- Topics: amazon-bedrock, amazon-textract, aws-cdk, aws-samples, bedrock-agentcore, pii-redaction, python, react

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-sensitive-data-redaction-tool)
- [README](https://github.com/aws-samples/sample-sensitive-data-redaction-tool/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-sensitive-data-redaction-tool/issues)
- [Releases](https://github.com/aws-samples/sample-sensitive-data-redaction-tool/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
