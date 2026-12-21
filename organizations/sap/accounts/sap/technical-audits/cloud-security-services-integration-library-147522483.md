# SAP/cloud-security-services-integration-library

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/cloud-security-services-integration-library
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T22:30:50+00:00

## Project purpose

This repository offers a comprehensive set of libraries designed to simplify the integration of SAP Business Technology Platform (SAP BTP) security services (XSUAA and Identity Services). Tailored to support Jakarta EE and Spring Boot applications running on Cloud Foundry or Kubernetes environments. The libraries focus on streamlining OAuth 2.0 access token validation for tokens issued by XSUAA and Identity Services. In addition, it offers a token-client library to easily fetch tokens without cumbersome setup for http requests. Finally, it offers testing utility that mocks Xsuaa and Identity service behaviour and makes it easy to write integration and unit tests.

## Why this project is used

Integration libraries and samples for authenticating users and clients bound to XSUAA authentication and authorization service or Identity authentication service.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, PowerShell, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: assertj-core, caffeine, central-publishing-maven-plugin, commons-io, env, hamcrest-all, httpclient, impsort-maven-plugin, jackson-core-asl, jackson-mapper-asl, jacoco-maven-plugin, jakarta.annotation-api, jakarta.servlet-api, java-access-api, java-api, java-bom, java-consumption-api, java-sap-service-operator, java-sap-vcap-services, java-security, java-security-core, java-security-it, java-security-test, jetty-bom, json, junit, junit-bom, junit-jupiter-engine, junit-jupiter-params, junit-vintage-engine, log4j-api, log4j-to-slf4j, logback-classic, logback-core, logcaptor, maven-failsafe-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-pmd-plugin, maven-source-plugin, maven-surefire-plugin, mockito-bom, mockito-core, mockito-junit-jupiter, parent, reactor-core, reactor-test, resourceserver-security-spring-boot-3-starter, resourceserver-security-spring-boot-starter, slf4j-api, slf4j-simple, spotbugs-annotations, spotbugs-maven-plugin, spring-aop, spring-beans, spring-boot-dependencies, spring-boot-starter-test, spring-context, spring-core, spring-security, spring-security-3, spring-security-bom, spring-security-jwt, spring-security-oauth2-client, spring-security-oauth2-jose, spring-web, token-client, token-client-spring, token-client-spring-3, tomcat-embed-core, tomcat-embed-el, tomcat-embed-websocket, wiremock-standalone
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: samples/spring-security-basic-auth/src/main/java/sample/spring/xsuaa/Application.java, samples/spring-security-hybrid-usage/src/main/java/sample/spring/security/Application.java, samples/spring-webflux-security-hybrid-usage/src/main/java/sample/spring/webflux/hybrid/Application.java, env/src/main/java/com/sap/cloud/security/config/Environments.java

## Setup and usage

- Usage: Typical web applications consist of a gateway server serving HTML content to the user client and one or more servers behind the gateway providing REST APIs. The gateway server acts as OAuth2 client executing an OAuth2 Authorization Code Flow to retrieve an access token when a new user client session is created. Requests from the user client are cor
- Usage: 1. A user accesses the web application using a browser or mobile device which begins a new server session.
- Usage: 2. The web application redirects the user client to the OAuth2 server for authentication. In typical SAP Business Technology Platform scenarios, this is handled by an application router. Upon authentication, the web application receives an authorization code from the user client issued by the OAuth2 server.
- Usage: 3. An access token is retrieved from the OAuth2 server in exchange for the authorization code.
- Usage: 4. The web application uses the access token to access resources on an OAuth2 resource server via a REST API. The OAuth2 resource server validates the token using online or offline validation to restrict access to the API.
- Usage: OAuth2 resource servers (as the one in step 4) require libraries for validating access tokens.
- Installation: The SAP Cloud Security Services Integration is published to maven central: https://search.maven.org/search?q=com.sap.cloud.security and is available as a Maven dependency. Add the following BOM to your dependency management in your pom.xml:
- Installation: com.sap.cloud.security

## Limitations and caveats

- SAP BTP Security Services Integration Libraries: This repository offers a comprehensive set of libraries designed to simplify the integration of SAP Business Technology Platform (SAP BTP) security services (XSUAA and Identity Services).
- SAP BTP Security Services Integration Libraries: Tailored to support Jakarta EE and Spring Boot applications running on Cloud Foundry or Kubernetes environments.
- SAP BTP Security Services Integration Libraries: The libraries focus on streamlining OAuth 2.0 access token validation for tokens issued by XSUAA and Identity Services. In addition, it offers a token-client library to easily fetch tokens without cumbersome setup for http requests. Finally, it offers testing utility that mocks Xsuaa and Identity service behaviour and makes it easy to write integra
- SAP BTP Security Services Integration Libraries: > **Supported platform: SAP BTP only**
- SAP BTP Security Services Integration Libraries: > These libraries are designed and tested exclusively for applications running on **SAP Business Technology Platform (SAP BTP)** — Cloud Foundry and Kubernetes (Kyma) environments. Service bindings, environment discovery (Environments.getCurrent()), and all documented usage patterns assume that service credentials are injected by the SAP BTP runtim
- SAP BTP Security Services Integration Libraries: > Usage outside of SAP BTP (e.g. on-premise, non-SAP cloud, or custom infrastructure) is not supported. Correct behaviour in such environments cannot be guaranteed, and security properties may not hold.
- Spring Boot 3.x Compatibility: If your application uses Spring Boot 3.x and you cannot immediately upgrade to Spring Boot 4.x:
- Spring Boot 3.x Compatibility: org.springframework.boot

## Evidence and provenance

- README: https://github.com/SAP/cloud-security-services-integration-library/blob/main/README.md
- README SHA: f985f9ee6156aa5e860fc8b39899c0bfa643f249
- Manifests: pom.xml, bom/pom.xml, env/pom.xml, java-api/pom.xml, java-security-core/pom.xml, java-security-it/pom.xml
- Sampled source files: samples/spring-security-basic-auth/src/main/java/sample/spring/xsuaa/Application.java, samples/spring-security-hybrid-usage/src/main/java/sample/spring/security/Application.java, samples/spring-webflux-security-hybrid-usage/src/main/java/sample/spring/webflux/hybrid/Application.java, env/src/main/java/com/sap/cloud/security/config/Environments.java
- Git tree state: captured
- Evidence fingerprint: 09905469458a8e224cd580a391788fcc91c2eb4c94fda318e5895cfb616199d5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
