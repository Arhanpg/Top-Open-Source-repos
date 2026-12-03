---
repository: spring-projects/spring-ai-examples
url: https://github.com/spring-projects/spring-ai-examples
category: backend-engineering
subcategory: java-ai-examples
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_source_verified
audit_date: 2026-12-03
verification_scope: GitHub root file inventory and Maven aggregator POM inspected; root README and LICENSE not present in inspected listing
---

# spring-projects/spring-ai-examples

**GitHub:** [https://github.com/spring-projects/spring-ai-examples](https://github.com/spring-projects/spring-ai-examples)  
**Category:** Backend engineering / official Spring AI sample projects  
**Default branch:** `main`  
**Audit status:** Source/manifest-backed static review. The inspected root listing contains no `README.md`/ `README.adoc` or root LICENSE; this dossier therefore describes only what the Maven aggregator and source tree establish.

## Technology stack

- **Language/build:** Java and Maven multi-module aggregator.
- **Root coordinates:** `com.example.spring.ai:spring-ai-examples-parent:0.0.1-SNAPSHOT`.
- **Project structure:** Root `pom.xml` lists modules for agents, agentic patterns, MCP, model examples, prompt engineering, advisors and miscellaneous demos.
- **MCP areas:** Client/server examples, filesystem, web search, weather, sampling, annotations, modern migration paths and dynamic tool updates.
- **Other sample areas:** Chat model hello world, Kotlin examples, prompt patterns, advisors, Java function callbacks and agent reflection.
- **License:** No root LICENSE file was present in the inspected root listing; reuse permissions were not established by the reviewed files.

## Core features

- Organizes multiple Spring AI example modules under one Maven parent.
- Includes agent and agentic-pattern examples.
- Includes a broad Model Context Protocol set covering clients, servers, tools, sampling, annotations and migration patterns.
- Includes prompt-engineering, advisor, model, integration-testing and miscellaneous example modules.
- Maven profiles activate selected modules when running on Java 21+ or Java 25+, according to comments in the root POM.

## Why and how it is useful

This repository is useful as a source-level catalogue of Spring-maintained sample modules, especially for developers exploring Spring AI agentic workflows and MCP. The Maven parent helps identify the example modules and optional Java-version-specific projects, even though the repository's current root listing does not expose a README file.

## Evidence and verification status

- [Root Maven aggregator POM](https://github.com/spring-projects/spring-ai-examples/blob/main/pom.xml)
- [Repository root file inventory](https://github.com/spring-projects/spring-ai-examples/tree/main)
- Verified: Maven parent coordinates, module declarations, MCP example groups and Java-version activation comments.
- **Documentation caveat:** No root README was found in the current root listing. The module names establish the scope but do not provide complete usage instructions; inspect the selected module's own files.
- **License caveat:** No root LICENSE file was found in the inspected root listing. Confirm license status before copying or redistributing module content.
- Not verified: module-specific dependency versions, test/build success, example behavior or support status of each module.
