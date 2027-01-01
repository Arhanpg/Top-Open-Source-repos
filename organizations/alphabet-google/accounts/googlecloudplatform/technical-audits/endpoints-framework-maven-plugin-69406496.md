# GoogleCloudPlatform/endpoints-framework-maven-plugin

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/endpoints-framework-maven-plugin
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:23:15+00:00

## Project purpose

This Maven plugin provides goals and configurations to build Endpoints Framework projects.

## Why this project is used

This Maven plugin provides goals and configurations to build Endpoints Framework projects.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: 1-standard, appengine-api-1.0-sdk, appengine-maven-plugin, checkstyle, endpoints-framework, endpoints-framework-maven-plugin, endpoints-framework-tools, fmt-maven-plugin, google-api-client, google-java-format, guava, javax.inject, javax.servlet-api, junit, maven-checkstyle-plugin, maven-compiler-plugin, maven-core, maven-jar-plugin, maven-javadoc-plugin, maven-model, maven-plugin-annotations, maven-plugin-api, maven-plugin-plugin, maven-source-plugin, maven-verifier, maven-war-plugin, plexus-utils
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/google/cloud/tools/maven/endpoints/framework/AbstractEndpointsWebAppMojo.java, src/main/java/com/google/cloud/tools/maven/endpoints/framework/ClientLibsMojo.java, src/main/java/com/google/cloud/tools/maven/endpoints/framework/DiscoveryDocsMojo.java, src/main/java/com/google/cloud/tools/maven/endpoints/framework/EndpointsGenSrcMojo.java

## Setup and usage

- Usage: Make sure your web.xml is configured to expose your endpoints correctly.
- Usage: No configuration parameters are required to run with default values
- Usage: mvn compile endpoints-framework:clientLibs
- Usage: mvn compile endpoints-framework:discoveryDocs
- Usage: Client consuming endpoints using the client plugin need to configure the location
- Usage: of source discovery documents and for best results configure the generateSrc task
- Usage: in the default generate sources phase.
- Usage: com.google.cloud.tools

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/endpoints-framework-maven-plugin/blob/master/README.md
- README SHA: ebb0ba9554f7ac5a70316b3d8e6403cf2bc434c8
- Manifests: pom.xml, src/test/resources/projects/client/pom.xml, src/test/resources/projects/server/pom.xml
- Sampled source files: src/main/java/com/google/cloud/tools/maven/endpoints/framework/AbstractEndpointsWebAppMojo.java, src/main/java/com/google/cloud/tools/maven/endpoints/framework/ClientLibsMojo.java, src/main/java/com/google/cloud/tools/maven/endpoints/framework/DiscoveryDocsMojo.java, src/main/java/com/google/cloud/tools/maven/endpoints/framework/EndpointsGenSrcMojo.java
- Git tree state: captured
- Evidence fingerprint: db227466558890554a8d5e307026fe244f3371b1f0d87f58461793519d6f6b60

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
