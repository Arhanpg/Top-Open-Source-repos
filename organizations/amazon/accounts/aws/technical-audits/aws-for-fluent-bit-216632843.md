# aws/aws-for-fluent-bit

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-for-fluent-bit
- Default branch: mainline
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T23:48:29+00:00

## Project purpose

> [!IMPORTANT] > The 2.x AWS for Fluent Bit image is based on Amazon Linux 2 (AL2) and now only receives updates when the AL2 base image is updated. > aws-for-fluent-bit v2 will reach its end of life on June 30, 2026, mirroring the upstream Amazon Linux 2 EOL date. After this date, 2.x image updates will stop if AL2 base image updates cease. > We encourage customers to migrate to the 3.x image, which is based on Amazon Linux 2023 and includes long-term support through 2028.

## Why this project is used

The source of the amazon/aws-for-fluent-bit container image

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Go, PowerShell, C++, Python, Makefile, Java, Lua, Dockerfile, C, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-cdk-lib, aws-cdk.aws_autoscaling, aws-cdk.aws_ec2, aws-cdk.aws_ecs, aws-cdk.aws_iam, aws-cdk.aws_kinesis, aws-cdk.aws_kinesisfirehose, aws-cdk.aws_logs, aws-cdk.aws_s3, aws-cdk.core, boto3, constructs, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/feature/s3/manager, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/cloudwatchlogs, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/davecgh/go-spew, github.com/pmezard/go-difflib, github.com/sirupsen/logrus, github.com/stretchr/testify, golang.org/x/sys, gopkg.in/yaml.v3
- Build/package tools: Docker build configuration, Go module manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: integ/test_init/integ_test/app.py, load_tests/create_testing_resources/ecs/app.py, load_tests/create_testing_resources/eks/app.py, load_tests/create_testing_resources/kinesis_s3_firehose/app.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-for-fluent-bit/blob/mainline/README.md
- README SHA: b3ddddf0fc723f8b630ca6de879e4ba7b588e02e
- Manifests: go.mod, Makefile, load_tests/pyproject.toml, load_tests/requirements.txt, integ/clean_cloudwatch/Dockerfile, integ/emf_logger/Dockerfile
- Sampled source files: integ/test_init/integ_test/app.py, load_tests/create_testing_resources/ecs/app.py, load_tests/create_testing_resources/eks/app.py, load_tests/create_testing_resources/kinesis_s3_firehose/app.py
- Git tree state: captured
- Evidence fingerprint: b037e6f2d0ae5658aa9bfe1711658fe1b1545c00e37f41d3fd9953c1cc1475a3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
