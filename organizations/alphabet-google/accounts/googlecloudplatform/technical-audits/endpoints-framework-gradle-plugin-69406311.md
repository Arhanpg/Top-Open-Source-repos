# GoogleCloudPlatform/endpoints-framework-gradle-plugin

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/endpoints-framework-gradle-plugin
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:22:04+00:00

## Project purpose

This Gradle plugin provides tasks and configurations to build and connect Endpoints Framework projects.

## Why this project is used

This Gradle plugin provides tasks and configurations to build and connect Endpoints Framework projects.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Groovy, Shell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/google/cloud/tools/gradle/endpoints/framework/client/EndpointsClientExtension.java, src/main/java/com/google/cloud/tools/gradle/endpoints/framework/client/EndpointsClientPlugin.java, src/main/java/com/google/cloud/tools/gradle/endpoints/framework/client/task/ExtractDiscoveryDocZipsTask.java, src/main/java/com/google/cloud/tools/gradle/endpoints/framework/client/task/GenerateClientLibrariesTask.java

## Setup and usage

- Usage: Make sure your web.xml is configured to expose your endpoints correctly.
- Usage: No configuration paramters are required to run with default values
- Usage: $> gradle endpointsClientLibs
- Usage: Client libraries will be written to build/endpointsClientLibs
- Usage: $> gradle endpointsDiscoveryDocs
- Usage: Discovery documents will be written to build/endpointsDiscoveryDocs
- Usage (from discovery docs): In your build.gradle define the location of the discovery document in the
- Usage (from discovery docs): endpointsClient configuration closure.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/endpoints-framework-gradle-plugin/blob/master/README.md
- README SHA: 2ace51ac015c4dcc52edff65b9b3ede9929c87ff
- Manifests: build.gradle, src/test/resources/projects/client/build.gradle, src/test/resources/projects/server/build.gradle, src/test/resources/projects/clientserver/client/build.gradle, src/test/resources/projects/clientserver/server/build.gradle
- Sampled source files: src/main/java/com/google/cloud/tools/gradle/endpoints/framework/client/EndpointsClientExtension.java, src/main/java/com/google/cloud/tools/gradle/endpoints/framework/client/EndpointsClientPlugin.java, src/main/java/com/google/cloud/tools/gradle/endpoints/framework/client/task/ExtractDiscoveryDocZipsTask.java, src/main/java/com/google/cloud/tools/gradle/endpoints/framework/client/task/GenerateClientLibrariesTask.java
- Git tree state: captured
- Evidence fingerprint: c6d959317244a5ead3729b0f77c7007ed94a815419389c3f9b53a3ac41f5517d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
