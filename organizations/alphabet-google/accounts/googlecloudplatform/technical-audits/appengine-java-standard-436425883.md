# GoogleCloudPlatform/appengine-java-standard

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/appengine-java-standard
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T02:57:00+00:00

## Project purpose

Copyright 2021 Google LLC

## Why this project is used

Google App Engine Standard Java runtime: Prod runtime, local devappserver, Cloud SDK Java components, GAE APIs, and GAE API emulators.

## Core features

- Only one of appengine.use.EE8, appengine.use.EE10, or appengine.use.EE11 can be set to true at a time.: Only one of appengine.use.EE8, appengine.use.EE10, or appengine.use.EE11 can be set to true at a time.
  - Evidence: README.md#Entry Point Features
- Flags can be set in WEB-INF/appengine-web.xml or via Java system properties (e.g., -Dappengine.use.EE10=true). System properties override appengine-web.xml.: Flags can be set in WEB-INF/appengine-web.xml or via Java system properties (e.g., -Dappengine.use.EE10=true). System properties override appengine-web.xml.
  - Evidence: README.md#Entry Point Features
- EE6 = Servlet 3.1 (javax.*), EE8 = Servlet 4.0 (javax.*), EE10 = Servlet 5.0 (jakarta.*), EE11 = Servlet 6.0 (jakarta.*).: EE6 = Servlet 3.1 (javax.*), EE8 = Servlet 4.0 (javax.*), EE10 = Servlet 5.0 (jakarta.*), EE11 = Servlet 6.0 (jakarta.*).
  - Evidence: README.md#Entry Point Features
- Jetty 12.1 should be fully backward compatible with Jetty 12.0 and EE11 version should also be backward compatible with EE10.: Jetty 12.1 should be fully backward compatible with Jetty 12.0 and EE11 version should also be backward compatible with EE10.
  - Evidence: README.md#Entry Point Features
- EE8 should also be backward compatible with EE6.: EE8 should also be backward compatible with EE6.
  - Evidence: README.md#Entry Point Features

## Technology stack

- Languages: Java, Shell, GAP, CSS, HTML, JavaScript, FreeMarker, Batchfile, Starlark
- Frameworks/libraries: Unknown / not established
- Dependency names: activation, antlr-runtime, antlr3-maven-plugin, apache-el, apache-jsp, appengine-api-1.0-sdk, appengine-api-legacy, appengine-api-stubs, appengine-apis, appengine-apis-dev, appengine-init, appengine-local-runtime, appengine-maven-plugin, appengine-remote-api, appengine-resources, appengine-testing, appengine-tools-sdk, appengine-utils, auto-common, auto-service, auto-service-annotations, auto-value, auto-value-annotations, central-publishing-maven-plugin, commons-codec, commons-lang3, datastore-v1-proto-client, easymock, el-impl, error_prone_annotations, flogger, flogger-system-backend, geronimo-javamail_1.4_spec, google-api-client, google-api-client-appengine, google-auth-library-oauth2-http, google-cloud-logging, google-cloud-storage, google-cloud-tasks, google-extensions, google-http-client, google-http-client-appengine, google-http-client-jackson2, google-oauth-client, google-oauth-client-java6, grpc-api, grpc-auth, grpc-bom, grpc-netty-shaded, grpc-protobuf, grpc-stub, grpc-testing, gson, guava, guava-jdk5, guava-testlib, httpclient, httpcore, httpcore-nio, httpmime, jackson-core, jakarta.servlet-api, javacc-maven-plugin, javax.annotation-api, javax.servlet-api, javax.servlet.jsp.jstl-api, jcache-api, jcommander, jetty-ee8-servlet, jetty-schemas, jetty-server, joda-time, json, jsoup, jspecify, jsr305, juli, junit, libxmlvalidator, license-maven-plugin, lucene-analyzers, lucene-core, maven-assembly-plugin, maven-compiler-plugin, maven-core, maven-dependency-plugin, maven-enforcer-plugin, maven-failsafe-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-plugin-annotations, maven-plugin-api, maven-release-plugin, maven-resources-plugin, maven-shade-plugin, maven-source-plugin, maven-surefire-plugin, maven-war-plugin, mediautil, mockito-bom, mockito-core, mockito-inline, mockito-junit-jupiter, parent, proto-google-cloud-datastore-v1, proto-google-common-protos, protobuf-java, protoc-jar-maven-plugin, protos, quartz, runtime-shared, s2-geometry, shared-sdk, slf4j-nop, test-parameter-injector, truth, truth-java8-extension
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/tools_api/src/main/java/com/google/appengine/tools/admin/Application.java, api/src/main/java/com/google/appengine/api/appidentity/AppIdentityService.java, api/src/main/java/com/google/appengine/api/appidentity/AppIdentityServiceFactory.java, api/src/main/java/com/google/appengine/api/appidentity/AppIdentityServiceFactoryImpl.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/appengine-java-standard/blob/main/README.md
- README SHA: 92902fe759286ae57ef8799272241e803ced2197
- Manifests: pom.xml, api/pom.xml, api_dev/pom.xml, api_legacy/pom.xml, appengine-api-1.0-sdk/pom.xml, appengine-api-stubs/pom.xml
- Sampled source files: lib/tools_api/src/main/java/com/google/appengine/tools/admin/Application.java, api/src/main/java/com/google/appengine/api/appidentity/AppIdentityService.java, api/src/main/java/com/google/appengine/api/appidentity/AppIdentityServiceFactory.java, api/src/main/java/com/google/appengine/api/appidentity/AppIdentityServiceFactoryImpl.java
- Git tree state: captured
- Evidence fingerprint: 0d54a000b7de0364328c37494d2201f85ee56e852fef3bda9ce502f216b5ba44

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
