# aws-samples/access-aws-services-programmatically-using-tip

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/access-aws-services-programmatically-using-tip
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:56:02+00:00

## Project purpose

This sample Python application demonstrates how you can access AWS services, such as Amazon S3, Amazon Athena and Amazon Redshift DataAPI, using trusted identity propagation, an AWS IAM Identity Center feature that allows authorized access to AWS resources based on the user's identity context and securely shares the user's identity context with other AWS services.

## Why this project is used

A Python CLI application that demonstrates how you can access AWS services, such as Amazon S3 and Amazon Athena, using trusted identity propagation.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Smarty
- Frameworks/libraries: Unknown / not established
- Dependency names: PyJWT, boto3, botocore, chardet, click, requests, setuptools
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.py, src/__init__.py, src/auth/__init__.py, src/auth/base_auth.py

## Setup and usage

- Installation: Create a new Python Virtualenv and install the application:
- Installation: source .venv/bin/activate
- Usage with AWS services: You can now access any AWS service that supports the trusted identity propagation feature from the AWS CLI. You will need to configure each service individually, and configure your AWS IAM Identity Center Custom Application accordingly.
- Usage with AWS services: For example, you can query Amazon Athena tables as follows:
- Usage with AWS services: QUERY_EXECUTION_ID=$(aws athena start-query-execution \
- Usage with AWS services: --query-string "SELECT * FROM db_tip.table_example LIMIT 3" \
- Usage with AWS services: --work-group "tip-workgroup" \
- Usage with AWS services: --profile my-tti-profile \

## Limitations and caveats

- Security considerations: This application retrieves and stores locally the tokens issued by the identity provider, as well as temporary IAM credentials issued from the backend application and optionally by Amazon S3 Access Grants. By default, the information is stored in the local path ~/.aws_tip_cli (can be configured with the environment variable AWS_TIP_CLI).
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/access-aws-services-programmatically-using-tip/blob/main/README.md
- README SHA: 459f6b4250f79bcb0147455fa89e2070606a4799
- Manifests: requirements.txt, setup.py
- Sampled source files: src/main.py, src/auth/base_auth.py
- Git tree state: captured
- Evidence fingerprint: 2cb7ea1cef903017c65611a621ac673504aca549c66cfe722483c921f9a66571

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
