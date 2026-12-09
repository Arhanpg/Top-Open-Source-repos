# aws-samples/sample-cfm-tips-mcp

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cfm-tips-mcp](https://github.com/aws-samples/sample-cfm-tips-mcp)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cfm-tips-mcp/blob/main/README.md)
- README blob SHA: 3304c5357c09975685dca01eb05705384bf6b6f5
- README bytes captured: 33689
- README truncated at capture limit: False
- Repository ID: 1028937831
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A MCP Server that's built on top of AWS Cloud Financial Management (CFM) Technical Implementation Playbooks (TIPs) - our proven collection of cost optimization best practices

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:31:12+00:00

### Short excerpt (up to 300 words)

> **Real CloudWatch Metrics** - boto3>=1.28.0 # AWS SDK pip install --no-binary :all: The CFM Tips MCP The CFM Tips MCP

### README headings

- CFM Tips - Cost Optimization MCP Server
- ✅ Features
- Core AWS Services Integration
- Cost Optimization Playbooks
- Advanced Features
- 📁 Project Structure
- 🔐 Security and Permissions - Least Privileges
- Security Best Practices
- Core Security Principles
- Recommended Security Setup
- Create a dedicated role for CFM Tips
- Attach the CFM Tips policies to the role
- Ensure CloudTrail is enabled for API monitoring
- Create CloudTrail if not exists
- Create AWS CLI profile for CFM Tips
- Security Validation
- Test that no write operations are possible
- Should return "implicitDeny" for all write operations
- Monitor CFM Tips API calls via CloudTrail
- Network Security
- Create VPC endpoints for AWS services (optional)
- Required outbound HTTPS access to AWS APIs
- Allow outbound to: *.amazonaws.com on port 443
- No inbound connections required
- Credential Management
- No credentials needed when running on EC2/ECS/Lambda with IAM role
- Role automatically provides temporary credentials
- ~/.aws/config
- Service-Specific Security Notes
- Compliance Considerations

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Advanced Features

> **Real CloudWatch Metrics** -

### Getting started and usage: Core dependencies (automatically installed)

> boto3>=1.28.0 # AWS SDK

### Architecture and design: For M1/M2 Macs with architecture issues:

> pip install --no-binary :all:

### Technology and requirements: IAM Policy Requirements

> The CFM Tips MCP

### Limitations and security: Security Best Practices

> The CFM Tips MCP

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 4,195,066 |
| Shell | 5,156 |
| Dockerfile | 851 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, botocore, psutil
- setup.py (capture: captured)
- remote-deployment/Dockerfile (capture: captured)
- remote-deployment/requirements.txt (capture: captured) — dependency clues: awslabs.mcp-lambda-handler, boto3, botocore, mcp, psutil

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 34
- Forks at capture: 8
- Last updated: 2026-09-24T16:56:45Z
- Last pushed: 2026-03-20T16:54:59Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cfm-tips-mcp)
- [README](https://github.com/aws-samples/sample-cfm-tips-mcp/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cfm-tips-mcp/issues)
- [Releases](https://github.com/aws-samples/sample-cfm-tips-mcp/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
