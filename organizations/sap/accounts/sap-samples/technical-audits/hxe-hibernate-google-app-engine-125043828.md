# SAP-samples/hxe-hibernate-google-app-engine

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/hxe-hibernate-google-app-engine
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:54:41+00:00

## Project purpose

This project is a demo application illustrating how to build Java applications with Spring and Hibernate on SAP HANA. It can serve as a starting point for developing other Java applications or simply provide insights on how to set up an application and how to run queries against the database.

## Why this project is used

A sample application with the Hibernate framework interacting with a SAP HANA database instance on-premise and in the cloud.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: URI.js, appengine-maven-plugin, bootstrap, flyway-core, google-cloud-translate, guava, hibernate-sample, hibernate-spatial, javax.servlet-api, jquery, jul-to-slf4j, maven-compiler-plugin, maven-war-plugin, ngdbc, spin-js, spring-boot-devtools, spring-boot-maven-plugin, spring-boot-starter-data-jpa, spring-boot-starter-parent, spring-boot-starter-thymeleaf, spring-boot-starter-tomcat, spring-boot-starter-web, spring-data-releasetrain, spring-framework-bom, webjars-locator
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/sap/hana/hibernate/sample/app/Application.java, src/main/java/com/sap/hana/hibernate/sample/app/CustomDataTypesRegistration.java, src/main/java/com/sap/hana/hibernate/sample/app/DatabaseInitializer.java, src/main/java/com/sap/hana/hibernate/sample/app/ServletInitializer.java

## Setup and usage

- Installation: > NOTE: all relative paths are relative to the project root directory. All commands are expected to be run from the project root directory.

## Limitations and caveats

- Deploy the application to the Google Cloud Platform: Deploying the application to the cloud can be done using the configured Google App Engine Maven Plugin.
- Deploy the application to the Google Cloud Platform: Before the application can be deployed to the cloud you must create a GCP project and add it's ID to the Maven build descriptor. To do this, edit the file pom.xml and replace the value of the property google.project.id with your actual project ID.
- Deploy the application to the Google Cloud Platform: REPLACE_WITH_YOUR_PROJECT_ID
- Deploy the application to the Google Cloud Platform: After that you can deploy the application to the cloud by running the following Maven command:
- Deploy the application to the Google Cloud Platform: > mvn appengine:update
- Deploy the application to the Google Cloud Platform: Once the application has been deployed you can access it by navigating to http:// .appspot.com in a web browser.
- Limitations: There are currently no limitations
- Known Issues: There are currently no known issues

## Evidence and provenance

- README: https://github.com/SAP-samples/hxe-hibernate-google-app-engine/blob/main/README.md
- README SHA: 84e9f0edc4268bec972a56276562d8e0d1bece4a
- Manifests: pom.xml
- Sampled source files: src/main/java/com/sap/hana/hibernate/sample/app/Application.java, src/main/java/com/sap/hana/hibernate/sample/app/CustomDataTypesRegistration.java, src/main/java/com/sap/hana/hibernate/sample/app/DatabaseInitializer.java, src/main/java/com/sap/hana/hibernate/sample/app/ServletInitializer.java
- Git tree state: captured
- Evidence fingerprint: 9ed5d3da22ea98277c43f36a4559559644ff5ce05fecb765a1b29c7919821bd1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
