# microsoft/ApplicationInsights-iOS

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/ApplicationInsights-iOS
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:33:12+00:00

## Project purpose

This SDK is officially deprecated. Please switch to HockeyApp or consider MobileCenter.

## Why this project is used

Microsoft Application Insights SDK for iOS

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Objective-C, Ruby, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Classes/ApplicationInsights.h, Classes/ApplicationInsightsFeatureConfig.h, Classes/ApplicationInsightsPrivate.h, Classes/ApplicationInsightsPrivate.m

## Setup and usage

- 6. Basic Usage: **[NOTE]** The SDK is optimized to defer everything possible to a later time while making sure each module executes other code with a delay of some seconds. This ensures that applicationDidFinishLaunching: will process as fast as possible and the SDK will not block the startup sequence resulting in a possible kill by the watchdog process.
- 6. Basic Usage: After you have set up the SDK as described above, the MSAITelemetryManager-instance is the central interface to track events, traces, metrics, page views or handled exceptions.
- 6. Basic Usage: For an overview of how to use the API and view the results in the Application Insights resource, see API Overview. The examples are in Java, but the principles are the same.
- 7. Advanced Usage: The SDK also allows for some more advanced usages.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/ApplicationInsights-iOS/blob/develop/README.md
- README SHA: 15f1dc7bb54a6a8775f481270d7389e558bb906d
- Manifests: none
- Sampled source files: Classes/ApplicationInsights.h, Classes/ApplicationInsightsFeatureConfig.h, Classes/ApplicationInsightsPrivate.h, Classes/ApplicationInsightsPrivate.m
- Git tree state: captured
- Evidence fingerprint: 675f548c0f9dca8ce1aadee202e92b7b4c4c07bbd636c52bedddb80cffa0119c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
