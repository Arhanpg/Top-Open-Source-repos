# SAP-samples/cloud-cap-samples-java

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/cloud-cap-samples-java
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:59:56+00:00

## Project purpose

Welcome to the bookshop-java project. It demonstrates how to build business applications using the CAP Java SDK providing a book shop web application as an example. The application in this project enables browsing books, managing books, and managing orders.

## Why this project is used

A sample application that demonstrates the features of the Java SDK for the SAP Cloud Application Programming Model.

## Core features

- Application configuration for Spring and CDS using application.yaml: Application configuration for Spring and CDS using application.yaml
  - Evidence: README.md#Demonstrated Features
- Mocking users for local development: Mocking users for local development
  - Evidence: README.md#Demonstrated Features
- Authentication & Authorization (including user-specific restrictions with @restrict in the Admin Service): Authentication & Authorization (including user-specific restrictions with @restrict in the Admin Service)
  - Evidence: README.md#Demonstrated Features
- Cloud Foundry Deployment using MTA with XSUAA Service Bindings: Cloud Foundry Deployment using MTA with XSUAA Service Bindings
  - Evidence: README.md#Demonstrated Features
- Application Router configuration including authentication via the XSUAA Service. See package.json, xs-app.json and xs-security.json: Application Router configuration including authentication via the XSUAA Service. See package.json, xs-app.json and xs-security.json
  - Evidence: README.md#Demonstrated Features
- Multitenancy configuration via mta-multi-tenant.yaml, .cdsrc.json, sidecar module: Multitenancy configuration via mta-multi-tenant.yaml, .cdsrc.json, sidecar module
  - Evidence: README.md#Demonstrated Features
- Feature toggles. In CF, features can be toggled by assigning the roles expert or premium-customer to the user.: Feature toggles. In CF, features can be toggled by assigning the roles expert or premium-customer to the user.
  - Evidence: README.md#Demonstrated Features
- Messaging configuration and handlers with local messaging and message brokers.: Messaging configuration and handlers with local messaging and message brokers.
  - Evidence: README.md#Demonstrated Features
- Consumption of Remote services in [srv/external.cds] and [srv/notes-mashup.cds]: Consumption of Remote services in [srv/external.cds] and [srv/notes-mashup.cds]
  - Evidence: README.md#Demonstrated Features
- CDS Query Language with a Static CDS Model in the Admin Service: CDS Query Language with a Static CDS Model in the Admin Service
  - Evidence: README.md#Demonstrated Features
- Use of Aspects in the Model Definition such as the managed or cuid Aspect in Books: Use of Aspects in the Model Definition such as the managed or cuid Aspect in Books
  - Evidence: README.md#Demonstrated Features
- Input validation using model annotation @assert.format: Input validation using model annotation @assert.format
  - Evidence: README.md#Demonstrated Features
- Data Localization for Books: Data Localization for Books
  - Evidence: README.md#Demonstrated Features
- Use of Media Data in Books and AdminService: Use of Media Data in Books and AdminService
  - Evidence: README.md#Demonstrated Features
- Custom event handlers such as the Custom business logic for the Admin Service: Custom event handlers such as the Custom business logic for the Admin Service
  - Evidence: README.md#Demonstrated Features

## Technology stack

- Languages: Java, CAP CDS, HTML, JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @sap/approuter, @sap/cds-dk, @sap/cds-mtxs, @sap/hdi-deploy, bookshop, bookshop-integration-tests, bookshop-parent, cds-adapter-odata-v4, cds-feature-attachments, cds-feature-change-tracking, cds-feature-enterprise-messaging, cds-feature-remote-odata, cds-maven-plugin, cds-services-bom, cds-starter-cloudfoundry, cds-starter-k8s, cds-starter-spring-boot, cf-java-logging-support-logback, cf-java-logging-support-servlet, connectivity-apache-httpclient4, exec-maven-plugin, flatten-maven-plugin, h2, hdb, java-bom, logback-classic, maven-compiler-plugin, maven-enforcer-plugin, maven-failsafe-plugin, maven-surefire-plugin, native-maven-plugin, resilience, sdk-core, sdk-modules-bom, spotless-maven-plugin, spring-boot-devtools, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-parent, spring-boot-starter-security, spring-boot-starter-security-oauth2-resource-server, spring-boot-starter-security-test, spring-boot-starter-test, spring-boot-starter-webclient, spring-boot-starter-webmvc-test, spring-boot-webtestclient, sqlite-jdbc
- Build/package tools: npm-compatible manifest, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/vue/app.js, srv/src/main/java/my/bookshop/Application.java, app/addresses/webapp/Component.js, app/admin/webapp/Component.js

## Setup and usage

- Getting Started: The following sections describe how to set up, build, and run the project.

## Limitations and caveats

- Deploy to SAP Business Technology Platform, Cloud Foundry: CAP Java applications can be deployed to the SAP Business Technology Platform either in single tenant or in multitenancy mode. See Multitenancy in CAP Java for more information.
- Deploy to SAP Business Technology Platform, Cloud Foundry: - Install the Cloud MTA Build Tool: npm install -g mbt.
- Deploy to SAP Business Technology Platform, Cloud Foundry: - Install the Cloud Foundry Command Line Interface.
- Deploy to SAP Business Technology Platform, Cloud Foundry: - Get an SAP Business Technology Platform account to deploy the services and applications.
- Deploy to SAP Business Technology Platform, Cloud Foundry: - Create a SAP HANA Cloud Instance in your SAP Business Technology Platform space.
- Deploy to SAP Business Technology Platform, Cloud Foundry: - Ensure you have an entitlement for SAP HANA Schemas & HDI Containers with plan hdi-shared in the same space.
- Deploy to SAP Business Technology Platform, Cloud Foundry: - Ensure you have provided an API Key for the sandbox environment as described in the previous section.
- Deploy to SAP Business Technology Platform, Cloud Foundry: > Please note that some IDEs may interfere with their autobuild during the MTA build and thus lead to corrupt MTA build results. Therefore, please ensure that no IDEs are running in parallel with your MTA build.

## Evidence and provenance

- README: https://github.com/SAP-samples/cloud-cap-samples-java/blob/main/README.md
- README SHA: 3ff8f8b94d15dcb078c5e03c9314365ecd92fbc7
- Manifests: package.json, pom.xml, app/package.json, db/package.json, integration-tests/pom.xml, srv/pom.xml
- Sampled source files: app/vue/app.js, srv/src/main/java/my/bookshop/Application.java, app/addresses/webapp/Component.js, app/admin/webapp/Component.js
- Git tree state: captured
- Evidence fingerprint: ec63a5ab66d5361d3cf923c2e1c42c6aaa92a0f345d0e5b30fb54e56ab16cc74

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
