# SAP/olingo-jpa-processor-v4

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/olingo-jpa-processor-v4
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:34:28+00:00

## Project purpose

The JPA Processor shall fill the gap between Olingo V4 and the database, if JPA is used for object-relational mapping. If you want to be updated about Olingo changes subscribe to Olingo's user mailing list.

## Why this project is used

The JPA Processor fills the gap between Olingo V4 and the database, by providing a mapping between JPA metadata and OData metadata, generating queries and supporting the entity manipulations.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, D
- Frameworks/libraries: Unknown / not established
- Dependency names: archetype-packaging, archunit-junit5, cf-java-logging-support-log4j2, commons-lang3, coveralls-maven-plugin, derby, derbytools, duplicate-finder-maven-plugin, flyway-core, flyway-database-derby, flyway-database-hsqldb, h2, hibernate-entitymanager, hsqldb, jackson-bom, jacoco-maven-plugin, jakarta.persistence-api, jakarta.servlet-api, jakarta.transaction-api, jsr305, junit-jupiter, junit-platform-launcher, maven-archetype-plugin, maven-compiler-plugin, maven-surefire-plugin, mockito-core, netty-codec-http, odata-commons-api, odata-jpa, odata-jpa-annotation, odata-jpa-archetype, odata-jpa-archetype-spring, odata-jpa-coverage, odata-jpa-metadata, odata-jpa-odata-vocabularies, odata-jpa-processor, odata-jpa-processor-cb, odata-jpa-processor-ext, odata-jpa-processor-parallel, odata-jpa-spring-support, odata-jpa-test, odata-jpa-vocabularies, odata-server-api, odata-server-core, openjpa-all, org.eclipse.persistence.jpa, pitest-junit5-plugin, pitest-maven, reflections8, slf4j-api, slf4j-simple, sonar-maven-plugin, spring-jcl, versions-maven-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: jpa-archetype/odata-jpa-archetype-spring/src/main/resources/archetype-resources/src/main/java/config/EclipseLinkJpaConfiguration.java, jpa-archetype/odata-jpa-archetype-spring/src/main/resources/archetype-resources/src/main/java/config/ProcessorConfiguration.java, jpa-archetype/odata-jpa-archetype-spring/src/main/resources/archetype-resources/src/main/java/controller/ODataController.java, jpa-archetype/odata-jpa-archetype-spring/src/main/resources/archetype-resources/src/main/java/model/EntityTemplate.java

## Setup and usage

- Download and Installation: The JPA Processor is a collection of Maven projects. To use it you need to
- Download and Installation: clone the repository, import the projects and declare a dependency to either the metadata generation only:
- Download and Installation: Or to the complete processor:

## Limitations and caveats

- Limitations: The core of this project became stable. Some of the addons are still in the state of incubation, so some incompatible changes my come up. Nevertheless feel free to use the JPA processor and the addons where ever it helps.

## Evidence and provenance

- README: https://github.com/SAP/olingo-jpa-processor-v4/blob/main/README.md
- README SHA: 8fcf18850512b9271b98917e513066278b1bae86
- Manifests: jpa-archetype/pom.xml, jpa/pom.xml, jpa-archetype/odata-jpa-archetype-spring/pom.xml, jpa/odata-jpa-annotation/pom.xml, jpa/odata-jpa-coverage/pom.xml, jpa/odata-jpa-metadata/pom.xml
- Sampled source files: jpa-archetype/odata-jpa-archetype-spring/src/main/resources/archetype-resources/src/main/java/config/EclipseLinkJpaConfiguration.java, jpa-archetype/odata-jpa-archetype-spring/src/main/resources/archetype-resources/src/main/java/config/ProcessorConfiguration.java, jpa-archetype/odata-jpa-archetype-spring/src/main/resources/archetype-resources/src/main/java/controller/ODataController.java, jpa-archetype/odata-jpa-archetype-spring/src/main/resources/archetype-resources/src/main/java/model/EntityTemplate.java
- Git tree state: captured
- Evidence fingerprint: 5d9537b1f2a65192a060106d49d96abb2822dcc2d393c845fd77c42d653aa528

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
