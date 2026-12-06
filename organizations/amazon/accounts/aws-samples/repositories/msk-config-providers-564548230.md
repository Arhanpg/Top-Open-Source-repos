# aws-samples/msk-config-providers

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/msk-config-providers](https://github.com/aws-samples/msk-config-providers)
- Default branch: trunk
- README: [Open upstream README](https://github.com/aws-samples/msk-config-providers/blob/trunk/README.md)
- README blob SHA: d1cfbed8df9ea769070c1d7cc438b62e3db079e6
- README bytes captured: 5524
- README truncated at capture limit: False
- Repository ID: 564548230
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T22:47:44+00:00

### Short excerpt (up to 300 words)

> This repository provides samples of Apache Kafka Config Providers that can be used to integrate Kafka client properties with other systems. Following Kafka clients can

### README headings

- Apache Kafka Config Providers
- How to use
- define names of config providers:
- provide implementation classes for each provider:
- configure a config provider (if it needs additional initialization), for example you can provide a region where the secrets or S3 buckets are located:
- below is an example of config provider usage to supply a truststore location and its password.
- Actual parameter names depend on how those config providers are used in the client's configuration.
- Example of accessing a Secret via an ARN which has been URL Encoded
- Kafka Connect Users:
- Reload configuration and restart connector every 5 minutes:
- Retrieve the entire secret value as a raw string:
- Also works with URL-encoded ARNs:
- TTL is supported with the two-segment form:
- Configure Base64 encoding for raw secret retrieval:
- The resolved value will be a Base64-encoded string that your application decodes at runtime:
- Build
- Access Management
- Road Map

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: Apache Kafka Config Providers

> This repository provides samples of Apache Kafka Config Providers that can be used to integrate Kafka client properties with other systems. Following Kafka clients can

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 58,196 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: jackson-databind, junit-jupiter-engine, kafka-clients, maven-compiler-plugin, maven-dependency-plugin, maven-jar-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-core, msk-config-providers, s3, secretsmanager, slf4j-nop, ssm

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 21
- Forks at capture: 12
- Last updated: 2026-11-09T19:46:19Z
- Last pushed: 2026-07-23T17:18:15Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/msk-config-providers)
- [README](https://github.com/aws-samples/msk-config-providers/blob/trunk/README.md)
- [Issues](https://github.com/aws-samples/msk-config-providers/issues)
- [Releases](https://github.com/aws-samples/msk-config-providers/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
