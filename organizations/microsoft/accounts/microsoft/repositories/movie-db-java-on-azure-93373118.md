# microsoft/movie-db-java-on-azure

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/movie-db-java-on-azure](https://github.com/microsoft/movie-db-java-on-azure)
- Default branch: master
- README: [Open upstream README](https://github.com/microsoft/movie-db-java-on-azure/blob/master/README.md)
- README blob SHA: 018005353c70c8a4c801f12e5a684fd7fdd47c35
- README bytes captured: 19878
- README truncated at capture limit: False
- Repository ID: 93373118
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample movie database app built using Java on Azure

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T12:11:49+00:00

### Short excerpt (up to 300 words)

> In the following sections, It is a Spring In order to create

### README headings

- Movie Database App using Java on Azure #
- Requirements ##
- Overview ##
- Create and Deploy the Sample Application ##
- Download and customize the sample for your development environment ###
- Create the initial build ###
- Deploy Java function to Azure Functions using Maven plugin
- Deploy the internal-facing data app into a Kubernetes cluster in ACS ###
- Test your data app deployment ####
- Deploy the Internet-facing web app into Linux containers in AAS ###
- Test and diagnose your sample deployment ####
- OPTIONAL: Enable monitoring and diagnostics using third party services ###
- Enable New Relic ####
- Enable OverOps ####
- Enable Azure Application Insights ####
- Automate continuous integration and continuous deployment (CI/CD) using Jenkins ###
- Continue to develop apps and rapidly deploy them ###
- Scale apps ###
- Sample Application Summary ##
- Web App Design ###
- Data App Design ###
- Functions Design ###
- Troubleshooting ##
- 'Permission Denied' error when creating the data app ###
- 'Password Complexity' errors when provisioning the sample application ###
- Contributing ##
- Disclaimer ##

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> In the following sections,

### Architecture and design: Web App Design

> It is a Spring

### Technology and requirements: Requirements

> In order to create

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 44,065 |
| Shell | 32,141 |
| Groovy | 16,243 |
| HTML | 13,436 |
| Dockerfile | 6,041 |
| Batchfile | 2,922 |
| CSS | 2,333 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: httpclient, movie-db-java-on-azure, spring-boot-dependencies
- data-app/pom.xml (capture: captured) — dependency clues: data-app, docker-maven-plugin, fabric8-maven-plugin, hsqldb, maven-dependency-plugin, movie-db-java-on-azure, mysql-connector-java, newrelic-java, spring-boot-maven-plugin, spring-boot-starter-data-jpa, spring-boot-starter-data-rest, spring-boot-starter-test, spring-boot-starter-web
- database/pom.xml (capture: captured) — dependency clues: database-deployment, movie-db-java-on-azure, mysql-connector-java, sql-maven-plugin
- function-app/pom.xml (capture: captured) — dependency clues: azure-functions-java-core, azure-functions-maven-plugin, function-app, maven-resources-plugin
- web-app/pom.xml (capture: captured) — dependency clues: applicationinsights-core, applicationinsights-web, azure-storage-spring-boot-starter, azure-webapp-maven-plugin, commons-io, docker-maven-plugin, jackson-databind, json, junit, maven-dependency-plugin, mockito-core, movie-db-java-on-azure, newrelic-java, spring-boot-devtools, spring-boot-maven-plugin, spring-boot-starter-cache, spring-boot-starter-data-redis, spring-boot-starter-security, spring-boot-starter-thymeleaf, spring-boot-starter-web
- deployment/jenkins/docker-master/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 35
- Forks at capture: 48
- Last updated: 2026-10-03T21:08:16Z
- Last pushed: 2023-12-17T15:43:10Z
- Topics: azure, azure-cli, azure-container-registry, azure-container-service, azure-functions, azure-redis-cache, azure-storage, azure-traffic-manager, java, jenkins, jenkins-pipeline, kubernetes, mysql, spring-boot, spring-data

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/movie-db-java-on-azure)
- [README](https://github.com/microsoft/movie-db-java-on-azure/blob/master/README.md)
- [Issues](https://github.com/microsoft/movie-db-java-on-azure/issues)
- [Releases](https://github.com/microsoft/movie-db-java-on-azure/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
