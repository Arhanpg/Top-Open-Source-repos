# aws-samples/greengrass-v2-sagemaker-edge-manager-python

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/greengrass-v2-sagemaker-edge-manager-python](https://github.com/aws-samples/greengrass-v2-sagemaker-edge-manager-python)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/greengrass-v2-sagemaker-edge-manager-python/blob/main/README.md)
- README blob SHA: a3babfa0dc2adc0846c6a119d1cefa153460dc27
- README bytes captured: 5501
- README truncated at capture limit: False
- Repository ID: 335699264
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T12:09:13+00:00

### Short excerpt (up to 300 words)

> ./scripts/install-ggv2-ssh.sh $AWS_PROFILE $SSH_USER $SSH_HOST aws s3 mb s3://$BUCKET_NAME See CONTRIBUTING for more

### README headings

- greengrass-v2-sagemaker-edge-manager-python
- AWS CLI setup
- Define key variables
- Allow executions of scripts
- Make S3 bucket for your custom components
- Download/upload Darknet sample model
- Create SageMaker Execution Role
- Compile model with SageMaker Neo
- Package Neo model in SageMaker Edge Manager
- Download, install, provision, and start Greengrass v2
- Download SageMaker Edge Manager archive
- Add SageMaker Edge Manager agent binary to artifacts
- Compile and add SageMaker Edge Manager Python client stubs to artifacts
- Create device fleet in SageMaker Edge Manager, and add device to fleet
- Update recipes
- Upload your custom components to S3 bucket
- Create/Update your Greengrass v2 deployment
- Configure SageMaker Edge Manager public component
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Download, install, provision, and start Greengrass v2

> ./scripts/install-ggv2-ssh.sh $AWS_PROFILE $SSH_USER $SSH_HOST

### Architecture and design: Make S3 bucket for your custom components

> aws s3 mb s3://$BUCKET_NAME

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 10,974 |
| Python | 6,635 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- examples/mxnet_gluon_ssd_lambda_function/requirements.txt (capture: captured) — dependency clues: awscli, botocore, grpcio, grpcio-tools, numpy, protobuf, scipy, tensorrt, uff

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 23
- Forks at capture: 8
- Last updated: 2026-01-21T18:44:50Z
- Last pushed: 2026-03-01T17:02:13Z
- Topics: greengrassv2, s3

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/greengrass-v2-sagemaker-edge-manager-python)
- [README](https://github.com/aws-samples/greengrass-v2-sagemaker-edge-manager-python/blob/main/README.md)
- [Issues](https://github.com/aws-samples/greengrass-v2-sagemaker-edge-manager-python/issues)
- [Releases](https://github.com/aws-samples/greengrass-v2-sagemaker-edge-manager-python/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
