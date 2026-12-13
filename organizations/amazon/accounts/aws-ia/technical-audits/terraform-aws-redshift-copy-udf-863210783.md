# aws-ia/terraform-aws-redshift-copy-udf

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-redshift-copy-udf
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T15:23:55+00:00

## Project purpose

This terraform module provides complimentary capabilities to COPY command by enabling data copy from S3 API compliant storage solutions such as Cloudian, MinIO, and Weka into Amazon Redshift with AWS Lambda UDF (User Defined Function).

## Why this project is used

This terraform module provides complimentary capabilities to COPY command by enabling data copy from S3 API compliant storage solutions such as Cloudian, MinIO, and Weka into Amazon Redshift with AWS Lambda UDF (User Defined Function).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, HCL, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh

## Setup and usage

- Usage: source = "aws-ia/redshift-copy-udf/aws"
- Usage: name = "redshift-copy-udf"
- Usage: vpc_subnet_ids = null # replace with comma separated values
- Usage: security_group_ids = null # replace with comma separated values
- Usage: storage_url = null # replace with storage url
- Usage: storage_user = null # replace with storage user
- Usage: storage_pass = null # replace with storage pass
- Usage: storage_token = null # replace with storage token (optional)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-redshift-copy-udf/blob/main/README.md
- README SHA: fb86873fa3e2089e5cf41f246aa0e3a6355111bc
- Manifests: .project_automation/functional_tests/Dockerfile, .project_automation/publication/Dockerfile, .project_automation/static_tests/Dockerfile
- Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh
- Git tree state: captured
- Evidence fingerprint: 2cf6ba60624a7f98686df39da80b221318bc2c696eef98e2f915d54ede863447

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
