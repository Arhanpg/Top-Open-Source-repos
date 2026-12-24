# aws-samples/amazon-cloudfront-waf-secretsmanager

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-cloudfront-waf-secretsmanager
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:35:56+00:00

## Project purpose

This repository includes a sample solution you can deploy to see how its components integrate to implement the origin access restriction. The sample solution includes a web server deployed on Amazon EC2 Linux instances running in an Amazon EC2 Autoscaling group. Elastic Load Balancing distributes the incoming application traffic across the EC2 instances using an ALB. The ALB is associated with an AWS WAF web access control list (ACL) which is used to validate the incoming origin requests. Finally, a CloudFront distribution is deployed with an AWS WAF web ACL and configured to point to the origin ALB.

## Why this project is used

Enhance Amazon CloudFront Origin Security with AWS WAF and AWS Secrets Manager

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: requests
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/lambda_function.py, scripts/build-artifacts.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Enhance Amazon CloudFront Origin Security with AWS WAF and AWS Secrets Manager: This repository includes a sample solution you can deploy to see how its components integrate to implement the origin access restriction. The sample solution includes a web server deployed on Amazon EC2 Linux instances running in an Amazon EC2 Autoscaling group. Elastic Load Balancing distributes the incoming application traffic across the EC2 inst
- Enhance Amazon CloudFront Origin Security with AWS WAF and AWS Secrets Manager: Although the sample solution is designed for deployment with CloudFront with an AWS WAF associated ALB as its origin, the same approach could be used for origins using Amazon API Gateway. A custom origin is any origin that is not an Amazon S3 bucket, with one exception. An Amazon S3 bucket that is configured with static website hosting is a custom 
- Enhance Amazon CloudFront Origin Security with AWS WAF and AWS Secrets Manager: This solution is intended to enhance security for CloudFront custom origins that support AWS WAF, such as ALB, and is not a substitute for authentication and authorization mechanisms within your web applications. In this solution, Secrets Manager is used to control, audit, monitor, and rotate a random string used within your CloudFront and AWS WAF 
- Enhance Amazon CloudFront Origin Security with AWS WAF and AWS Secrets Manager: _Note: The sample solution requires deployment in the N. Virginia (us-east-1) region. An additional sample template is available for testing this solution with an existing CloudFront distribution and regional WAF web ACL._
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-cloudfront-waf-secretsmanager/blob/master/README.md
- README SHA: 022b89b987e1bbd732762b11e5848cc13ae07355
- Manifests: lambda/requirements.txt
- Sampled source files: lambda/lambda_function.py, scripts/build-artifacts.sh
- Git tree state: captured
- Evidence fingerprint: dbe16a67bf72c77c3e0edd6362f6451d1c5edfd0e05e4b5a7b7e9b15e0d462c0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
