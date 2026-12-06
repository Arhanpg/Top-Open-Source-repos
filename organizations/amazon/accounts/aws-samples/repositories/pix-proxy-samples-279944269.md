# aws-samples/pix-proxy-samples

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/pix-proxy-samples](https://github.com/aws-samples/pix-proxy-samples)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/pix-proxy-samples/blob/master/README.md)
- README blob SHA: 295acc6aa4f8e8dac35725354a9b717f14fce561
- README bytes captured: 1237
- README truncated at capture limit: False
- Repository ID: 279944269
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This project contains source code and supporting files to exemplify digital signature and secure message transmission to the Brazilian Instant Payment System (PIX). The architectures represent a proxy for communication with Brazilian Central Bank (BACEN).

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T00:23:29+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- Architectures to exemplify digital signature and secure message transmission to the Brazilian Instant Payment System (PIX)
- ***You can clone, change, execute it, but *it should not be used as a basis for building the final integration* of the Financial Institution with PIX (SPI and DICT).***
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 77,836 |
| Dockerfile | 1,570 |
| Shell | 756 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- proxy/pom.xml (capture: captured) — dependency clues: bom, camel-quarkus-bom, commons-io, jandex-maven-plugin, junit, lombok, maven-compiler-plugin, maven-shade-plugin, pix, pix-core, quarkus-bom, quarkus-maven-plugin
- proxy/cloudhsm/pom.xml (capture: captured) — dependency clues: pix, pix-cloudhsm
- proxy/core/pom.xml (capture: captured) — dependency clues: commons-io, json, junit, lombok, maven-compiler-plugin, pix, pix-core, slf4j-api
- proxy/kms/pom.xml (capture: captured) — dependency clues: apache-client, firehose, kms-jce-provider, lombok, maven-antrun-plugin, maven-assembly-plugin, netty-nio-client, pix, pix-core, pix-kms-proxy-sync, quarkus-amazon-lambda, quarkus-junit5, quarkus-maven-plugin, quarkus-test-amazon-lambda, secretsmanager, ssm, url-connection-client
- proxy/test/pom.xml (capture: captured) — dependency clues: apache-client, camel-quarkus-netty-http, commons-io, lombok, netty-nio-client, netty-transport-native-epoll, pix, pix-core, pix-proxy-test, quarkus-maven-plugin, ssm, url-connection-client
- proxy/cloudhsm/cavium/pom.xml (capture: captured) — dependency clues: cloudhsm, download-maven-plugin, maven-antrun-plugin, maven-install-plugin, pix-cloudhsm, pix-cloudhsm-cavium, rpm-maven-plugin

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 33
- Forks at capture: 13
- Last updated: 2026-06-02T14:34:11Z
- Last pushed: 2025-12-19T22:49:41Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/pix-proxy-samples)
- [README](https://github.com/aws-samples/pix-proxy-samples/blob/master/README.md)
- [Issues](https://github.com/aws-samples/pix-proxy-samples/issues)
- [Releases](https://github.com/aws-samples/pix-proxy-samples/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
