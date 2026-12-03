# aws-samples/aws-nitro-enclaves-llm

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-nitro-enclaves-llm](https://github.com/aws-samples/aws-nitro-enclaves-llm)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-nitro-enclaves-llm/blob/main/README.md)
- README blob SHA: 22143263591c7128bfc5820631e5a52b1928ae46
- README bytes captured: 16753
- README truncated at capture limit: False
- Repository ID: 760526072
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Large language model inference over confidential data using AWS Nitro Enclaves

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T11:05:50+00:00

### Short excerpt (up to 300 words)

> User data, including PII, 1. AWS account 2. See CONTRIBUTING for more

### README headings

- AWS Nitro Enclave Large Language Models
- Architecture
- Environment Setup
- Before we get started, you will need the following prerequisites to deploy the solution:
- Create an AWS KMS CMK
- Create an EC2 Instance Role
- Create an AWS Cloud9 Environment
- Launch EC2 Instance
- EC2 Instance Configuration
- Clone the Project
- Save the LLM in the EC2 Instance
- Build and Run the Nitro Enclave Image
- Update the KMS Key Policy
- Save the Chatbot App
- Running the Private Question and Answer Chatbot
- Cleaning Up
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> User data, including PII,

### Technology and requirements: Before we get started, you will need the following prerequisites to deploy the solution:

> 1. AWS account 2.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 11,414 |
| Dockerfile | 5,082 |
| Shell | 384 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/enclave/Dockerfile (capture: captured)
- src/enclave/requirements.txt (capture: captured) — dependency clues: accelerate, boto3, einops, requests, torch, transformers
- src/enclave_base/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 22
- Forks at capture: 9
- Last updated: 2026-06-05T15:14:56Z
- Last pushed: 2024-07-25T11:39:56Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-nitro-enclaves-llm)
- [README](https://github.com/aws-samples/aws-nitro-enclaves-llm/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-nitro-enclaves-llm/issues)
- [Releases](https://github.com/aws-samples/aws-nitro-enclaves-llm/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
