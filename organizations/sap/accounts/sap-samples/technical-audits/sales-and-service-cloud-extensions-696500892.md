# SAP-samples/sales-and-service-cloud-extensions

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/sales-and-service-cloud-extensions
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T23:55:42+00:00

## Project purpose

This project contains sample applications for building extensions in Sales and Service Cloud.

## Why this project is used

For pro-code developers, partners, and customers, SAP Sales and Service Cloud V2 has powerful integration means to embed third-party applications as mashups. Customers and partners can leverage SAP BTP/Cloud SDK/Kyma functions and Build Apps to create bespoke powerful side-by-side extensions and embed them as mashups in V2.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, TypeScript, JavaScript, CAP CDS, HTML, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @cap-js/hana, @cap-js/sqlite, @nestjs/cli, @nestjs/common, @nestjs/config, @nestjs/core, @nestjs/mongoose, @nestjs/platform-express, @nestjs/schematics, @nestjs/testing, @nestjs/typeorm, @sap-cloud-sdk/connectivity, @sap-cloud-sdk/http-client, @sap-cloud-sdk/openapi, @sap-cloud-sdk/openapi-generator, @sap-cloud-sdk/resilience, @sap/approuter, @sap/cds, @sap/cds-dk, @sap/cds-hana, @sap/eslint-plugin-cds, @sap/eslint-plugin-ui5-jsdocs, @sap/hana-client, @sap/ux-specification, @sap/xsenv, @sap/xssec, @sapui5/ts-types, @types/express, @types/jest, @types/node, @types/supertest, @types/uuid, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, android-json, axios, chai, chai-as-promised, chai-subset, class-transformer, class-validator, eslint, eslint-config-prettier, eslint-plugin-prettier, express, fs, hdb, hdb-pool, httpmime, itextpdf, jacoco-maven-plugin, jest, jib-maven-plugin, json, junit, lombok, mapstruct, mapstruct-processor, maven-compiler-plugin, maven-surefire-plugin, mockito-inline, mockito-junit-jupiter, moment, mongoose, ngdbc, openapi-core, openapi-generator-maven-plugin
                , passport, passport-jwt, path, prettier, reflect-metadata, rimraf, rxjs, s4hana-all, scp-cf, sdk-bom, source-map-support, spring-boot-maven-plugin, spring-boot-starter, spring-boot-starter-actuator, spring-boot-starter-data-jpa, spring-boot-starter-parent, spring-boot-starter-security, spring-boot-starter-test, spring-boot-starter-web, sqlite3, supertest, testutil-core, ts-jest, ts-loader, ts-node, tsconfig-paths, typeorm, typescript, uuid, validation-api, vehicle-service-java
- Build/package tools: Docker build configuration, npm-compatible manifest, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: CustomServiceNodeSample/src/account/open-api/client/SalesSvcCloudV2_accountService/index.ts, CustomServiceNodeSample/src/employee/open-api/client/SalesSvcCloudV2_employeeService/index.ts, CustomServiceNodeSample/src/employee/open-api/client/SalesSvcCloudV2_employeeService/schema/index.ts, VehicleServiceExtensionSample/nodeJs/src/cns-modules/cases/open-api/client/SalesSvcCloudV2_case/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/sales-and-service-cloud-extensions/blob/main/README.md
- README SHA: c35ba8b3864ff0bbf5ca782ef529bc483009ba9c
- Manifests: CustomServiceBasicCAPSample/package.json, CustomServiceNodeSample/package.json, BonusPlanCapSample/bonusplan/package.json, CustomServiceNodeSample/approuter/package.json, VehicleServiceExtensionSample/javaService/Dockerfile, VehicleServiceExtensionSample/javaService/pom.xml
- Sampled source files: CustomServiceNodeSample/src/account/open-api/client/SalesSvcCloudV2_accountService/index.ts, CustomServiceNodeSample/src/employee/open-api/client/SalesSvcCloudV2_employeeService/index.ts, CustomServiceNodeSample/src/employee/open-api/client/SalesSvcCloudV2_employeeService/schema/index.ts, VehicleServiceExtensionSample/nodeJs/src/cns-modules/cases/open-api/client/SalesSvcCloudV2_case/index.ts
- Git tree state: captured
- Evidence fingerprint: cc5b79073901b1fac6f793dae43d2ee5c4c5b62c5ac26be350cab6ad071bf5c9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
