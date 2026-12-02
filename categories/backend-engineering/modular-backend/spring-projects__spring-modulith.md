---
repository: spring-projects/spring-modulith
url: https://github.com/spring-projects/spring-modulith
category: backend-engineering
subcategory: modular-backend
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P3 / T2 / E1 / Production-oriented.
---

# spring-projects/spring-modulith

**GitHub:** [https://github.com/spring-projects/spring-modulith](https://github.com/spring-projects/spring-modulith)  
**Category:** backend-engineering / modular-backend  
**Source-report category:** 8. Backend Engineering  
**Stars in report (2026-12-02):** 1,200  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Enables Java/Spring Boot teams to structure single- deployment modular monoliths with enforced package-level module boundaries, zero dependency cycles, transactional event publication (outbox pattern), isolated module integration tests, and auto-generated architecture diagrams.

## Why it is useful

Prevents premature microservices sprawl—a common solo and small- team engineering trap—while keeping clean extraction seams if a module later becomes an independent service.

## Core features

ApplicationModules.of(App.class).verify() structural and cycle verification; @NamedInterface explicit API exposure; @ApplicationModuleListener async transactional events backed by JDBC/JPA/MongoDB/JobRunr/Namastack event registries; @ApplicationModuleTests isolated slice testing; Documenter PlantUML/C4/Canvas generation; native IDE/VS Code Spring Tools validation + AI- assistant module-structure export; Micrometer observability.

## Technology stack

Java 17+, Spring Boot, Maven BOM (spring-modulith-bom:2.2.0), Docker; deps.dev verified effective POM requirements for spring-modulith-observability- api:2.1.0 include org.jspecify:jspecify, io.micrometer:micrometer-core, spring- modulith-core, and optional spring-aop.

## Architecture

17 focused Maven submodules (core, api, events, runtime, observability, actuator, moments, docs, test, junit, apt, starters, bom) operating on compiled Spring Boot package metadata.

## Installation and quick start

Import org.springframework.modulith:spring-modulith- bom:2.2.0 in pom.xml, add spring-modulith-starter-core and spring-modulith-starter-test, organize business domains as direct sub-packages of the root @SpringBootApplication, and run ApplicationModules.of(...).verify() in JUnit.

## Practical use cases and integration

High-maintainability SaaS backends combining Spring Modulith + Spring AI + PostgreSQL/pgvector, ERP/e-commerce monoliths, and DDD reference architectures.

## Community and trend evidence

Steady Maven Central releases (2.1.0 Jun → 2.2.0 Nov 20, 2026); integrated into official Spring Tools IDE extensions; active GitHub ecosystem (spring-petclinic-modulith, domain-driven-kit).

## License and security

Apache-2.0 with official Spring SECURITY.md.

## Limitations and risks

Event-driven module decoupling is one-way (void), requiring shared API modules for synchronous request-reply; IDE validation requires compiled .class outputs; raw pom.xml blob unavailable on GitHub web page (verified via deps.dev effective POM).

## Engineering value score

9.05 / 10 (Usefulness: 9.2 | Popularity: P3 (C:7.6) | Trend: T2 (A:9.2) — U:9.2 P:9.2 I:8.8 Q:9.5 D:9.4 C:7.6 A:9.2 N:9.2 G:9.2 R:9.6).

## Evidence and audit status

Directly browsed GitHub repo, official Spring docs (2.2.0), Spring Tools wiki, and deps.dev Maven effective POM (github.com/spring- projects/spring-modulith, deps.dev). README, modules, and Maven POM requirements verified; runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
