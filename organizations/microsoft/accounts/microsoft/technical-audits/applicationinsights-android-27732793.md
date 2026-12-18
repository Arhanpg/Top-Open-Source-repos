# microsoft/ApplicationInsights-Android

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/ApplicationInsights-Android
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:26:58+00:00

## Project purpose

This SDK is officially deprecated. Please switch to HockeyApp or consider MobileCenter.

## Why this project is used

Microsoft Application Insights SDK for Android

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Ruby, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file, Bundler manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: applicationinsights-android/src/main/java/com/microsoft/applicationinsights/contracts/Application.java, app-sample/src/androidTest/java/com/microsoft/applicationinsights/appsample/ApplicationTest.java, app-sample/src/main/java/com/microsoft/applicationinsights/appsample/dummy/DummyContent.java, app-sample/src/main/java/com/microsoft/applicationinsights/appsample/ItemDetailActivity.java

## Setup and usage

- 5. Basic Usage: The TelemetryClient-instance provides various methods to track events, traces, metrics page views, and handled exceptions. To view metrics and event counts on the portal, use Metric Explorer. To inspect events, traces and exceptions, use Search.
- 5. Basic Usage: //somewhere in your app, e.g. in the callback of a button
- 5. Basic Usage: //or in the onCreate-callback of an activity
- 5. Basic Usage: //Get the instance of TelemetryClient
- 5. Basic Usage: TelemetryClient client = TelemetryClient.getInstance();
- 5. Basic Usage: client.trackEvent("sample event");
- 5. Basic Usage: client.trackTrace("sample trace");
- 5. Basic Usage: client.trackMetric("sample metric", 3);

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/ApplicationInsights-Android/blob/master/README.md
- README SHA: 94aa882c779db7b7a04c27d2908e16ac929f6eaf
- Manifests: build.gradle, Gemfile, app-sample/build.gradle, applicationinsights-android/build.gradle
- Sampled source files: applicationinsights-android/src/main/java/com/microsoft/applicationinsights/contracts/Application.java, app-sample/src/androidTest/java/com/microsoft/applicationinsights/appsample/ApplicationTest.java, app-sample/src/main/java/com/microsoft/applicationinsights/appsample/dummy/DummyContent.java, app-sample/src/main/java/com/microsoft/applicationinsights/appsample/ItemDetailActivity.java
- Git tree state: captured
- Evidence fingerprint: cd80f64fd747d3320049c6df2527e9eae0051a10494d4a417e2bb84dde57381a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
