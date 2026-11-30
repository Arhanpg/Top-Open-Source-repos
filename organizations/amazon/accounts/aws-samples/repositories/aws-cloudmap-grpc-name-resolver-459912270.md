# aws-samples/aws-cloudmap-grpc-name-resolver

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-cloudmap-grpc-name-resolver](https://github.com/aws-samples/aws-cloudmap-grpc-name-resolver)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-cloudmap-grpc-name-resolver/blob/main/README.md)
- README blob SHA: 0b3fb82a4d1c85e045a102c7e92d7e860c212fc1
- README bytes captured: 2559
- README truncated at capture limit: False
- Repository ID: 459912270
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This sample shows how AWS Cloud Map can be leveraged for service name resolution in gRPC. This enables client-side load balancing to improve latency and costs. For advanced use cases it enables gRPC to leverage the metadata attached to each registered service instance in AWS Cloud Map. This sample is implemented in Golang.  This sample will demonstrate how to use AWS Cloud Map to fulfill the auto-discovery of services in the context of microservices

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T15:47:59+00:00

### Short excerpt (up to 300 words)

> This repository show how AWS Cloud Map can be used as a name resolver in gRPC clients. Using the AWS Cloud Map HTTP API instead

### README headings

- Using AWS Cloud Map as gRPC name resolver
- Running the sample
- generate gRPC code
- build executable
- generate gRPC code
- build executable
- Create sample data
- with curl
- with hey, runs a total of 200 requests by default over 10s
- this will take a couple of seconds to run without giving an output
- Observe custom loadbalancing policy

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: Using AWS Cloud Map as gRPC name resolver

> This repository show how AWS Cloud Map can be used as a name resolver in gRPC clients. Using the AWS Cloud Map HTTP API instead

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 16,392 |
| TypeScript | 6,785 |
| Dockerfile | 2,179 |
| JavaScript | 2,097 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/servicediscovery, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/golang/protobuf, golang.org/x/net, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto, google.golang.org/grpc, google.golang.org/protobuf
- cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- client/Dockerfile (capture: captured)
- server/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 1
- Last updated: 2025-10-02T03:05:27Z
- Last pushed: 2023-07-05T21:13:51Z
- Topics: aws-cloudmap, golang, grpc

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-cloudmap-grpc-name-resolver)
- [README](https://github.com/aws-samples/aws-cloudmap-grpc-name-resolver/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-cloudmap-grpc-name-resolver/issues)
- [Releases](https://github.com/aws-samples/aws-cloudmap-grpc-name-resolver/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
