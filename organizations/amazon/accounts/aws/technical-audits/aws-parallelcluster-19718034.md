# aws/aws-parallelcluster

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-parallelcluster
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:41:07+00:00

## Project purpose

AWS ParallelCluster - HPC for the Cloud =======================================

## Why this project is used

AWS ParallelCluster is an AWS supported Open Source cluster management tool to deploy and manage HPC clusters in the AWS cloud.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Smithy, Dockerfile, Ruby, Jinja, C
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, assertpy, aws-cdk.aws-batch, aws-cdk.aws-cloudformation, aws-cdk.aws-codebuild, aws-cdk.aws-dynamodb, aws-cdk.aws-ec2, aws-cdk.aws-efs, aws-cdk.aws-events, aws-cdk.aws-fsx, aws-cdk.aws-iam, aws-cdk.aws-imagebuilder, aws-cdk.aws-logs, aws-cdk.aws-route53, aws-cdk.aws-sqs, aws-cdk.aws-ssm, aws-cdk.core, aws-lambda-powertools, aws-xray-sdk, aws_cdk.aws-cloudwatch, aws_cdk.aws-lambda, boto3, botocore, click, connexion, constructs, flask, freezegun, jinja2, jmespath, marshmallow, munch, packaging, pytest, pytest-cov, pytest-datadir, pytest-html, pytest-mock, pytest-xdist, python-dateutil, recordclass, six, tabulate, werkzeug
- Build/package tools: Gradle build file, Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cloudformation/external-slurmdbd/app.py, api/client/src/git_push.sh, api/client/src/pcluster_client/__init__.py, api/client/src/pcluster_client/api/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-parallelcluster/blob/develop/README.md
- README SHA: 24ba68cb73de465b5e4c238f895d3d167ef5d413
- Manifests: api/build.gradle, cli/requirements.txt, cli/setup.py, api/client/requirements.txt, api/tests/Dockerfile, cli/tests/requirements.txt
- Sampled source files: cloudformation/external-slurmdbd/app.py, api/client/src/git_push.sh, api/client/src/pcluster_client/__init__.py, api/client/src/pcluster_client/api/__init__.py
- Git tree state: captured
- Evidence fingerprint: 7bf4d3271828260d62176eea9642f3a91fde50f38b83a21c336d7eab01fdb39f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
