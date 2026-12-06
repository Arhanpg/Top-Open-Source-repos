# aws-samples/playground-persistent-cluster

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/playground-persistent-cluster](https://github.com/aws-samples/playground-persistent-cluster)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/playground-persistent-cluster/blob/main/README.md)
- README blob SHA: 9f599fc9285d38284c02175f3df19270fd88d7be
- README bytes captured: 11703
- README truncated at capture limit: False
- Repository ID: 760306536
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Experimental scripts for Amazon SageMaker HyperPod

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T00:26:17+00:00

### Short excerpt (up to 300 words)

> This repo provides a See CONTRIBUTING for more

### README headings

- Advance and experimental quickstart for Amazon SageMaker HyperPod
- 1. Deploy cluster
- Dependencies:
- - mandatory: awscli, boto3, jq
- - optional : awslogs, tmux
- Step 1.1. Create S3 bucket in whatever way you like
- Step 1.2. Create a self-signed certificate and LDAP auth token
- Step 1.3. Update environment variables and add bin/ to PATH.
- Step 1.4. Create VPC with at least two AZs
- Step 1.5. Create FSx Lustre in whatever way you like
- Step 1.6. Create AWS Managed MS AD with LDAPS endpoint
- Step 1.7. Create SMHP cluster
- Optional: customize files under src/LifecycleScripts/base-config/ and/or src/lcc-data/
- vi ...
- 1.1. Create an S3 bucket
- 1.2. Create a self-signed certificate and an LDAP authentication token
- 1.3. Edit `profile.sh` files, then on your shell do a `source ./profile.sh`
- 1.4. Create a new VPC with at least _two_ AZs
- Deploy a CloudFormation template.
- Update an existing CloudFormation stack.
- 1.5. Create an FSx Lustre
- 1.6. Create a new AWS Managed Microsoft AD with LDAPS endpoint
- 1.7. Create SMHP cluster
- 2. Access HyperPod cluster
- Connect via ssm, so need to switch user.
- Connect via ssm, so need to switch user. This time to the sample AD user.
- 3. Security
- 4. License
- 5. References

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Advance and experimental quickstart for Amazon SageMaker HyperPod

> This repo provides a

### Limitations and security: 3. Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 76,244 |
| Python | 13,072 |
| Vim Script | 2,341 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 1
- Last updated: 2026-01-22T01:57:33Z
- Last pushed: 2024-05-03T07:24:24Z
- Topics: hyperpod, quality-of-life, sagemaker

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/playground-persistent-cluster)
- [README](https://github.com/aws-samples/playground-persistent-cluster/blob/main/README.md)
- [Issues](https://github.com/aws-samples/playground-persistent-cluster/issues)
- [Releases](https://github.com/aws-samples/playground-persistent-cluster/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
