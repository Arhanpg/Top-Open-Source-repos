# GoogleCloudPlatform/fda-mystudies

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/fda-mystudies
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:47:53+00:00

## Project purpose

Copyright 2020 Google LLC Use of this source code is governed by an MIT-style license that can be found in the LICENSE file or at https://opensource.org/licenses/MIT. -->

## Why this project is used

FDA MyStudies

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Objective-C, Swift, HTML, TypeScript, JavaScript, CSS, HCL, SCSS, Shell, GLSL, Dockerfile, C, Ruby
- Frameworks/libraries: Unknown / not established
- Dependency names: auth-server, common-modules, participant-manager-datastore
- Build/package tools: Gradle build file, Docker build configuration, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: auth-server/oauth-scim-service/src/main/java/com/google/cloud/healthcare/fdamystudies/Application.java, participant-manager-datastore/participant-manager-service/src/main/java/com/google/cloud/healthcare/fdamystudies/Application.java, participant-manager/src/app/http-interceptors/index.ts, Android/app/src/androidTest/java/com/harvard/AppFirebaseMessagingServiceTest.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Platform components and repo organization: Component | Intended users | Purpose | Directories
- Platform components and repo organization: ----------------|----------------------|------------|----------------
- Platform components and repo organization: Study builder | Researchers and clinicians | No-code user interface for authoring studies (demo screens) | study-builder/ study-datastore/
- Platform components and repo organization: Participant manager | Study coordinators | No-code user interface to manage participant enrollment (demo screens) | participant-manager/ participant-manager-datastore/
- Platform components and repo organization: Mobile applications | Study participants | Apps to discover, enroll and participate in studies (demo screens) | iOS/ Android/
- Platform components and repo organization: Response datastore | Researchers and analysts | Collects and stores participant response data for downstream analysis | response-datastore/
- Platform components and repo organization: Participant datastore | | Manages participant data such as contact information and consent forms | participant-datastore/
- Platform components and repo organization: Auth | | Manages account creation, login, logout and resource requests | hydra/ auth-server/

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/fda-mystudies/blob/master/README.md
- README SHA: 022167b9503a0bce6abcd520786c8807b16b3f68
- Manifests: Android/build.gradle, auth-server/pom.xml, common-modules/Dockerfile, common-modules/pom.xml, hydra/Dockerfile, participant-manager-datastore/pom.xml
- Sampled source files: auth-server/oauth-scim-service/src/main/java/com/google/cloud/healthcare/fdamystudies/Application.java, participant-manager-datastore/participant-manager-service/src/main/java/com/google/cloud/healthcare/fdamystudies/Application.java, participant-manager/src/app/http-interceptors/index.ts, Android/app/src/androidTest/java/com/harvard/AppFirebaseMessagingServiceTest.java
- Git tree state: captured
- Evidence fingerprint: 6a8479af5d7aac569f223324cafbeadb891b8c7cf75831837012efa4dbb6bf1e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
