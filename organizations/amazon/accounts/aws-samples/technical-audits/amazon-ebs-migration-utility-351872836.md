# aws-samples/amazon-ebs-migration-utility

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ebs-migration-utility
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T23:50:36+00:00

## Project purpose

This repository contains code that makes it easy for AWS customers to upgrade to the latest EBS gp3 volumes. By migrating to gp3, customers can save up to 20% lower price-point per GB than existing gp2 volumes.

## Why this project is used

This repository contains code that makes it easy for AWS customers to upgrade to the latest EBS gp3 volumes. By migrating to gp3, customers can save up to 20% lower price-point per GB than existing gp2 volumes.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: gp3_upgrade.py

## Setup and usage

- Getting Started: [sar-deploy]: https://img.shields.io/badge/Serverless%20Application%20Repository-Deploy%20Now-FF9900?logo=amazon%20aws&style=flat-square
- Getting Started: [sar-logo]: https://img.shields.io/badge/Serverless%20Application%20Repository-View-FF9900?logo=amazon%20aws&style=flat-square
- Getting Started: |AWS Region | SAM repo |
- Getting Started: | AWS Commercial Regions| [![sar-logo] ](https://serverlessrepo.aws.amazon.com/applications/arn:aws:serverlessrepo:us-east-1:065399810791:applications~amazon-ebs-migration-utility) |
- Getting Started: The easiest way to get started is to deploy this app from the Serverless Application Repository (AWS Commerical Region) or Serverless Application Repository (AWS GovCloud Region). Once deployed, check the CloudFormation console to find the list of resources that have been deployed to your account. At a minimum you will find a Lambda function, Dynam
- Getting Started: As part of deploying this stack, you will need to provide a valid email address that will be used to send the results summary of the upgrade from gp2 to gp3. You will receive a confirmation email from AWS Notifications (no-reply@sns.amazonaws.com) once the stack has been deployed. You will need to click the link in the email to confirm your email s

## Limitations and caveats

- Security: If you discover a potential security issue in this project we ask that you notify AWS/Amazon Security via our vulnerability reporting page. Please do not create a public github issue.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ebs-migration-utility/blob/main/README.md
- README SHA: 1c17eaff3e0a9b5e3396c45a8e899956d02fe6c3
- Manifests: requirements.txt
- Sampled source files: gp3_upgrade.py
- Git tree state: captured
- Evidence fingerprint: 9686b5f59a317df0ab2b400a2c7738ac73e411e2ca3f67112ced1ccbe67576ae

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
