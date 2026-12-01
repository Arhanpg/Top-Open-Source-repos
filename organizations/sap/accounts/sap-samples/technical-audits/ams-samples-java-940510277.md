# SAP-samples/ams-samples-java

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/ams-samples-java
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T08:52:14+00:00

## Project purpose

This repository brings together several sample applications that demonstrate how to integrate the **SAP Authorization Management Service (AMS)** into various Java frameworks. Each sample showcases different architectures and scenarios for authentication and authorization using AMS and the SAP Identity Authentication Service (IAS).

## Why this project is used

These sample applications show how to build applications on SAP BTP with the SCI Authorization Management Service in Java. The repository contains sample applications with and without the CAP framework

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, CAP CDS, JavaScript, HTML, Dockerfile, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @sap/ams, @sap/cds, @sap/cds-dk, ams-bom, ams-cap-bookshop, ams-cap-bookshop-parent, ams-core, ams-javalin-shopping, ams-spring-boot-shopping, ams-test, android-json, app-ztis-identity, assertj-core, audit-java-client-api, audit-java-client-impl, cds-adapter-odata-v4, cds-maven-plugin, cds-services-bom, cds-starter-cloudfoundry, cds-starter-spring-boot, commons-logging, connectivity-ztis, dcl-compiler-plugin, dcl-surefire-plugin, exec-maven-plugin, flatten-maven-plugin, formatter-maven-plugin, grpc-netty-linux, grpc-netty-macos, grpc-netty-macos-aarch64, h2, hamcrest-core, httpclient, impsort-maven-plugin, jackson-databind, jacoco-maven-plugin, jakarta-ams, jakarta.servlet-api, java-ams-test, java-bom, java-modules-bom, java-sap-service-operator, java-sap-vcap-services, java-security, java-spiffe-provider, javalin, javalin-testtools, junit-bom, junit-jupiter, junit-jupiter-params, logback-classic, logback-core, maven-compiler-plugin, maven-enforcer-plugin, maven-shade-plugin, maven-surefire-plugin, maven-war-plugin, micrometer-core, mockito-core, opencsv, parent, resourceserver-security-spring-boot-starter, sdk-bom, slf4j-simple, spring-boot-3-starter-ams-health, spring-boot-dependencies, spring-boot-devtools, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-ams, spring-boot-starter-ams-test, spring-boot-starter-cap-ams, spring-boot-starter-cap-ams-test, spring-boot-starter-parent, spring-boot-starter-security, spring-boot-starter-test, spring-boot-starter-web, spring-boot-starter-webflux, spring-boot-test-autoconfigure, spring-security-test, xs-env
- Build/package tools: npm-compatible manifest, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ams-cap-bookshop/srv/src/main/java/customer/ams_cap_bookshop/Application.java, ams-spring-boot-shopping/src/main/java/com/sap/cloud/security/ams/samples/Application.java, legacy-v3-samples/spring-security-ams/src/main/java/com/sap/cloud/security/samples/Application.java, ams-cap-bookshop/app/admin-books/webapp/Component.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/ams-samples-java/blob/main/README.md
- README SHA: 143dc64b84044261db53c4084c22ba06e97e7432
- Manifests: ams-cap-bookshop/package.json, ams-cap-bookshop/pom.xml, ams-javalin-shopping/pom.xml, ams-spring-boot-shopping/pom.xml, ams-cap-bookshop/srv/pom.xml, legacy-v3-samples/ams-ztis-sample/pom.xml
- Sampled source files: ams-cap-bookshop/srv/src/main/java/customer/ams_cap_bookshop/Application.java, ams-spring-boot-shopping/src/main/java/com/sap/cloud/security/ams/samples/Application.java, legacy-v3-samples/spring-security-ams/src/main/java/com/sap/cloud/security/samples/Application.java, ams-cap-bookshop/app/admin-books/webapp/Component.js
- Git tree state: captured
- Evidence fingerprint: 7ca648e31c1794485a0f917b9e444e711f97fdf41b4914f4bdb9e43745ae635e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
