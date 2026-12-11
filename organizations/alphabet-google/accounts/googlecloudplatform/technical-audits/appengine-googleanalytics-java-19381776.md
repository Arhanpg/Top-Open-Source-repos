# GoogleCloudPlatform/appengine-googleanalytics-java

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/appengine-googleanalytics-java
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:28:55+00:00

## Project purpose

This project is no longer actively developed or maintained.

## Why this project is used

Integrating App Engine with Google Analytics

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: appengine-api-1.0-sdk, appengine-api-stubs, appengine-maven-plugin, appengine-testing, jstl, junit, maven-compiler-plugin, maven-jar-plugin, maven-war-plugin, mockito-all, servlet-api, tracking
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/google/appengine/analytics/tracking/GoogleAnalyticsTracking.java

## Setup and usage

- Project setup, installation, and configuration: - Register for Google Analytics, create
- Project setup, installation, and configuration: an application, and get a tracking id.
- Project setup, installation, and configuration: - Use that tracking id when you are Instantiating a GoogleAnalyticsTracking object.
- Project setup, installation, and configuration: Requires Apache Maven 3.0 or greater, and JDK 7+ in order to run.
- Project setup, installation, and configuration: To build the library, run
- Project setup, installation, and configuration: This will create tracking-1.0-SNAPSHOT.jar in the target directory.
- Project setup, installation, and configuration: Building will run the tests, but to explicitly run tests you can use the test target

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/appengine-googleanalytics-java/blob/master/README.md
- README SHA: 024fb4fcb461869db768894a3223685a50922f7b
- Manifests: pom.xml
- Sampled source files: src/main/java/com/google/appengine/analytics/tracking/GoogleAnalyticsTracking.java
- Git tree state: captured
- Evidence fingerprint: b8bacca340eca6366a530f24a00205107efc4470b3d560a9fdab6776195870fb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
