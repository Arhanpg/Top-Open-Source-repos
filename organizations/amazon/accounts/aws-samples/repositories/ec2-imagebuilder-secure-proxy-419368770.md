# aws-samples/ec2-imagebuilder-secure-proxy

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/ec2-imagebuilder-secure-proxy](https://github.com/aws-samples/ec2-imagebuilder-secure-proxy)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/ec2-imagebuilder-secure-proxy/blob/main/README.md)
- README blob SHA: a67012315788de27eafa5e8522cee00ce273455f
- README bytes captured: 44779
- README truncated at capture limit: False
- Repository ID: 419368770
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

CDK stack with an EC2 Image Builder component that installs a NGINX proxy which performs wss:// to tcp:// protocol conversion and JWT token validation. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:10:36+00:00

### Short excerpt (up to 300 words)

> The solution architecture discussed python3 -m venv .venv The key elements for

### README headings

- ec2-imagebuilder-secure-proxy
- Solution Overview
- Deploying the solution
- navigate to solution directory
- install and activate a Python Virtual Environment
- install dependant libraries
- bootstrap the account to permit CDK deployments
- Verifying the deployment
- Testing the solution
- Clean-up the solution
- Executing unit tests
- install dependant libraries
- Executing static code analysis tool
- install dependant libraries
- Secure Proxy NGINX component
- NGINX solution and licenses
- NGINX configuration
- Managing the NGINX service
- check the service status
- stop, start, restart the service
- NGINX logging
- Error logging
- Access logging
- CloudWatch Logging
- CloudWatch Metrics
- NGINX security
- Securing the NGINX Process
- Root master, unprivileged worker
- NGINX Chroot Jail
- Secure access to the SSL certificates

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution Overview

> The solution architecture discussed

### Getting started and usage: install and activate a Python Virtual Environment

> python3 -m venv .venv

### Limitations and security: NGINX security

> The key elements for

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 121,507 |
| Shell | 11,053 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: aws-cdk, constructs
- requirements.txt (capture: captured) — dependency clues: ConfigArgParse, GitPython, Jinja2, Markdown, MarkupSafe, PyYAML, aiodns, aiohttp, aiomultiprocess, aiosignal, argcomplete, async-timeout, attrs, aws-cdk-lib, bc-detect-secrets, bc-python-hcl2, beautifulsoup4, boto3, botocore, cached-property
- setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 2
- Last updated: 2026-02-04T22:51:03Z
- Last pushed: 2024-07-09T17:58:38Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/ec2-imagebuilder-secure-proxy)
- [README](https://github.com/aws-samples/ec2-imagebuilder-secure-proxy/blob/main/README.md)
- [Issues](https://github.com/aws-samples/ec2-imagebuilder-secure-proxy/issues)
- [Releases](https://github.com/aws-samples/ec2-imagebuilder-secure-proxy/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
