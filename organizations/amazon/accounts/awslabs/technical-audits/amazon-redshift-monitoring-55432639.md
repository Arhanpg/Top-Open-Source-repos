# awslabs/amazon-redshift-monitoring

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-redshift-monitoring
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T09:06:50+00:00

## Project purpose

Amazon Redshift is a fast, fully managed, petabyte-scale data warehouse solution that uses columnar storage to minimise IO, provides high data compression rates, and offers fast performance. This GitHub project provides an advance monitoring system for Amazon Redshift that is completely serverless, based on AWS Lambda and Amazon CloudWatch. A serverless Lambda function runs on a schedule, connects to the configured Redshift cluster, and generates CloudWatch custom alarms for common possible issues.

## Why this project is used

Amazon Redshift Advanced Monitoring

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: pg8000, pgpasslib
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: build.sh, deploy.sh, lambda_function.py, redshift-monitoring-cli.py

## Setup and usage

- Installation: This function can be automatically deployed using a Serverless Application Model (SAM) in CloudFormation. Use the links below based on the specified region to walk through the CloudFormation deployment model.
- Installation: You must supply parameters for your cluster name, endpoint address and port, master username and the encrypted password, and the aggregation interval to be used by the monitoring scripts (default 1 hour).
- Installation: The SAM stack will create:
- Installation: * An IAM Role called LambdaRedshiftMonitoringRole
- Installation: * This IAM Role will have a single linked IAM Policy called LambdaRedshiftMonitoringPolicy that can:
- Installation: * Decrypt the KMS Key used to encrypt the cluster password (kms::Decrypt)
- Installation: * Emit CloudWatch metrics (cloudwatch::PutMetricData)
- Installation: |Region | VPC Template | Non-VPC Template |

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-redshift-monitoring/blob/master/README.md
- README SHA: 95032457db1ba870c256786419a1b38040513e63
- Manifests: requirements.txt
- Sampled source files: build.sh, deploy.sh, lambda_function.py, redshift-monitoring-cli.py
- Git tree state: captured
- Evidence fingerprint: 55076c9ffe204a9e586a8fc421c341a17f917768b085fe6eb5abda434ecf2be5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
