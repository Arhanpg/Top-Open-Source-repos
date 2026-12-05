# aws-samples/emr-remote-shuffle-service

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/emr-remote-shuffle-service](https://github.com/aws-samples/emr-remote-shuffle-service)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/emr-remote-shuffle-service/blob/main/README.md)
- README blob SHA: fef6dc00aecc2061f04212a6e49f953a372f309d
- README bytes captured: 25270
- README truncated at capture limit: False
- Repository ID: 689845417
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T01:11:04+00:00

### Short excerpt (up to 300 words)

> docker buildx create --name git clone https://github.com/aws-samples/emr-remote-shuffle-service.git cd docker buildx create --name

### README headings

- EMR remote shuffle service
- Setup instructions:
- Prerequisite
- Infrastructure
- Enable Remote Shuffle Server (RSS)
- 1. Install Apache Celeborn on EKS
- Build Docker Images
- Login to ECR
- create a new repository as a one-off task
- Build & push server & client docker images
- build server
- push the image to ECR
- validate if the Docker Buildx CLI extension is installed
- (once-off task) create a new builder that gives access to the new multi-architecture features
- build and push the custom image supporting multi-platform
- build client for EMR on EKS
- build client for OSS Spark
- Run Celeborn shuffle service in EKS
- check the `yaml`, ensure varaibles are populated first
- validate in a web browser - localhost:9090, go to menu of status->targets
- create pod monitor for Spark apps
- config celeborn server and replace docker images if needed
- install Celeborn for Spark3.3 (EMR 6.10)
- install another Celeborn cluster for Spark3.5(EMR 7.0) if needed
- some data were persisted to the Direct memory usage(offheap memory) & disk
- some shuffle files were commited to RSS from a Spark app
- OPTIONAL: only if prometheus operator is installed
- scale worker or master if needed
- uninstall celeborn if needed
- 2. Install Apache Celeborn on EC2

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: (once-off task) create a new builder that gives access to the new multi-architecture features

> docker buildx create --name

### Getting started and usage: 1. Install Apache Celeborn on EKS

> git clone https://github.com/aws-samples/emr-remote-shuffle-service.git cd

### Architecture and design: (once-off task) create a new builder that gives access to the new multi-architecture features

> docker buildx create --name

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 17,874 |
| Dockerfile | 7,262 |
| Python | 2,709 |
| Go Template | 2,501 |
| Scala | 2,457 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- charts/celeborn-shuffle-service/Chart.yaml (capture: captured)
- docker/celeborn-emr-client/Dockerfile (capture: captured)
- docker/celeborn-oss-client/Dockerfile (capture: captured)
- docker/celeborn-server/Dockerfile (capture: captured)
- docker/test-jdk8/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 19
- Forks at capture: 4
- Last updated: 2026-08-20T07:44:31Z
- Last pushed: 2026-11-23T03:01:30Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/emr-remote-shuffle-service)
- [README](https://github.com/aws-samples/emr-remote-shuffle-service/blob/main/README.md)
- [Issues](https://github.com/aws-samples/emr-remote-shuffle-service/issues)
- [Releases](https://github.com/aws-samples/emr-remote-shuffle-service/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
