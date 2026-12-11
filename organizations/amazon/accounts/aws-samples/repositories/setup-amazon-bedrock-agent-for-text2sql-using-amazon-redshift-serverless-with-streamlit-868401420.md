# aws-samples/Setup-Amazon-Bedrock-Agent-for-Text2SQL-Using-Amazon-Redshift-Serverless-with-Streamlit

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/Setup-Amazon-Bedrock-Agent-for-Text2SQL-Using-Amazon-Redshift-Serverless-with-Streamlit](https://github.com/aws-samples/Setup-Amazon-Bedrock-Agent-for-Text2SQL-Using-Amazon-Redshift-Serverless-with-Streamlit)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/Setup-Amazon-Bedrock-Agent-for-Text2SQL-Using-Amazon-Redshift-Serverless-with-Streamlit/blob/main/README.md)
- README blob SHA: 3d245bb59b005f933e3f029ec0da32e7ee264571
- README bytes captured: 9710
- README truncated at capture limit: False
- Repository ID: 868401420
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This project integrates AWS services to create a natural language interface for querying Amazon Redshift Serverless databases. It utilizes Amazon Bedrock for AI-powered text-to-SQL conversion, AWS Lambda for database operations, and a Streamlit frontend for user interaction. The system is deployed using AWS CloudFormation.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T10:21:22+00:00

### Short excerpt (up to 300 words)

> This project sets up An active AWS Account See CONTRIBUTING for more

### README headings

- Setup Amazon Bedrock Agent for Text2SQL Using Amazon Redshift Serverless with Streamlit
- Introduction
- Prerequisites
- High-Level Setup Steps
- Detailed Setup Instructions
- Step 1: Create SSH Key Pair
- Step 2: Create Redshift Serverless Workgroup
- Step 3: Load Sample Data
- Step 4: Prepare Lambda Function (if needed)
- Step 5: Update Streamlit App Credentials
- Step 6: Create S3 Bucket and Upload Files
- Step 7: Create CloudFormation Stack
- Step 8: Access the Streamlit Application
- Step 9: Restart the Streamlit Application (if needed)
- Checking Environment Variables
- On Lambda:
- On EC2:
- Troubleshooting
- 1. Check EC2 Instance Status
- 2. Verify Environment Variables
- 3. Check User Data Log
- 4. Check Streamlit Application Logs
- 5. Verify Lambda Function
- 6. Check Bedrock Agent Configuration
- 7. Review CloudWatch Logs
- 8. Test Database Connectivity
- 11. Check Redshift Serverless Workgroup Status
- 9. Restart Streamlit Application
- 10. Check CloudFormation Stack
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> This project sets up

### Technology and requirements: Prerequisites

> An active AWS Account

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 25,321 |
| Shell | 635 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- streamlit_app/requirements.txt (capture: captured) — dependency clues: Pillow, boto3, pandas, streamlit

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 1
- Last updated: 2025-12-18T09:48:06Z
- Last pushed: 2024-11-04T11:35:20Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/Setup-Amazon-Bedrock-Agent-for-Text2SQL-Using-Amazon-Redshift-Serverless-with-Streamlit)
- [README](https://github.com/aws-samples/Setup-Amazon-Bedrock-Agent-for-Text2SQL-Using-Amazon-Redshift-Serverless-with-Streamlit/blob/main/README.md)
- [Issues](https://github.com/aws-samples/Setup-Amazon-Bedrock-Agent-for-Text2SQL-Using-Amazon-Redshift-Serverless-with-Streamlit/issues)
- [Releases](https://github.com/aws-samples/Setup-Amazon-Bedrock-Agent-for-Text2SQL-Using-Amazon-Redshift-Serverless-with-Streamlit/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
