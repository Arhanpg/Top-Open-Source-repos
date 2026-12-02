---
repository: spring-projects/spring-ai
url: https://github.com/spring-projects/spring-ai
category: backend-engineering
subcategory: java-ai-frameworks
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P3 / T1 / E1 / Production-oriented.
---

# spring-projects/spring-ai

**GitHub:** [https://github.com/spring-projects/spring-ai](https://github.com/spring-projects/spring-ai)  
**Category:** backend-engineering / java-ai-frameworks  
**Source-report category:** 8. Backend Engineering  
**Stars in report (2026-12-02):** 9,700  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Brings idiomatic Spring Boot abstractions—auto- configuration, BOM dependency management, fluent ChatClient, Advisor chains, and vector-store starters—to enterprise Java AI engineering without forcing JVM teams into Python sidecars.

## Why it is useful

Core bridge for Java/Kotlin backend engineers integrating LLMs, RAG, structured outputs, and Model Context Protocol (MCP) servers natively inside Spring Boot 3.5 and 4.x microservices.

## Core features

Portable APIs across Chat, Embeddings, Image, TTS, Audio Transcription, Moderation, and Decision models (Anthropic, OpenAI, Bedrock, Google, Ollama, Mistral, DeepSeek); Advisor API for modular RAG, guardrails, and semantic caching; append-only Session API with compaction and JDBC/Redis/Cassandra/Mongo/Neo4j memory; first-class MCP Java Annotations & Boot Starters (modern STDIO + legacy); Docker Compose & Testcontainers modules.

## Technology stack

Java/Spring Boot (2.1.x→Boot 4.2.x, 2.0.x→Boot 4.1.x, 1.1.x→Boot 3.5.x), Maven (spring-ai-bom, ./mvnw); deps.dev verified direct dependencies of spring-ai-client-chat:1.1.8 include spring-context 6.2.19, reactor-core 3.7.19, mcp- json-jackson2 0.18.3, jtokkit 1.1.0, jsonschema-generator 4.38.0, and swagger- annotations-jakarta.

## Architecture

Multi-module Maven suite (spring-ai-client-chat, spring-ai-model, spring-ai- rag, spring-ai-vector-store, spring-ai-session, mcp, advisors, starters) decoupling model providers from enterprise business beans.

## Installation and quick start

Generate starter project via start.spring.io adding spring-ai- bom and chosen provider/vector-store starter, inject ChatClient.Builder, and invoke .prompt().user(msg).call().content().

## Practical use cases and integration

Enterprise Java RAG APIs backed by pgvector/Qdrant, Spring-exposed MCP servers, and pairing with spring-modulith and spring-ai-community/spring-ai-agent-utils.

## Community and trend evidence

Reached 1.0 GA May 2025, 2.0.0 Jun 2026, 2.1.0 Nov 19, 2026 (deps.dev); active community org (springaicommunity.mintlify.app) shipping Tool Search Tool (80–90% token savings reported), MCP Security, and Agent Utils.

## License and security

Apache-2.0 with official Spring SECURITY.md policy; companion MCP Security module covers protocol auth.

## Limitations and risks

Rapid major-version cadence across 1.1.x / 2.0.x / 2.1.x requires strict Spring Boot matrix alignment; raw root pom.xml blob unavailable on GitHub web page (direct dependencies verified via deps.dev Maven graph).

## Engineering value score

9.19 / 10 (Usefulness: 9.4 | Popularity: P3 (C:9.0) | Trend: T1 (A:9.8) — U:9.4 P:9.5 I:8.6 Q:9.3 D:9.2 C:9.0 A:9.8 N:8.5 G:9.6 R:8.8).

## Evidence and audit status

Directly browsed GitHub repo, deps.dev Maven direct dependency graph, and Spring AI Community docs (github.com/spring-projects/spring-ai, deps.dev). README, modules, and Maven direct deps verified; runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
