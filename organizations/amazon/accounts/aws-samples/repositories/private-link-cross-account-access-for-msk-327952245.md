# aws-samples/private-link-cross-account-access-for-msk

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/private-link-cross-account-access-for-msk](https://github.com/aws-samples/private-link-cross-account-access-for-msk)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/private-link-cross-account-access-for-msk/blob/main/README.md)
- README blob SHA: 4203359b02f7f8b5f6cef79bab5f6c6473960aeb
- README bytes captured: 11422
- README truncated at capture limit: False
- Repository ID: 327952245
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T00:36:17+00:00

### Short excerpt (up to 300 words)

> The code included in this repository and steps described below can be used to setup the PrivateLink Connectivity Pattern with Multiple NLBs to access an

### README headings

- How to setup Apache Kafka client and connect it to Amazon MSK cluster running in remote account using Private link (Multiple NLBs)
- 1. Setup Amazon MSK Cluster in Account A
- 2. Setup NLBs and Endpoint service in Account A
- 3. Setup role in Customer Account A to give read only access to Dynamo DB table created in above step to user in Customer Account B
- 4. In Customer Account B, Get Availability zone information of the Broker nodes for Amazon MSK Cluster
- 5. Setup Apache Kafka Client instance in Customer Account B
- Cleanup
- Additional Note:

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: How to setup Apache Kafka client and connect it to Amazon MSK cluster running in remote account using Private link (Multiple NLBs)

> The code included in this repository and steps described below can be used to setup the PrivateLink Connectivity Pattern with Multiple NLBs to access an

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 32,111 |
| Python | 14,405 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: PrivateLinkCrossAccount, aws-java-sdk-bom, aws-java-sdk-cloudformation, aws-java-sdk-dynamodb, aws-java-sdk-ec2, aws-java-sdk-elasticloadbalancingv2, aws-java-sdk-kafka, aws-java-sdk-route53, jcommander, kafka-clients, log4j-api, log4j-core, log4j-slf4j-impl, maven-compiler-plugin, maven-shade-plugin

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 7
- Forks at capture: 5
- Last updated: 2025-02-24T15:49:21Z
- Last pushed: 2025-12-19T22:54:14Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/private-link-cross-account-access-for-msk)
- [README](https://github.com/aws-samples/private-link-cross-account-access-for-msk/blob/main/README.md)
- [Issues](https://github.com/aws-samples/private-link-cross-account-access-for-msk/issues)
- [Releases](https://github.com/aws-samples/private-link-cross-account-access-for-msk/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
