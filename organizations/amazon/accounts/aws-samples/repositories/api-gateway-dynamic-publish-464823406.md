# aws-samples/api-gateway-dynamic-publish

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/api-gateway-dynamic-publish](https://github.com/aws-samples/api-gateway-dynamic-publish)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/api-gateway-dynamic-publish/blob/main/README.md)
- README blob SHA: 44298af84ab94eda858b6ed04af02357072eba77
- README bytes captured: 26733
- README truncated at capture limit: False
- Repository ID: 464823406
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

CDK project that leverages an OpenAPI definition to define, document and create an Amazon API Gateway deployment. At deploy time, a CloudFormation Custom Resource is leveraged to dynamically substitute the Lambda integration function ARNs into the OpenAPI definition file as well as publishing the updated file to an S3 bucket.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T19:51:08+00:00

### Short excerpt (up to 300 words)

> The OpenAPI Specification (OAS) python3 -m venv .venv See CONTRIBUTING for more

### README headings

- api-gateway-dynamic-publish
- Project overview
- Solution overview
- Key points of the solution
- Create a role for the api creator lambda function
- Provider that invokes the api creator lambda function
- The custom resource that uses the api creator provider to supply values
- set logging
- environment variables
- boto3 clients
- Deploying the solution
- navigate to project directory
- install and activate a Python Virtual Environment
- install dependant libraries
- bootstrap the account to permit CDK deployments
- Testing the Amazon API Gateway endpoints
- Ping endpoint
- Greeting endpoint
- Viewing the API documentation
- Clean-up the solution
- Conclusion
- Executing unit tests
- Executing static code analysis tool
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Project overview

> The OpenAPI Specification (OAS)

### Getting started and usage: install and activate a Python Virtual Environment

> python3 -m venv .venv

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 36,557 |
| Shell | 4,065 |
| Batchfile | 437 |
| JavaScript | 350 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: aws-cdk, express
- requirements.txt (capture: captured) — dependency clues: ConfigArgParse, GitPython, Jinja2, Markdown, MarkupSafe, PyYAML, aiodns, aiohttp, aiomultiprocess, aiosignal, argcomplete, async-timeout, attrs, aws-cdk-lib, bc-python-hcl2, beautifulsoup4, boto3, botocore, cached-property, cachetools
- setup.py (capture: captured)
- stacks/resources/api_creation/requirements.txt (capture: captured) — dependency clues: PyYAML

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 11
- Forks at capture: 2
- Last updated: 2025-02-12T16:55:20Z
- Last pushed: 2024-12-24T00:53:05Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/api-gateway-dynamic-publish)
- [README](https://github.com/aws-samples/api-gateway-dynamic-publish/blob/main/README.md)
- [Issues](https://github.com/aws-samples/api-gateway-dynamic-publish/issues)
- [Releases](https://github.com/aws-samples/api-gateway-dynamic-publish/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
