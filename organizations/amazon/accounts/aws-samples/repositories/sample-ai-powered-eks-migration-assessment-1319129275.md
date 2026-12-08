# aws-samples/sample-AI-Powered-EKS-Migration-Assessment

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-AI-Powered-EKS-Migration-Assessment](https://github.com/aws-samples/sample-AI-Powered-EKS-Migration-Assessment)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-AI-Powered-EKS-Migration-Assessment/blob/main/README.md)
- README blob SHA: 7d97669d7146584201922447917b996b569ba3a7
- README bytes captured: 24309
- README truncated at capture limit: False
- Repository ID: 1319129275
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

An AI-powered migration assessment agent using Amazon Bedrock AgentCore that automatically analyzes application source code and container artifacts, identifies Amazon EKS migration blockers, and generates scored readiness reports with actionable migration plans.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:02:40+00:00

### Short excerpt (up to 300 words)

> graph TD A[User Access<br/>Browser AWS Account with Amazon See CONTRIBUTING for more

### README headings

- AI-Powered EKS Migration Assessment with Bedrock AgentCore
- Agent Framework
- Architeture Diagram
- Architecture Workflow
- 🔄 How the Solution Works
- **1. User Access & WAF Protection**
- **2. Authentication (Optional)**
- **3. Application Input (Three Methods)**
- **4. Agent Invocation**
- **5. Assessment Pipeline (6 Tools)**
- **6. LLM Synthesis (Claude on Bedrock)**
- **7. Persist & Cleanup**
- **8. Report Delivery & Follow-up**
- 📋 Assessment Report Structure
- Deployment Model
- Testing Without a Custom Domain
- AgentCore Capabilities Used
- Authentication & Authorization
- terraform.tfvars
- Prerequisites
- Project Structure
- Quick Start
- 1. Clone & Configure
- Clone the repository
- Edit the Terraform configuration
- 2. Deploy
- Move to scripts folder and run deploy (~10-15 minutes)
- 3. Access the UI
- 4. Assess an Application
- Upload your application artifacts

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture Workflow

> graph TD A[User Access<br/>Browser

### Technology and requirements: Prerequisites

> AWS Account with Amazon

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 107,017 |
| HCL | 79,668 |
| Shell | 16,833 |
| Dockerfile | 1,559 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/agent/Dockerfile (capture: captured)
- src/agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, pydantic, strands-agents, strands-agents-tools
- src/ui/Dockerfile (capture: captured)
- src/ui/requirements.txt (capture: captured) — dependency clues: boto3, markdown, streamlit

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 4
- Last updated: 2026-10-20T23:01:01Z
- Last pushed: 2026-09-25T19:09:38Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-AI-Powered-EKS-Migration-Assessment)
- [README](https://github.com/aws-samples/sample-AI-Powered-EKS-Migration-Assessment/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-AI-Powered-EKS-Migration-Assessment/issues)
- [Releases](https://github.com/aws-samples/sample-AI-Powered-EKS-Migration-Assessment/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
