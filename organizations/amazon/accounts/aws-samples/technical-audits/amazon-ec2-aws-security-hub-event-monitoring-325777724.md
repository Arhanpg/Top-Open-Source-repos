# aws-samples/amazon-ec2-aws-security-hub-event-monitoring

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ec2-aws-security-hub-event-monitoring
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T23:57:48+00:00

## Project purpose

Amazon Web Services (AWS) customers use AWS Security Hub for monitoring, responding to, and remediating security findings in their environments. This post shows how security events recorded in log files across multiple Amazon Elastic Compute Cloud (Amazon EC2) instances can be identified, aggregated, and imported into Security Hub as findings.

## Why this project is used

Amazon Web Services (AWS) customers use AWS Security Hub for monitoring, responding to, and remediating security findings in their environments. This post shows how security events recorded in log files across multiple Amazon Elastic Compute Cloud (Amazon EC2) instances can be identified, aggregated, and imported into Security Hub as findings.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/SecurityHub_lambda.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Monitor and respond to security events in Amazon EC2 instances using Security Hub and CloudWatch Logs Insights: Amazon Web Services (AWS) customers use AWS Security Hub for monitoring, responding to, and remediating security findings in their environments. This post shows how security events recorded in log files across multiple Amazon Elastic Compute Cloud (Amazon EC2) instances can be identified, aggregated, and imported into Security Hub as findings.
- Monitor and respond to security events in Amazon EC2 instances using Security Hub and CloudWatch Logs Insights: The example scenario used here shows how the IP addresses of systems that are the source of unauthorized attempts to gain access to Amazon EC2 instances can be identified and published in Security Hub. The solution uses:
- Monitor and respond to security events in Amazon EC2 instances using Security Hub and CloudWatch Logs Insights: * Amazon CloudWatch Logs Insights to query log data and identify security events recorded in instances that are subject to unauthorized access attempts.
- Monitor and respond to security events in Amazon EC2 instances using Security Hub and CloudWatch Logs Insights: * Custom product integration to import findings into Security Hub where they can be monitored and remediated by the security team.
- Monitor and respond to security events in Amazon EC2 instances using Security Hub and CloudWatch Logs Insights: The entire process from detecting security events to publishing an aggregated finding in Security Hub is automated using AWS Lambda.
- Import findings to Security Hub using Lambda: Security Hub provides the capability to import findings from custom sources using the BatchImportFindings API. You can use this feature to import the query results into Security Hub.
- Import findings to Security Hub using Lambda: To import findings to Security Hub, your Lambda function needs to use the AWS Security Finding Format (ASFF) to import the query results into Security Hub. You can have a look at the sample Lambda code in this example. After you set up the Lambda function, you should test if the findings are imported to Security Hub automatically by simulating an u
- Import findings to Security Hub using Lambda: The following figure shows the Lambda function publishing the findings to Security Hub.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ec2-aws-security-hub-event-monitoring/blob/main/README.md
- README SHA: 115d7461c5db6c3137efb63b073e5ff1a1043d91
- Manifests: none
- Sampled source files: lambda/SecurityHub_lambda.py
- Git tree state: captured
- Evidence fingerprint: f1a5f77b9f0de870cfdb8e2c98f528b2f5c48b35282e526283a216a980a66498

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
