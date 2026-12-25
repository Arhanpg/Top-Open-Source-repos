# awslabs/aws-lambda-redshift-loader

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-lambda-redshift-loader
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:25:56+00:00

## Project purpose

With this AWS Lambda function, it's never been easier to get file data into Amazon Redshift. You simply drop files into pre-configured locations on Amazon S3, and this function automatically loads into your Amazon Redshift clusters.

## Why this project is used

Amazon Redshift Database Loader implemented in AWS Lambda

## Core features

- Using AWS Lambda with Amazon Redshift: Using AWS Lambda with Amazon Redshift
  - Evidence: README.md#Please note that this function is now deprecated, and instead we recommend that you use the Auto COPY feature built into Redshift. Please see https://aws.amazon.com/blogs/big-data/simplify-data-ingestion-from-amazon-s3-to-amazon-redshift-using-auto-copy-preview/ for more information
- Installing with AWS CloudFormation (Recommended): Installing with AWS CloudFormation (Recommended)
  - Evidence: README.md#Please note that this function is now deprecated, and instead we recommend that you use the Auto COPY feature built into Redshift. Please see https://aws.amazon.com/blogs/big-data/simplify-data-ingestion-from-amazon-s3-to-amazon-redshift-using-auto-copy-preview/ for more information
- Installing Manually: Installing Manually
  - Evidence: README.md#Please note that this function is now deprecated, and instead we recommend that you use the Auto COPY feature built into Redshift. Please see https://aws.amazon.com/blogs/big-data/simplify-data-ingestion-from-amazon-s3-to-amazon-redshift-using-auto-copy-preview/ for more information
- Before you deploy - Lambda Execution Role: Before you deploy - Lambda Execution Role
  - Evidence: README.md#Please note that this function is now deprecated, and instead we recommend that you use the Auto COPY feature built into Redshift. Please see https://aws.amazon.com/blogs/big-data/simplify-data-ingestion-from-amazon-s3-to-amazon-redshift-using-auto-copy-preview/ for more information
- Deploy the function: Deploy the function
  - Evidence: README.md#Please note that this function is now deprecated, and instead we recommend that you use the Auto COPY feature built into Redshift. Please see https://aws.amazon.com/blogs/big-data/simplify-data-ingestion-from-amazon-s3-to-amazon-redshift-using-auto-copy-preview/ for more information
- Lambda Function Versions: Lambda Function Versions
  - Evidence: README.md#Please note that this function is now deprecated, and instead we recommend that you use the Auto COPY feature built into Redshift. Please see https://aws.amazon.com/blogs/big-data/simplify-data-ingestion-from-amazon-s3-to-amazon-redshift-using-auto-copy-preview/ for more information
- Configuring your VPC for connections between AWS Lambda and Redshift: Configuring your VPC for connections between AWS Lambda and Redshift
  - Evidence: README.md#Please note that this function is now deprecated, and instead we recommend that you use the Auto COPY feature built into Redshift. Please see https://aws.amazon.com/blogs/big-data/simplify-data-ingestion-from-amazon-s3-to-amazon-redshift-using-auto-copy-preview/ for more information
- Entering the Configuration: Entering the Configuration
  - Evidence: README.md#Please note that this function is now deprecated, and instead we recommend that you use the Auto COPY feature built into Redshift. Please see https://aws.amazon.com/blogs/big-data/simplify-data-ingestion-from-amazon-s3-to-amazon-redshift-using-auto-copy-preview/ for more information
- The S3 Prefix: The S3 Prefix
  - Evidence: README.md#Please note that this function is now deprecated, and instead we recommend that you use the Auto COPY feature built into Redshift. Please see https://aws.amazon.com/blogs/big-data/simplify-data-ingestion-from-amazon-s3-to-amazon-redshift-using-auto-copy-preview/ for more information
- Hive Partitioning Style Wildcards: Hive Partitioning Style Wildcards
  - Evidence: README.md#Please note that this function is now deprecated, and instead we recommend that you use the Auto COPY feature built into Redshift. Please see https://aws.amazon.com/blogs/big-data/simplify-data-ingestion-from-amazon-s3-to-amazon-redshift-using-auto-copy-preview/ for more information
- Prefix Matching: Prefix Matching
  - Evidence: README.md#Please note that this function is now deprecated, and instead we recommend that you use the Auto COPY feature built into Redshift. Please see https://aws.amazon.com/blogs/big-data/simplify-data-ingestion-from-amazon-s3-to-amazon-redshift-using-auto-copy-preview/ for more information
- Loading multiple Redshift clusters concurrently: Loading multiple Redshift clusters concurrently
  - Evidence: README.md#Please note that this function is now deprecated, and instead we recommend that you use the Auto COPY feature built into Redshift. Please see https://aws.amazon.com/blogs/big-data/simplify-data-ingestion-from-amazon-s3-to-amazon-redshift-using-auto-copy-preview/ for more information
- Support for Notifications & Complex Workflows: Support for Notifications & Complex Workflows
  - Evidence: README.md#Please note that this function is now deprecated, and instead we recommend that you use the Auto COPY feature built into Redshift. Please see https://aws.amazon.com/blogs/big-data/simplify-data-ingestion-from-amazon-s3-to-amazon-redshift-using-auto-copy-preview/ for more information
- Operations Guide: Operations Guide
  - Evidence: README.md#Please note that this function is now deprecated, and instead we recommend that you use the Auto COPY feature built into Redshift. Please see https://aws.amazon.com/blogs/big-data/simplify-data-ingestion-from-amazon-s3-to-amazon-redshift-using-auto-copy-preview/ for more information
- Viewing Previous Batches & Status: Viewing Previous Batches & Status
  - Evidence: README.md#Please note that this function is now deprecated, and instead we recommend that you use the Auto COPY feature built into Redshift. Please see https://aws.amazon.com/blogs/big-data/simplify-data-ingestion-from-amazon-s3-to-amazon-redshift-using-auto-copy-preview/ for more information

## Technology stack

- Languages: JavaScript, Shell, Python, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: agentkeepalive, async, aws-sdk, color-string, expect, https-proxy-agent, lodash, minimist, mocha, pg, pg-ka-fix, pgpass, regex, semver, uuid, winston
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: index.js, addAdditionalClusterEndpoint.js, batchOperations.js, bin/build.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: When the Redshift COPY command is created, by default the Lambda function will use a
- Security: temporary STS token as credentials for Redshift to use when accessing S3. You can also optionally configure
- Security: an Access Key and Secret Key which will be used instead, and the setup utility will encrypt the secret key.
- Security: Redshift supports two options for connecting to the cluster: IAM Role based authentication, and Username/Password based authentication. While we highly recommend using IAM Role based authentication, it is not avialable with this utility as it requires the use of the Redshift JDBC Driver, which we don't yet support in this module.
- Security: The database password, as well as the master symmetric key used for encryption operations, must be encrypted by the Amazon Key Management Service before running the setup utility. To perform this encryption, you will use the encryptValue.js script supplied with this project. The encryption is done with a KMS Customer Master Key with an alias named 
- Security: If you would like support for storage of passwords in the SSM Parameter Store, please +1 this issue.

## Evidence and provenance

- README: https://github.com/awslabs/aws-lambda-redshift-loader/blob/master/README.md
- README SHA: b87a680baccbc4a1f0787728203f5eafc7f0d434
- Manifests: package.json
- Sampled source files: index.js, addAdditionalClusterEndpoint.js, batchOperations.js, bin/build.sh
- Git tree state: captured
- Evidence fingerprint: 045fbc708b3982afd2afda6b8aa0e0a12ad745bdc02bf7dc705e34f56de1cbb9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
