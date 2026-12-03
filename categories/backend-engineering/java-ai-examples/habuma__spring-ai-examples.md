---
repository: habuma/spring-ai-examples
url: https://github.com/habuma/spring-ai-examples
category: backend-engineering
subcategory: java-ai-examples
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, build-all.sh and representative Maven/Gradle module manifests inspected
---

# habuma/spring-ai-examples

**GitHub:** [https://github.com/habuma/spring-ai-examples](https://github.com/habuma/spring-ai-examples)  
**Category:** Backend engineering / Spring AI Java examples  
**Default branch:** `main`  
**Audit status:** Manual static review of the example catalogue, root test script and representative module build files. No example was compiled, run or connected to a model provider.

## Technology stack

- **Language/framework:** Java and Spring Boot with Spring AI.
- **Build systems:** A collection of independent Maven and Gradle projects; root `build-all.sh` invokes the relevant wrapper in selected subdirectories.
- **Version snapshot:** Representative Maven examples declare Spring Boot 3.5.7, Spring AI 1.1.0 and Java 25; the Gradle MCP client example declares Boot 3.5.7, Spring AI 1.0.3 and Java 25.
- **Example integrations:** OpenAI model starter, vector stores, document readers, MCP clients/servers, multimodal audio/image use cases and other Spring AI tools.
- **License:** No root LICENSE file was present in the inspected top-level listing; reuse terms were not established by the reviewed files.

## Core features

- Collects independent Spring AI sample projects rather than one unified application.
- Topics include RAG/chat, vector-store loading, SQL, summarization, image generation, multimodal audio, Kotlin examples, MCP clients/servers, A2A, tools, skills and interactive user questions.
- Includes a root shell script that runs tests in several project directories using Maven or Gradle wrappers.
- README recommends cloning the collection or using Spring CLI to select individual projects.

## Why and how it is useful

This repository is useful as a practical example library for Java developers learning Spring AI. Developers can inspect individual projects for RAG, model integrations, tools, MCP and multimodal patterns, then adapt the smallest relevant example into their own Spring Boot application.

## Evidence and verification status

- [Upstream README](https://github.com/habuma/spring-ai-examples/blob/main/README.md)
- [Root build-all.sh](https://github.com/habuma/spring-ai-examples/blob/main/build-all.sh)
- [Representative RAG Maven project](https://github.com/habuma/spring-ai-examples/blob/main/spring-ai-rag-example/pom.xml)
- [Representative MCP client Gradle project](https://github.com/habuma/spring-ai-examples/blob/main/spring-ai-mcp-client/build.gradle)
- Verified: collection purpose, project directories, Maven/Gradle mix, sample-version declarations and test-script structure.
- **Version caveat:** Individual examples use different Spring Boot/Spring AI versions (for example 1.0.3 and 1.1.0 for Spring AI in the inspected modules). Do not assume all examples share one dependency baseline.
- **License caveat:** No root LICENSE was found in the inspected listing. Check the applicable module and third-party license terms before redistributing or incorporating example code.
- **Test caveat:** The root script is a proposed test sequence. It was not executed in this audit; passing commands in the script do not constitute an independently verified build.
