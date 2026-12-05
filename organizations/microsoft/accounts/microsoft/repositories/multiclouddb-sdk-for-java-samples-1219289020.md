# microsoft/multiclouddb-sdk-for-java-samples

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/multiclouddb-sdk-for-java-samples](https://github.com/microsoft/multiclouddb-sdk-for-java-samples)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/multiclouddb-sdk-for-java-samples/blob/main/README.md)
- README blob SHA: a7c62f33efbff92ff62f28deb0f422a9b738676f
- README bytes captured: 18046
- README truncated at capture limit: False
- Repository ID: 1219289020
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T13:24:58+00:00

### Short excerpt (up to 300 words)

> cd <multiclouddb-sdk-for-java> mvn clean

### README headings

- Multicloud DB SDK — Sample Applications
- Prerequisites
- 1 — Java 17+
- 2 — Build this project
- In this repo root
- Portable CRUD + Query Sample
- Against Cosmos DB (local emulator)
- Against DynamoDB (local)
- Against Spanner (emulator)
- Running the Samples
- Risk Analysis Platform
- Against Cosmos DB (local emulator)
- Against Cosmos DB (cloud)
- Against DynamoDB (local)
- Against DynamoDB (cloud)
- TODO App
- Against Cosmos DB (local emulator)
- Against DynamoDB (local)
- Change Feed Samples
- edit change-feed-cosmos-cloud.properties to fill in endpoint + key
- edit change-feed-dynamo-cloud.properties to set multiclouddb.connection.region
- credentials come from the default AWS provider chain — make sure
- `aws sts get-caller-identity` succeeds first (e.g. `aws configure` / `aws sso login`)
- 1. One-shot change feed demo (`ChangeFeedSample`)
- Live Cosmos
- Cosmos emulator (default)
- DynamoDB Local (auto-enables a NEW_AND_OLD_IMAGES stream)
- Live DynamoDB (AWS) — see "First-time setup" above; creds from the AWS chain
- Live Cosmos
- Cosmos emulator (default)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Build & install the SDK locally

> cd <multiclouddb-sdk-for-java> mvn clean

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 168,690 |
| HTML | 67,964 |
| Shell | 13,265 |
| PowerShell | 11,637 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: azure-cosmos, dynamodb, exec-maven-plugin, jackson-databind, jcl-over-slf4j, logback-classic, maven-compiler-plugin, maven-enforcer-plugin, maven-shade-plugin, multiclouddb-api, multiclouddb-provider-cosmos, multiclouddb-provider-dynamo, multiclouddb-provider-spanner, multiclouddb-samples

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 0
- Forks at capture: 4
- Last updated: 2026-07-01T17:17:26Z
- Last pushed: 2026-07-24T00:58:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/multiclouddb-sdk-for-java-samples)
- [README](https://github.com/microsoft/multiclouddb-sdk-for-java-samples/blob/main/README.md)
- [Issues](https://github.com/microsoft/multiclouddb-sdk-for-java-samples/issues)
- [Releases](https://github.com/microsoft/multiclouddb-sdk-for-java-samples/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
