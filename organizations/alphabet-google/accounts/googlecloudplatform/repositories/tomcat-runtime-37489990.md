# GoogleCloudPlatform/tomcat-runtime

- Company: Alphabet (Google)
- GitHub account: [https://github.com/GoogleCloudPlatform](https://github.com/GoogleCloudPlatform)
- Mapping status: official-project-linked
- Repository: [GoogleCloudPlatform/tomcat-runtime](https://github.com/GoogleCloudPlatform/tomcat-runtime)
- Default branch: master
- README: [Open upstream README](https://github.com/GoogleCloudPlatform/tomcat-runtime/blob/master/README.md)
- README blob SHA: af9f7169b82dd999df0e37d539f875d41a1644d9
- README bytes captured: 6409
- README truncated at capture limit: False
- Repository ID: 37489990
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Google Cloud Platform Apache Tomcat Docker image

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T20:36:58+00:00

### Short excerpt (up to 300 words)

> If you are using

### README headings

- Google Cloud Platform Tomcat Runtime Image
- Using the Tomcat image
- Running on App Engine Flexible
- Cloud SDK
- Using custom Dockerfile
- Other platforms
- Configuring Tomcat
- Tomcat properties
- Security best practices
- Execute tomcat with a non-root user
- Optional Features
- Distributed sessions
- Usage outside of Google Cloud Platform
- Stackdriver Trace
- Usage outside of Google Cloud Platform
- Stackdriver Logging
- Optional configuration
- Enabling gzip compression
- Development Guide
- Contributing changes
- Licensing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Usage outside of Google Cloud Platform

> If you are using

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 94,954 |
| Shell | 13,639 |
| Dockerfile | 4,745 |
| HTML | 32 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: checkstyle, docker-maven-plugin, maven-checkstyle-plugin, maven-compiler-plugin, maven-dependency-plugin, maven-enforcer-plugin, maven-resources-plugin, tomcat-parent
- tomcat-gcp-lib/pom.xml (capture: captured) — dependency clues: core, error_prone_core, google-auth-library-oauth2-http, google-cloud-datastore, grpc-all, guava, junit, maven-assembly-plugin, maven-compiler-plugin, maven-failsafe-plugin, maven-surefire-plugin, mockito-inline, netty-tcnative-boringssl-static, plexus-compiler-javac-errorprone, tomcat-catalina, tomcat-gcp-lib, tomcat-parent, trace-grpc-api-service
- tomcat/pom.xml (capture: captured) — dependency clues: docker-maven-plugin, exec-maven-plugin, maven-dependency-plugin, maven-resources-plugin, tomcat, tomcat-gcp-lib, tomcat-parent
- tests/test-distributed-war/pom.xml (capture: captured) — dependency clues: docker-maven-plugin, javax.servlet-api, maven-resources-plugin, maven-war-plugin, test-distributed-war, tomcat-parent
- tests/test-war-integration/pom.xml (capture: captured) — dependency clues: docker-maven-plugin, google-cloud-logging, google-cloud-monitoring, jackson-databind, javax.servlet-api, maven-resources-plugin, maven-war-plugin, test-war-integration, tomcat-parent
- tests/test-war-simple/pom.xml (capture: captured) — dependency clues: docker-maven-plugin, javax.servlet-api, maven-resources-plugin, maven-war-plugin, test-war-simple, tomcat-parent

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 11
- Forks at capture: 10
- Last updated: 2024-05-08T16:14:30Z
- Last pushed: 2018-07-24T18:18:58Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/GoogleCloudPlatform/tomcat-runtime)
- [README](https://github.com/GoogleCloudPlatform/tomcat-runtime/blob/master/README.md)
- [Issues](https://github.com/GoogleCloudPlatform/tomcat-runtime/issues)
- [Releases](https://github.com/GoogleCloudPlatform/tomcat-runtime/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
