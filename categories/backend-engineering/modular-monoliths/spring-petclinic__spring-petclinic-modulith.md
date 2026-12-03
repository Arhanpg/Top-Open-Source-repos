---
repository: spring-petclinic/spring-petclinic-modulith
url: https://github.com/spring-petclinic/spring-petclinic-modulith
category: backend-engineering
subcategory: modular-monoliths
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Maven POM, Gradle build and Apache-2.0 LICENSE.txt inspected
---

# spring-petclinic/spring-petclinic-modulith

**GitHub:** [https://github.com/spring-petclinic/spring-petclinic-modulith](https://github.com/spring-petclinic/spring-petclinic-modulith)  
**Category:** Backend engineering / Spring Modulith sample application  
**Default branch:** `main`  
**Audit status:** Manual static review of the modular application boundaries, event-driven communication, build metadata and license. No application build or Spring Modulith integration test was run.

## Technology stack

- **Language/runtime:** Java 17.
- **Framework/build:** Spring Boot 4.0.1; Maven POM and Gradle build are both present.
- **Modularity:** Spring Modulith 2.0.5 with explicit application modules and module verification/documentation features.
- **Persistence/web:** Spring Data JPA, Thymeleaf, Spring MVC, validation, JDBC event publication registry and H2/MySQL/PostgreSQL drivers.
- **Operations/testing:** Actuator, Caffeine cache, Testcontainers, Spring Modulith tests and document generation.
- **License:** Apache-2.0.

## Core features

- Fork of the Spring PetClinic sample application demonstrating a modular-monolith structure.
- Separates the application into `owner`, `vet` and `system` modules.
- Modules expose public APIs and keep internal services/controllers/entities/persistence packages private.
- Cross-module interactions use application events instead of direct cross-module Spring bean injection.
- Demonstrates the Event Publication Registry for at-least-once delivery, Spring Modulith Moments for time-based events, isolated module integration tests and C4/AsciiDoc documentation.
- Includes Actuator exposure for module inspection and operational metadata as documented in the README.

## Why and how it is useful

This repository is useful as a concrete Spring Modulith example for teams considering a modular monolith. It demonstrates how to define module boundaries, publish events between modules and test modules in isolation while retaining a single deployable Spring Boot application.

## Evidence and verification status

- [Upstream README](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/main/README.md)
- [Maven POM](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/main/pom.xml)
- [Gradle build](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/main/build.gradle)
- [LICENSE.txt](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/main/LICENSE.txt)
- Verified: three-module topology, event-based module communication, Spring Modulith patterns, Java/Boot/Modulith versions and Apache-2.0 license.
- **Build caveat:** Both Maven and Gradle build files exist. Use the matching wrapper and keep their Spring Boot/Spring Modulith versions aligned when modifying the project.
- **Architecture caveat:** The README describes an example design. It does not establish that event-only inter-module communication or the three-module split is appropriate for every domain.
- Not verified: build/test success, event delivery/retry behavior, database migrations, performance or production readiness.
