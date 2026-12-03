---
repository: poppycoderr/domain-driven-kit
url: https://github.com/poppycoderr/domain-driven-kit
category: backend-engineering
subcategory: domain-driven-design
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Maven parent POM, module layout and Apache-2.0 LICENSE inspected
---

# poppycoderr/domain-driven-kit

**GitHub:** [https://github.com/poppycoderr/domain-driven-kit](https://github.com/poppycoderr/domain-driven-kit)  
**Category:** Backend engineering / Domain-Driven Design toolkit  
**Default branch:** `main`  
**Audit status:** Manual static review of the DDD building blocks, starter modules, project-generation/architecture validation claims, Maven build and license. No generated project or integration test was run.

## Technology stack

- **Language/runtime:** Java 21 and Java 25 are listed by the README; parent POM declares Java 21.
- **Framework:** Spring Boot 4.1.2 in the inspected Maven parent.
- **Build:** Maven multi-module project; parent artifact `domain-driven-kit`, version 1.1.0-SNAPSHOT.
- **Core dependencies:** MyBatis-Plus, MapStruct, Caffeine, Redis, Spring Modulith, Spring AI and RocketMQ are versioned in the parent POM.
- **Architecture tooling:** ArchUnit, Checkstyle, JaCoCo, Error Prone and NullAway appear in the build configuration.
- **License:** Apache-2.0.

## Core features

- Provides DDD building blocks such as Identifier, ValueObject, Entity, AggregateRoot, domain events and specifications.
- Includes architecture rules for three- and four-layer projects and tests intended to keep domain code free of framework/persistence dependencies.
- Provides a MyBatis-Plus repository abstraction with optimistic-locking support.
- Includes Caffeine/Redis cache integration and fallback behavior described by the README.
- Organizes Spring Boot starters under a `ddk.*` namespace for web, persistence, Redis/cache, datasource, tracing, domain events, MCP and other capabilities.
- README describes generated agent instruction files (`AGENTS.md`, `CLAUDE.md`) and Claude Code Skills to help coding agents follow the architecture rules.
- Includes examples, archetypes, compatibility documentation and CI enforcement.

## Why and how it is useful

Domain Driven Kit is useful for Java/Spring teams that want reusable DDD building blocks and automated architectural guardrails in a modular backend. Its combination of Maven starters, domain abstractions and CI-enforced rules is intended to make boundaries visible to developers and code agents. Review its conventions against the application's domain model before adopting the generated architecture wholesale.

## Evidence and verification status

- [Upstream README](https://github.com/poppycoderr/domain-driven-kit/blob/main/README.md)
- [Maven parent POM](https://github.com/poppycoderr/domain-driven-kit/blob/main/pom.xml)
- [Module/source tree](https://github.com/poppycoderr/domain-driven-kit/tree/main)
- [LICENSE](https://github.com/poppycoderr/domain-driven-kit/blob/main/LICENSE)
- Verified: README technology claims, Java 21 parent-POM property, Spring Boot 4.1.2 parent, declared dependency versions, multi-module layout and Apache-2.0 license.
- **Version caveat:** README badges list Java 21/25 and Spring Boot 4.1; the inspected parent is 1.1.0-SNAPSHOT and uses Boot 4.1.2. Validate the release artifact and compatibility matrix before pinning it.
- **Adoption caveat:** The architecture and starter conventions reflect the project's chosen DDD style (including MyBatis-Plus). They are not universal DDD requirements and may not fit every persistence or domain model.
- Not verified: build, generated-project behavior, architecture test coverage, cache fallback semantics, starter interoperability or production stability.
