# google/android-uiconductor

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/android-uiconductor
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:06:20+00:00

## Project purpose

Android UIConductor is a platform that allow users to create E2E testing workflow very easily.

## Why this project is used

Android UIConductor is a platform that allow users to create E2E testing workflow very easily.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, TypeScript, Python, HTML, CSS, Shell, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @angular-devkit/build-angular, @angular/animations, @angular/cdk, @angular/cli, @angular/common, @angular/compiler, @angular/compiler-cli, @angular/core, @angular/flex-layout, @angular/forms, @angular/language-service, @angular/material, @angular/platform-browser, @angular/platform-browser-dynamic, @angular/router, @types/angular, @types/jasmine, @types/jasminewd2, @types/jquery, @types/jstree, @types/node, angular-split, angular2-query-builder, assert, auto-value, codelyzer, commandline, commons-cli, commons-io, commons-jexl3, commons-lang3, core, core-js, ddmlib, dom4j, fluent-hc, google-cloud-storage, guava, guava-jdk5, h2, hammerjs, jackson-annotations, jackson-core, jackson-databind, jackson-datatype-jdk8, jackson-datatype-jsr310, jackson-module-parameter-names, jasmine-core, jasmine-spec-reporter, javax.websocket-api, jetty-http, jetty-io, jetty-server, jetty-servlet, jetty-util, jquery, json-path, junit, karma, karma-chrome-launcher, karma-coverage-istanbul-reporter, karma-jasmine, karma-jasmine-html-reporter, maven-assembly-plugin, mockito-all, monaco-editor, mysql-connector-java, mysql-socket-factory, netty-all, ng2-dnd, opencv, persistence-api, protractor, rxjs, slf4j-api, slf4j-jdk14, spring-boot-maven-plugin, spring-boot-starter-data-jpa, spring-boot-starter-jdbc, spring-boot-starter-logging, spring-boot-starter-parent, spring-boot-starter-test, spring-boot-starter-web, truth, ts-node, tslib, tslint, typescript, uicd-service, usb-api, usb4java-javax, uuid, websocket-api, websocket-server, websocket-servlet, zip4j, zone.js
- Build/package tools: Gradle build file, npm-compatible manifest, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: backend/app/Application.java, frontend/src/app/app.ts, backend/app/DataSourceConfig.java, backend/app/StartUpInit.java

## Setup and usage

- Installation: 1. Create an empty database schema called "uicddb"
- Installation: 2. Execute backend/src/com/google/uicd/backend/recorder/db/initdb.sql to init the database schema.
- Installation: 3. Set the ANDROID_HOME to your SDK location (you can skip step3 and step4 if you want to use the prebuild one)
- Installation: 4. run ./package.sh to build everything into the release folder
- Installation: 5. Set the db connection string in the release/uicd.cfg to something like this:
- Installation: jdbc:mysql://localhost:3306/uicddb?autoReconnect=true&user=root&password=admin&useUnicode=true&characterEncoding=utf-8
- Installation: Please make sure change the username and password to your own username and password.
- Basic Usage: 2. ./start.sh to start the application.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/android-uiconductor/blob/master/README.md
- README SHA: b2c47b9a9c063dd9a54d86859c59757a2aaaa6fb
- Manifests: backend/pom.xml, frontend/package.json, xmldumper/build.gradle, backend/commandline/pom.xml, backend/core/pom.xml, xmldumper/app/build.gradle
- Sampled source files: backend/app/Application.java, frontend/src/app/app.ts, backend/app/DataSourceConfig.java, backend/app/StartUpInit.java
- Git tree state: captured
- Evidence fingerprint: 4838cbe63c99694902c613838434c28604385770335c15c846aeae8bd115976c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
