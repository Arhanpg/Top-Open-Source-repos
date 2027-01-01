# google/cronet-transport-for-okhttp

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cronet-transport-for-okhttp
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:24:19+00:00

## Project purpose

> **Try our new library: > HttpEngine Transport for OkHttp** > > We encourage you to try out our new > okhttp-httpengine library > instead. It uses Android's built-in > HttpEngine > platform API (powered by Cronet) directly — requiring no Cronet or Google Play > services dependency — with automatic fallback to standard OkHttp and > significantly better OkHttp compatibility using your existing OkHttpClient > configuration. > > See the > comparison with cronet-transport-for-okhttp > for details and requirements.

## Why this project is used

This package allows OkHttp and Retrofit users to use Cronet as their transport layer, benefiting from features like QUIC/HTTP3 support or connection migration.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Starlark
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: java/com/google/net/cronet/okhttptransport/CronetCallFactory.java, java/com/google/net/cronet/okhttptransport/CronetInterceptor.java, java/com/google/net/cronet/okhttptransport/CronetTimeoutException.java, java/com/google/net/cronet/okhttptransport/CronetTransportResponseBody.java

## Setup and usage

- Installation: The easiest way to import this library is to include it as a Gradle dependency
- Installation: in your app's build.gradle file. Simply add the following line and specify the
- Installation: desired version. The available VERSION can be found in the
- Installation: implementation 'com.google.net.cronet:cronet-okhttp:VERSION'
- Installation: You'll also need to specify a dependency on OkHttp (which you likely already
- Installation: have) and add a dependency on core Cronet, which we cover in the next section.

## Limitations and caveats

- Security: Google Open Source Software Vulnerability Rewards Program
- Security: Google Open Source Software Vulnerability Reward Program Rules.

## Evidence and provenance

- README: https://github.com/google/cronet-transport-for-okhttp/blob/master/README.md
- README SHA: e68c83b5a0f94c34547ea33a3e3b82ccfead8d12
- Manifests: build.gradle, gradle/sample/build.gradle, gradle/test/build.gradle
- Sampled source files: java/com/google/net/cronet/okhttptransport/CronetCallFactory.java, java/com/google/net/cronet/okhttptransport/CronetInterceptor.java, java/com/google/net/cronet/okhttptransport/CronetTimeoutException.java, java/com/google/net/cronet/okhttptransport/CronetTransportResponseBody.java
- Git tree state: captured
- Evidence fingerprint: 8e25a87b465ea7965a195397cd149c581853ca762ceb5184207ef13e9a042fc6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
