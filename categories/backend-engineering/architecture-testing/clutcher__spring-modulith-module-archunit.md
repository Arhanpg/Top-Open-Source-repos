---
repository: clutcher/spring-modulith-module-archunit
url: https://github.com/clutcher/spring-modulith-module-archunit
category: backend-engineering
subcategory: architecture-testing
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Gradle build and MIT LICENSE inspected
---

# clutcher/spring-modulith-module-archunit

**GitHub:** [https://github.com/clutcher/spring-modulith-module-archunit](https://github.com/clutcher/spring-modulith-module-archunit)  
**Category:** Backend engineering / modular architecture testing  
**Default branch:** `main`  
**Audit status:** Manual static review of the ArchUnit rule library, Spring Modulith integration, Gradle build and license. No architecture rule suite was executed against a consuming application.

## Technology stack

- **Language/runtime:** Java 17+.
- **Build:** Gradle Kotlin DSL with separate library and Spring Boot starter modules.
- **Architecture/testing:** ArchUnit rules integrated with Spring Modulith module verification.
- **Versions in inspected root build:** Project version 2.1.0, Spring Modulith 2.2.0, Spring Boot 4.2.0 and ArchUnit 1.5.1.
- **Publishing:** Maven Central/Sonatype release setup with JReleaser and PGP signing.
- **License:** MIT.

## Core features

- Provides predefined ArchUnit rules for hexagonal architecture within Spring Modulith modules.
- Checks package/layer boundaries, ports, adapters and service dependencies inside each module.
- Includes configurable groups of default architecture rules, with options to toggle individual rules.
- Offers a core rule library and a Spring Boot starter that preconfigures rules for test-time architecture verification.
- README describes use alongside Spring Modulith's own cross-module dependency verification.

## Why and how it is useful

This project is useful for Java/Spring teams building modular monoliths that want to enforce internal module structure, not just verify dependencies between modules. It can catch violations where application/domain code reaches into persistence or adapter packages instead of using declared ports and boundaries.

## Evidence and verification status

- [Upstream README](https://github.com/clutcher/spring-modulith-module-archunit/blob/main/README.md)
- [Root Gradle build](https://github.com/clutcher/spring-modulith-module-archunit/blob/main/build.gradle.kts)
- [LICENSE](https://github.com/clutcher/spring-modulith-module-archunit/blob/main/LICENSE)
- Verified: two-module structure, rule groups, Java 17 toolchain, declared Spring/ArchUnit versions, publishing configuration and MIT license.
- **Compatibility caveat:** README says Java 17+ and Spring Boot 4+. Use the version-specific setup instructions and align the Spring Modulith, Spring Boot and ArchUnit versions rather than assuming compatibility with Boot 3 projects.
- **Testing caveat:** The library can only enforce the architecture rules it is configured to apply. Teams should review the defaults and add project-specific rules for their own package/module conventions.
- Not verified: rule coverage, false-positive rate, generated architecture reports, Maven Central publication or compatibility with an actual production codebase.
