# aws-samples/sample-kiro-kafka-producer-consumer

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-kiro-kafka-producer-consumer](https://github.com/aws-samples/sample-kiro-kafka-producer-consumer)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-kiro-kafka-producer-consumer/blob/main/README.md)
- README blob SHA: 8a550d2596139549e17a58a118bd239ee01adc97
- README bytes captured: 8200
- README truncated at capture limit: False
- Repository ID: 1223010810
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:20:51+00:00

### Short excerpt (up to 300 words)

> ./install-alb-controller.sh This script downloads User → React Dashboard AWS Command Line Interface See CONTRIBUTING for more

### README headings

- Kiro for Apache Kafka: Generating Producer and Consumer Code
- Architecture
- Prerequisites
- Quick Start
- 1. Copy the example variables file
- 2. Update the variables file
- 3. Deploy MSK infrastructure
- 4. Install the AWS Load Balancer Controller
- 5. Set the AWS Region environment variable
- 6. Set the Account ID environment variable
- 7. Create the Amazon Elastic Container Registry (Amazon ECR) repository
- 8. Authenticate to Amazon ECR
- 9a. Build and push the producer image
- 9b. Build and push the consumer image
- 9c. Build and push the web image
- 10. Retrieve the Terraform outputs
- 11. Deploy the service account
- 12a. Deploy the producer
- 12b. Deploy the consumer
- 12c. Deploy the web application
- 13. Verify the deployment
- 14. Port-forward the producer service
- 15. Send a test message
- 16. Verify the consumer received the message
- Project Structure
- Key Kafka Concepts Demonstrated
- Cleanup
- Important
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 4. Install the AWS Load Balancer Controller

> ./install-alb-controller.sh This script downloads

### Architecture and design: Architecture

> User → React Dashboard

### Technology and requirements: Prerequisites

> AWS Command Line Interface

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 9,485 |
| Shell | 5,108 |
| Python | 3,834 |
| JavaScript | 3,343 |
| Dockerfile | 1,882 |
| HTML | 536 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- app/consumer/Dockerfile (capture: captured)
- app/consumer/requirements.txt (capture: captured) — dependency clues: aws-msk-iam-sasl-signer-python, boto3, kafka-python
- app/producer/Dockerfile (capture: captured)
- app/producer/requirements.txt (capture: captured) — dependency clues: aws-msk-iam-sasl-signer-python, boto3, flask, flask-cors, kafka-python
- app/web/Dockerfile (capture: captured)
- app/web/package.json (capture: captured) — dependency clues: @cloudscape-design/components, @cloudscape-design/global-styles, react, react-dom, react-scripts, serve

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-05-22T23:38:49Z
- Last pushed: 2026-08-20T21:38:39Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-kiro-kafka-producer-consumer)
- [README](https://github.com/aws-samples/sample-kiro-kafka-producer-consumer/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-kiro-kafka-producer-consumer/issues)
- [Releases](https://github.com/aws-samples/sample-kiro-kafka-producer-consumer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
