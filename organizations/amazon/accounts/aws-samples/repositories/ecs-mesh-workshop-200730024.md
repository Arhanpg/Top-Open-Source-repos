# aws-samples/ecs-mesh-workshop

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/ecs-mesh-workshop](https://github.com/aws-samples/ecs-mesh-workshop)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/ecs-mesh-workshop/blob/master/README.md)
- README blob SHA: 27ef590ae90b077adec57a6fc20a7bdb4b09c8e2
- README bytes captured: 2746
- README truncated at capture limit: False
- Repository ID: 200730024
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This handy workshop help the customers to quickly launch ECS with service mesh support on top of mixed type of instance in all commercial regions (include China), and also provides hands-on tutorials with best practices. It can be customized easily as per need.  

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:24:36+00:00

### Short excerpt (up to 300 words)

> The documentation is made

### README headings

- ECS Mesh Workshop
- Tutorial
- 1. [Setup infrastructure layer and stand up ECS](./docs/Infrastructure.md)
- 2. [Using on-demand instance as worker nodes](./docs/Ondemand4Worker.md)
- 3. [Using spot instance as worker nodes](./docs/Spot4Worker.md)
- 4. [Using third party solution for service mesh and monitoring](./docs/ServiceMesh.md)
- 5. [Manage persistent volumn with different storages: EBS/EFS/S3](./docs/Storage.md)
- 6. [Centralized log solution with Fluent Bit & Elasticsearch](./docs/LogsCollection.md)
- 7. Integrate CI/CD with ECS cluster
- 8. Services discovery on ECS cluster
- 9. [Automated provisoning ECS cluster by CDK](https://github.com/cc4i/go-eks#ecs)
- Tips
- Todo
- Resources
- License Summary

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: License Summary

> The documentation is made

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 7,682 |
| Go | 2,838 |
| Dockerfile | 580 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- drainer/Dockerfile (capture: captured)
- drainer/go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go, github.com/stretchr/testify
- fluentbit/Dockerfile (capture: captured)
- examples/todo/front/Dockerfile (capture: captured)
- examples/todo/front/go.mod (capture: captured) — dependency clues: github.com/gorilla/mux
- examples/todo/store/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 18
- Forks at capture: 10
- Last updated: 2025-10-07T19:25:10Z
- Last pushed: 2023-02-14T15:21:51Z
- Topics: autoscaling, china-region, cloudformation, docker, ecs, fluent-bit, golang, grafana, linkerd, service-mesh, spot

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/ecs-mesh-workshop)
- [README](https://github.com/aws-samples/ecs-mesh-workshop/blob/master/README.md)
- [Issues](https://github.com/aws-samples/ecs-mesh-workshop/issues)
- [Releases](https://github.com/aws-samples/ecs-mesh-workshop/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
