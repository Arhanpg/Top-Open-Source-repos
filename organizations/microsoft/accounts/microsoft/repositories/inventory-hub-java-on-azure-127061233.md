# microsoft/inventory-hub-java-on-azure

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/inventory-hub-java-on-azure](https://github.com/microsoft/inventory-hub-java-on-azure)
- Default branch: master
- README: [Open upstream README](https://github.com/microsoft/inventory-hub-java-on-azure/blob/master/README.md)
- README blob SHA: 7783b1f6f8b45c0aa1ffa03fb61fd40c1181a328
- README bytes captured: 5347
- README truncated at capture limit: False
- Repository ID: 127061233
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample Inventory Hub App using Serverless and Event-driven Java - on Azure with Spring Boot, Tomcat, Functions, Event Hub and Cosmos DB

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T11:34:23+00:00

### Short excerpt (up to 300 words)

> In the following sections, In order to create

### README headings

- Inventory Hub App using Java on Azure #
- Requirements ##
- Overview ##
- Create and Deploy the Inventory Hub ##
- Create the initial build ###
- Deploy Inventory Processor
- Deploy Inventory Dashboard Web App
- Deploy POI and POS Terminals as Azure Function Apps
- Open the Inventory Hub Web App
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> In the following sections,

### Technology and requirements: Requirements

> In order to create

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 66,500 |
| Shell | 22,976 |
| HTML | 8,892 |
| JavaScript | 6,562 |
| CSS | 271 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- dashboard-web-app/pom.xml (capture: captured) — dependency clues: azure-active-directory-b2c-spring-boot-starter, azure-cosmosdb-spring-boot-starter, azure-eventhubs, azure-eventhubs-eph, azure-spring-boot-bom, azure-spring-boot-metrics-starter, azure-webapp-maven-plugin, bootstrap, inventory-hub, jackson-mapper-asl, jquery, sockjs-client, spring-boot-maven-plugin, spring-boot-starter-parent, spring-boot-starter-security, spring-boot-starter-test, spring-boot-starter-web, spring-boot-starter-websocket, spring-cloud-dependencies, spring-cloud-stream
- function-apps/Append-Transaction/pom.xml (capture: captured) — dependency clues: azure-eventhubs, azure-functions-java-library, azure-functions-maven-plugin, exec-maven-plugin, gson, inventory-processor, json, junit, maven-dependency-plugin, maven-jar-plugin, maven-resources-plugin, mockito-core, spring-cloud-function-adapter-azure
- function-apps/Notify-Inventory/pom.xml (capture: captured) — dependency clues: azure-eventhubs, azure-functions-java-library, azure-functions-maven-plugin, exec-maven-plugin, gson, inventory-processor, json, junit, maven-clean-plugin, maven-dependency-plugin, maven-resources-plugin, mockito-core
- function-apps/Point-Of-Transaction/pom.xml (capture: captured) — dependency clues: azure-functions-java-library, azure-functions-maven-plugin, exec-maven-plugin, gson, inventory-processor, json, junit, maven-dependency-plugin, maven-resources-plugin, mockito-core
- function-apps/Update-Product-Inventory/pom.xml (capture: captured) — dependency clues: azure-documentdb, azure-eventhubs, azure-functions-java-library, azure-functions-maven-plugin, exec-maven-plugin, gson, inventory-processor, json, junit, maven-dependency-plugin, maven-resources-plugin, mockito-core

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 26
- Forks at capture: 30
- Last updated: 2026-10-03T21:11:53Z
- Last pushed: 2023-04-14T17:39:39Z
- Topics: azure, cosmosdb, event-hubs, functions, java, spring-boot, tomcat

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/inventory-hub-java-on-azure)
- [README](https://github.com/microsoft/inventory-hub-java-on-azure/blob/master/README.md)
- [Issues](https://github.com/microsoft/inventory-hub-java-on-azure/issues)
- [Releases](https://github.com/microsoft/inventory-hub-java-on-azure/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
