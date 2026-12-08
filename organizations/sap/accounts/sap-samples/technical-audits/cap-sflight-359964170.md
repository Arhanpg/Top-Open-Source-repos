# SAP-samples/cap-sflight

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/cap-sflight
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:43:20+00:00

## Project purpose

This is a sample app for the travel reference scenario, built with the SAP Cloud Application Programming Model (CAP) and SAP Fiori Elements.

## Why this project is used

Using SAP Cloud Application Programming Model and SAP Fiori elements to build a simple travel management app, both with Node.js and Java.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: CAP CDS, Java, JavaScript, TypeScript, HTML, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @cap-js/cds-test, @cap-js/cds-typer, @cap-js/cds-types, @cap-js/hana, @cap-js/sqlite, @sap/cds, @sap/cds-dk, @sap/hdi-deploy, @sap/ux-specification, @sap/ux-ui5-tooling, @sap/xssec, @sapui5/types, @types/jest, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @ui5/cli, android-json, build-helper-maven-plugin, cds-feature-k8s, cds-maven-plugin, cds-plugin-ui5, cds-services-bom, cds-starter-cloudfoundry, cds-starter-spring-boot-odata, cross-spawn, eslint, express, flatten-maven-plugin, globals, h2, http-proxy, jest, karma, karma-chrome-launcher, karma-ui5, karma-ui5-transpile, maven-compiler-plugin, maven-enforcer-plugin, maven-surefire-plugin, mocha, native-maven-plugin, puppeteer, qunit, sflight, spring-boot-devtools, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-parent, spring-boot-starter-security, spring-boot-starter-security-test, spring-boot-starter-test, spring-boot-starter-webmvc-test, srv, ts-jest, tsx, typescript, typescript-eslint, ui5-middleware-simpleproxy, ui5-task-zipper, ui5-tooling-transpile
- Build/package tools: npm-compatible manifest, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/.karma/karma-cap-middleware.js, app/.karma/karma.conf.js, app/travel_analytics/karma.conf.js, app/travel_analytics/webapp/Component.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Deployment to SAP Business Technology Platform: The project contains a configuration for deploying the CAP services and the SAP Fiori app to the SAP Business Technology Platform (SAP BTP) using a managed application router. The app then becomes visible in the content manager of the SAP Build Work Zone.
- Deployment to SAP Business Technology Platform: The configuration file mta.yaml is for the Node.js backend of the app. If you want to deploy the Java backend, copy mta-java.yaml to mta.yaml.
- SAP Business Technology Platform: - Create a trial account on SAP BTP. See this tutorial for more information. Alternatively, you can use a sub-account in a productive environment.
- SAP Business Technology Platform: - Get a SAP Cloud Identity Services tenant and establish trust
- SAP Business Technology Platform: - Subscribe to the SAP Build Work Zone.
- SAP Business Technology Platform: - Create an SAP HANA Cloud Service instance or use an existing one. Then, provision an instance - make sure to choose the Cloud Foundry Runtime environment.
- Deployment to SAP Business Technology Platform - Kyma Runtime: The deployment to Kyma Runtime is explained in file README-Kyma.md.

## Evidence and provenance

- README: https://github.com/SAP-samples/cap-sflight/blob/main/README.md
- README SHA: dc3f7f2cda3332ceb3fcba5dfb8b865a8a8aec92
- Manifests: package.json, pom.xml, db/package.json, srv/pom.xml, app/travel_analytics/package.json, app/travel_processor/package.json
- Sampled source files: app/.karma/karma-cap-middleware.js, app/.karma/karma.conf.js, app/travel_analytics/karma.conf.js, app/travel_analytics/webapp/Component.ts
- Git tree state: captured
- Evidence fingerprint: c461a11fea3142127ddcf164ae90dedc5841860f5f7292105b3259d45c8eb686

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
