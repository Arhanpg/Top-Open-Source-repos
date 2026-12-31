# aws-samples/amazon-emr-with-delta-lake

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-emr-with-delta-lake
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:15:36+00:00

## Project purpose

This guide helps you quickly explore the main features of Delta Lake. It provides code snippets that show how to read from and write to Delta tables with Amazon EMR.

## Why this project is used

Amazon EMR Notebook to show how to read from and write to Delta tables with Amazon EMR

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Batchfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-cdk-lib, constructs
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: emr_studio_with_emr_on_ec2/app.py, emr_studio_with_emr_on_ec2/cdk_stacks/__init__.py, emr_studio_with_emr_on_ec2/cdk_stacks/emr_cluster.py, emr_studio_with_emr_on_ec2/cdk_stacks/emr_studio.py

## Setup and usage

- Quickstart: 1. Create an **EMR Studio integrated with EMR on EC2** using AWS CDK (Check details in instructions)
- Quickstart: 2. Open the Amazon EMR console at https://console.aws.amazon.com/elasticmapreduce/
- Quickstart: 3. Open the EMR Studio and create an **EMR Studio Workspace**
- Quickstart: 4. Launch the EMR Studio Workspace
- Quickstart: 5. Attach the EMR Cluster to a Jupyter Notebook by following quick guide:
- Quickstart: On the EMR Studio Workspace Web Console.
- Quickstart: - Step 1. Create a new workspace without attaching the EMR cluster.
- Quickstart: - Step 2. Launch the workspace.

## Limitations and caveats

- Compatibility with Apache Spark: :information_source: ** The following table lists are lastly updated on 3 Aug 2024 **
- Compatibility with Apache Spark: | Delta lake version | Apache Spark version |
- Compatibility with Apache Spark: |--------------------|----------------------|
- Compatibility with Apache Spark: | 0.7.x and 0.8.x | 3.0.x |
- Compatibility with Apache Spark: | Below 0.7.x | 2.4.2 - 2.4. \ |
- Compatibility with Apache Spark: * More infomration at: Delta Lake releases
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-emr-with-delta-lake/blob/main/README.md
- README SHA: 73fa0d30f9fca1244dcbb5c5d523b236ff1fa991
- Manifests: emr_studio_with_emr_on_ec2/requirements.txt
- Sampled source files: emr_studio_with_emr_on_ec2/app.py, emr_studio_with_emr_on_ec2/cdk_stacks/__init__.py, emr_studio_with_emr_on_ec2/cdk_stacks/emr_cluster.py, emr_studio_with_emr_on_ec2/cdk_stacks/emr_studio.py
- Git tree state: captured
- Evidence fingerprint: bbb2faab90e6529b66684aeb4759f5e78b8d246873a7ccf48c219271d87f34a2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
