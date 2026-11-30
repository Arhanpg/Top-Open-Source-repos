# aws-samples/aws-cdk-managed-elkk

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-cdk-managed-elkk](https://github.com/aws-samples/aws-cdk-managed-elkk)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-cdk-managed-elkk/blob/master/README.md)
- README blob SHA: f4cc39a070e7c2b3911f4f29603b74fe94bd977c
- README bytes captured: 20063
- README truncated at capture limit: False
- Repository ID: 251445590
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Managed ELKK stack implemented with the AWS CDK

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T14:17:33+00:00

### Short excerpt (up to 300 words)

> Filebeat agents will be The following tools are

### README headings

- Amazon Managed ELKK
- Table of Contents
- Context <a name="context"></a>
- Components
- Prerequisites <a name="prerequisites"></a>
- Create the Managed ELKK
- clone the repo
- move to directory
- bootstrap the remaining setup (assumes us-east-1)
- activate the virtual environment
- Bootstrap the CDK
- bootstrap the cdk
- Amazon Virtual Private Cloud <a name="vpc"></a>
- deploy the vpc stack
- Amazon Managed Streaming for Apache Kafka <a name="kafka"></a>
- deploy the kafka stack
- get the ec2 instance public dns
- use the public dns to connect to the amazon ec2 instance
- Get the cluster ARN
- Get the bootstrap brokers
- Connect to the cluster as a producer on the Kafka topic "elkktopic"
- get the ec2 instance public dns
- use the public dns to connect to the ec2 instance
- Get the cluster ARN
- Get the bootstrap brokers
- Connect to the cluster as a consumer
- Filebeat <a name=filebeat></a>
- deploy the Filebeat stack
- get the Filebeat ec2 instance public dns
- use the public dns to connect to the filebeat ec2 instance

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Components

> Filebeat agents will be

### Technology and requirements: Prerequisites <a name="prerequisites"></a>

> The following tools are

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 76,137 |
| Dockerfile | 1,997 |
| Shell | 515 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured)
- setup.py (capture: captured)
- kibana/Dockerfile (capture: captured)
- kibana/requirements.txt (capture: captured) — dependency clues: certifi, chardet, idna, requests, urllib3
- logstash/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 42
- Forks at capture: 18
- Last updated: 2024-07-09T04:19:34Z
- Last pushed: 2026-01-07T23:19:35Z
- Topics: amazon-elasticsearch-service, amazon-msk, amazon-s3, aws-cdk, aws-fargate, elasticsearch, filebeat, kafka, kibana, logstash

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-cdk-managed-elkk)
- [README](https://github.com/aws-samples/aws-cdk-managed-elkk/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-cdk-managed-elkk/issues)
- [Releases](https://github.com/aws-samples/aws-cdk-managed-elkk/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
