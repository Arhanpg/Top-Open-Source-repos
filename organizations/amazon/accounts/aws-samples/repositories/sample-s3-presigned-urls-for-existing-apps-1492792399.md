# aws-samples/sample-s3-presigned-urls-for-existing-apps

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-s3-presigned-urls-for-existing-apps](https://github.com/aws-samples/sample-s3-presigned-urls-for-existing-apps)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-s3-presigned-urls-for-existing-apps/blob/main/README.md)
- README blob SHA: 086afcaae7b087861b03052d5817f2487f4c97c6
- README bytes captured: 11293
- README truncated at capture limit: False
- Repository ID: 1492792399
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-16T06:09:38+00:00

### Short excerpt (up to 300 words)

> sequenceDiagram participant B as An AWS account and The TypeScript app keeps

### README headings

- S3 presigned URLs for existing apps
- Architecture
- Requirements
- Setup
- 1. Deploy the CDK stack
- 2. Run the Python app
- 3. Run the TypeScript app
- Validation
- 1. Ask the app for an upload URL
- 2. Send the bytes straight to S3 with exactly the headers the app returned
- 3. Tell the app the upload is done. It checks size and checksum with HeadObject.
- 4. Download through the existing route. Expect a 302 to S3, then the file.
- Usage
- Add this to your own app
- What changes in your code
- FAQ
- Cost
- Known limitations
- Clean up
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> sequenceDiagram participant B as

### Technology and requirements: Requirements

> An AWS account and

### Limitations and security: Known limitations

> The TypeScript app keeps

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 94,322 |
| Python | 91,671 |
| JavaScript | 724 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, ts-jest, ts-node, typescript
- python-fastapi/pyproject.toml (capture: captured)
- python-fastapi/requirements.txt (capture: captured) — dependency clues: black, boto3, fastapi, httpx, pydantic, pytest, pytest-asyncio, python-multipart, uvicorn
- typescript-express/package.json (capture: captured) — dependency clues: @aws-sdk/client-s3, @aws-sdk/s3-presigned-post, @aws-sdk/s3-request-presigner, @types/express, @types/jest, @types/multer, @types/node, @types/supertest, express, jest, multer, supertest, ts-jest, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-11T15:05:30Z
- Last pushed: 2026-12-11T14:58:50Z
- Topics: aws-s3

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-s3-presigned-urls-for-existing-apps)
- [README](https://github.com/aws-samples/sample-s3-presigned-urls-for-existing-apps/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-s3-presigned-urls-for-existing-apps/issues)
- [Releases](https://github.com/aws-samples/sample-s3-presigned-urls-for-existing-apps/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
