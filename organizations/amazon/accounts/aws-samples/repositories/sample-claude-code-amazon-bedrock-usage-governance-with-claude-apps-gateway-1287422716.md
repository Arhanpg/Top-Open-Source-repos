# aws-samples/sample-claude-code-amazon-bedrock-usage-governance-with-claude-apps-gateway

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-claude-code-amazon-bedrock-usage-governance-with-claude-apps-gateway](https://github.com/aws-samples/sample-claude-code-amazon-bedrock-usage-governance-with-claude-apps-gateway)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-claude-code-amazon-bedrock-usage-governance-with-claude-apps-gateway/blob/main/README.md)
- README blob SHA: 471c0789e2c173dd8fd66fad58f1e376156bc06c
- README bytes captured: 38493
- README truncated at capture limit: False
- Repository ID: 1287422716
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Claude code through Amazon Bedrock with Claude Apps Gateway

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:40:00+00:00

### Short excerpt (up to 300 words)

> Claude Apps Gateway is curl -fsSL https://claude.ai/install.sh | Developer Machine (VPN Connected) 1. AWS Client VPN This is the most

### README headings

- Claude Code through Amazon Bedrock — Usage governance with Claude Apps Gateway & Streamlit UI
- What is Claude Apps Gateway?
- Architecture
- Key Design Decision: VPN Required
- Why BOTH Cognito + IAM Identity Center?
- Prerequisites
- Software Versions
- Amazon Cognito + IAM Identity Center
- Create the Cognito User Pool
- Add Custom Attribute for Groups
- Create Cognito Domain
- Create SAML Application in IAM Identity Center
- Add IAM Identity Center as SAML IdP in Cognito
- Create Cognito App Client
- Pre-Token Generation Lambda — Critical Fix
- Lambda Code (Python)
- Deploy the Lambda
- paste the Python code above
- Internal ALB & TLS Certificate
- Find Private Subnets
- Security Group Rules
- Create Internal ALB
- Generate Self-Signed TLS Certificate (on EC2)
- Generate config file with short CN + full SAN
- Generate the certificate
- Get SHA-256 fingerprint (share gateway.crt file with all developers which they need to configure in settings.json file in .claude folder in their machine)
- Example output: SHA256 Fingerprint=[MAC_ADDRESS]...
- Import to ACM
- Create Target Groups
- Update matcher to accept 401 as healthy

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is Claude Apps Gateway?

> Claude Apps Gateway is

### Getting started and usage: Install Claude Code

> curl -fsSL https://claude.ai/install.sh |

### Architecture and design: Architecture

> Developer Machine (VPN Connected)

### Technology and requirements: Prerequisites on Developer Machine

> 1. AWS Client VPN

### Limitations and security: Security Group Rules

> This is the most

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 51,744 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, requests, streamlit, urllib3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-07-20T05:39:21Z
- Last pushed: 2026-07-07T04:30:41Z
- Topics: amazon-bedrock, claude-code, claude-gateway

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-claude-code-amazon-bedrock-usage-governance-with-claude-apps-gateway)
- [README](https://github.com/aws-samples/sample-claude-code-amazon-bedrock-usage-governance-with-claude-apps-gateway/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-claude-code-amazon-bedrock-usage-governance-with-claude-apps-gateway/issues)
- [Releases](https://github.com/aws-samples/sample-claude-code-amazon-bedrock-usage-governance-with-claude-apps-gateway/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
