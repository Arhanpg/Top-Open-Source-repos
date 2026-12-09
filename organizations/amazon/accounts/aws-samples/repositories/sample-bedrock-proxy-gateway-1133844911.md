# aws-samples/sample-bedrock-proxy-gateway

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-proxy-gateway](https://github.com/aws-samples/sample-bedrock-proxy-gateway)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-proxy-gateway/blob/main/README.md)
- README blob SHA: a47424094c7bd7dad8bd18a0f8043b126f55d3e7
- README bytes captured: 5915
- README truncated at capture limit: False
- Repository ID: 1133844911
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Enterprise AWS Bedrock proxy gateway with rate limiting and multi-account load distribution, enabling secure access through corporate credentials via standard AWS SDKs like boto3.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T20:51:12+00:00

### Short excerpt (up to 300 words)

> Interactive Jupyter notebooks are Client → ALB → See CONTRIBUTING for more

### README headings

- Enterprise Bedrock Proxy Gateway
- What does this provide?
- Architecture
- Quick start
- Clone repository
- Configure for your environment
- Edit dev.local.tfvars with your app_id, OAuth provider, and AWS account details
- Deploy
- Destroy
- Documentation
- Examples
- Resources
- Security
- License
- Authors

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Examples

> Interactive Jupyter notebooks are

### Architecture and design: Architecture

> Client → ALB →

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 669,090 |
| HCL | 128,175 |
| Shell | 42,299 |
| Java | 36,043 |
| Dockerfile | 989 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: app
- backend/app/Dockerfile (capture: captured)
- backend/app/pyproject.toml (capture: captured) — dependency clues: boto3, defusedxml, fastapi, gunicorn, httpx, jsonschema, opentelemetry-api, opentelemetry-exporter-otlp, opentelemetry-instrumentation, opentelemetry-instrumentation-botocore, opentelemetry-instrumentation-fastapi, opentelemetry-instrumentation-logging, opentelemetry-instrumentation-requests, opentelemetry-instrumentation-system-metrics, opentelemetry-instrumentation-urllib3, opentelemetry-sdk, orjson, pydantic, pyjwt, python-dotenv
- test/integration/java/pom.xml (capture: captured) — dependency clues: apache-client, bedrock-integration, bedrockruntime, bom, jackson-databind, junit-jupiter, maven-shade-plugin, netty-nio-client, slf4j-simple, spring-ai-bedrock-converse

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 13
- Forks at capture: 0
- Last updated: 2026-10-08T17:45:02Z
- Last pushed: 2026-10-08T17:42:44Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-proxy-gateway)
- [README](https://github.com/aws-samples/sample-bedrock-proxy-gateway/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-proxy-gateway/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-proxy-gateway/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
