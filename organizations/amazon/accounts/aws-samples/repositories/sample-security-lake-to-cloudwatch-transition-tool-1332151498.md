# aws-samples/sample-security-lake-to-cloudwatch-transition-tool

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-security-lake-to-cloudwatch-transition-tool](https://github.com/aws-samples/sample-security-lake-to-cloudwatch-transition-tool)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-security-lake-to-cloudwatch-transition-tool/blob/main/README.md)
- README blob SHA: ab1276ec2ff5dad289d3c1120e076f77d490984e
- README bytes captured: 20650
- README truncated at capture limit: False
- Repository ID: 1332151498
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample that reads an Amazon Security Lake configuration and generates, and optionally deploys, the equivalent Amazon CloudWatch Logs infrastructure as code.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-21T00:55:46+00:00

### Short excerpt (up to 300 words)

> pip install -e . pip install -e . Amazon Security Lake continues

### README headings

- sl2cw: CloudWatch collection setup for Amazon Security Lake users
- Quickstart
- Install from source (Python dependencies only)
- Or use the Makefile, which also builds the React frontend first
- Building the frontend
- Headless CLI Usage
- CloudFormation output (default)
- Terraform output with OCSF v1.5 transformation enabled
- Override the AWS region and use a named profile
- Redact account IDs and ARNs in the exported JSON files
- Web Server Options
- Checking for New Data Sources
- Check for new sources not yet supported
- Auto-add skeleton entries to data_sources.py for any new sources found
- Deploying from the delegated administrator account
- Preview
- Deploy. --confirm-account must equal the account you are running from (or type it when prompted)
- Remove what sl2cw created (preview, then --apply). Security Lake is not touched.
- Required IAM Permissions
- Generated IaC Files
- Format-specific notes
- Dependencies

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install from source (Python dependencies only)

> pip install -e .

### Technology and requirements: Install from source (Python dependencies only)

> pip install -e .

### Limitations and security: sl2cw: CloudWatch collection setup for Amazon Security Lake users

> Amazon Security Lake continues

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 502,793 |
| TypeScript | 133,687 |
| JavaScript | 1,905 |
| CSS | 1,062 |
| HTML | 345 |
| Makefile | 186 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: boto3, botocore, fastapi, filelock, httpx, hypothesis, moto, pydantic, pytest, pytest-asyncio, pyyaml, sse-starlette, typer, uvicorn
- sl2cw/web/package.json (capture: captured) — dependency clues: @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, jsdom, postcss, react, react-dom, tailwindcss, typescript, vite, vitest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-12-15T16:16:21Z
- Last pushed: 2026-12-15T17:18:22Z
- Topics: amazon-cloudwatch, amazon-security-lake, aws-samples, infrastructure-as-code

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-security-lake-to-cloudwatch-transition-tool)
- [README](https://github.com/aws-samples/sample-security-lake-to-cloudwatch-transition-tool/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-security-lake-to-cloudwatch-transition-tool/issues)
- [Releases](https://github.com/aws-samples/sample-security-lake-to-cloudwatch-transition-tool/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
