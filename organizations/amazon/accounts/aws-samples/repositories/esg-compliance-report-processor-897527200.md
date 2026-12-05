# aws-samples/esg-compliance-report-processor

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/esg-compliance-report-processor](https://github.com/aws-samples/esg-compliance-report-processor)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/esg-compliance-report-processor/blob/main/README.md)
- README blob SHA: 6cf3f5014bd1a4d24429297e196b94b8a20b5a96
- README bytes captured: 7110
- README truncated at capture limit: False
- Repository ID: 897527200
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A serverless solution to streamline ESG compliance using AI-driven automation. Built with the AWS CDK (Python), Amazon Textract, Amazon Bedrock, and other AWS services to process and analyse compliance reports. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T01:26:41+00:00

### Short excerpt (up to 300 words)

> The system workflow is **S3 Buckets:** Configured with

### README headings

- Report Upload and Processing System
- **1.Architecture**
- **2. Prerequisites**
- **Cognito Stack**
- **Secrets Manager Setup**
- **OIDC Provider Configuration Details**
- **Network Stack**
- **3. Main Components**
- **S3 Buckets**
- **SNS Topic**
- **DynamoDB Tables**
- **Lambda Functions**
- **Step Functions State Machine**
- **API Gateway**
- **Network Stack**
- **Cognito Authentication**
- **4. Web Application**
- **5. Deployment Options**
- Full Deployment
- Report Upload Only
- **6. Deployment Instructions**
- **Docker Assets Issue**
- **Build Lambda Layers**
- **Deploy the System**
- **7. Security**
- **8. Additional Notes**
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: **1.Architecture**

> The system workflow is

### Limitations and security: **7. Security**

> **S3 Buckets:** Configured with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 166,109 |
| Shell | 1,525 |
| Batchfile | 437 |
| Dockerfile | 381 |
| Procfile | 41 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- streamlit/Dockerfile (capture: captured)
- streamlit/requirements.txt (capture: captured) — dependency clues: boto3, numpy, pandas, pyyaml, s3fs, st-files-connection, streamlit, streamlit-cognito-auth, streamlit-pdf-viewer
- cdk/esg-compliance-cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs, pyyaml
- cdk/esg-compliance-cdk/lambda_layers/boto3/requirements.txt (capture: captured) — dependency clues: boto3
- cdk/esg-compliance-cdk/lambda_layers/faiss/requirements.txt (capture: captured) — dependency clues: faiss-cpu
- cdk/esg-compliance-cdk/lambda_layers/fuzzywuzzy/requirements.txt (capture: captured) — dependency clues: fuzzywuzzy, python-Levenshtein

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 1
- Last updated: 2026-06-25T06:35:25Z
- Last pushed: 2026-04-13T18:31:12Z
- Topics: compliance, document-processing-pipeline, esg, generative-ai

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/esg-compliance-report-processor)
- [README](https://github.com/aws-samples/esg-compliance-report-processor/blob/main/README.md)
- [Issues](https://github.com/aws-samples/esg-compliance-report-processor/issues)
- [Releases](https://github.com/aws-samples/esg-compliance-report-processor/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
