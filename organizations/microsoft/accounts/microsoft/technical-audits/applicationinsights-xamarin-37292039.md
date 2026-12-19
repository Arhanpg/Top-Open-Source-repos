# microsoft/ApplicationInsights-Xamarin

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/ApplicationInsights-Xamarin
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:23:49+00:00

## Project purpose

This SDK is officially deprecated. Please switch to HockeyApp or consider MobileCenter.

## Why this project is used

Microsoft Application Insights SDK for Xamarin

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Smalltalk
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ApplicationInsightsXamarinSDK/ApplicationInsightsXamarin/AI.XamarinSDK.Abstractions/ApplicationInsights.cs, ApplicationInsightsXamarinSDK/ApplicationInsightsXamarin/AI.XamarinSDK.Abstractions/IApplicationInsights.cs, ApplicationInsightsXamarinSDK/ApplicationInsightsXamarin/AI.XamarinSDK.Abstractions/ITelemetryManager.cs, ApplicationInsightsXamarinSDK/ApplicationInsightsXamarin/AI.XamarinSDK.Abstractions/Properties/AssemblyInfo.cs

## Setup and usage

- 6. Basic Usage: The TelemetryManager provides various class methods to track events, traces, metrics, and page views. The class should only be used after *ApplicationInsights* has been set up & started.
- 6. Basic Usage: TelemetryManager.TrackEvent ("My custom event");
- 6. Basic Usage: TelemetryManager.TrackPageView ("My custom page view");
- 6. Basic Usage: TelemetryManager.TrackTrace ("My custom message");
- 6. Basic Usage: TelemetryManager.TrackMetric ("My custom metric", 2.2);
- 6. Basic Usage: Some data types allow for custom properties.
- 6. Basic Usage: //Setup a custom property
- 6. Basic Usage: Dictionary properties = new Dictionary ();

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/ApplicationInsights-Xamarin/blob/master/README.md
- README SHA: 6c3d170065c353e3d1dcb73eccbb5cf1b1799ce4
- Manifests: none
- Sampled source files: ApplicationInsightsXamarinSDK/ApplicationInsightsXamarin/AI.XamarinSDK.Abstractions/ApplicationInsights.cs, ApplicationInsightsXamarinSDK/ApplicationInsightsXamarin/AI.XamarinSDK.Abstractions/IApplicationInsights.cs, ApplicationInsightsXamarinSDK/ApplicationInsightsXamarin/AI.XamarinSDK.Abstractions/ITelemetryManager.cs, ApplicationInsightsXamarinSDK/ApplicationInsightsXamarin/AI.XamarinSDK.Abstractions/Properties/AssemblyInfo.cs
- Git tree state: captured
- Evidence fingerprint: d99ca1f558e676b5cd4b144173b152ac55ee7305383f536b634b9014316577cb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
