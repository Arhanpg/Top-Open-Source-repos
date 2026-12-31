# aws-samples/amazon-es-service-recommended-alarms

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-es-service-recommended-alarms
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:20:41+00:00

## Project purpose

The AmazonESRecommendedAlarm utility enables you to quickly create and manage CloudWatch metric alarms for your Amazon ES domain. Amazon ES domains send performance metrics to Amazon CloudWatch every minute. You can view the metrics and monitor the performance of your cluster in the Amazon Elasticsearch Service console.

## Why this project is used

The AmazonESRecommendedAlarm utility enables you to quickly create and manage CloudWatch metric alarms for your Amazon ES domain. Amazon ES domains send performance metrics to Amazon CloudWatch every minute. You can view the metrics and monitor the performance of your cluster in the Amazon Elasticsearch Service console.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Getting Started: Following screenshot illustrates the parameters required to deploy the template.
- Getting Started: |Parameter| Description|
- Getting Started: | Amazon ES domain name | Enter the domain name (do not enter the endpoint) |
- Getting Started: | Total number of nodes | Enter the total No. of nodes in the cluster including data nodes, master nodes and UltraWarm nodes |
- Getting Started: | Dedicated master nodes | If domain has dedicated master nodes then enter Y, else N |
- Getting Started: | Encryption at rest | If domain has encryption enabled with Customer Master Key then enter Y, else N |
- Getting Started: | Topic Name | Enter the SNS topic name. CloudFormation will add the stack name as suffix of the topic |
- Getting Started: | SNS Email | Enter the email address you want to get notification |

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-es-service-recommended-alarms/blob/main/README.md
- README SHA: d09a8fb6b9b9555654bd1d1513d93e498e0b3f07
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: ae1729396f12e38c9951d9b4146a0d26325f78b20c4283a7fcda325ad8b16b6c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
