# awslabs/aws-embedded-metrics-dotnet

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-embedded-metrics-dotnet
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:55:14+00:00

## Project purpose

Generate CloudWatch Metrics embedded within structured log events. The embedded metrics will be extracted so you can visualize and alarm on them for real-time incident detection. This allows you to monitor aggregated values while preserving the detailed event context that generated them.

## Why this project is used

Amazon CloudWatch Embedded Metric Format Client Library

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Amazon.CloudWatch.EMF.Web/ApplicationBuilderExtensions.cs, src/Amazon.CloudWatch.EMF.Web/ServiceCollectionExtensions.cs, src/Amazon.CloudWatch.EMF/AssemblyInfo.cs, src/Amazon.CloudWatch.EMF/Config/Configuration.cs

## Setup and usage

- Installation: dotnet add package Amazon.CloudWatch.EMF
- Usage: To get a metric logger, you can instantiate it like so.
- Usage: MetricsLogger implements IDisposable.
- Usage: When the logger is disposed, it will write the metrics to the configured sink.
- Usage: using (var logger = new MetricsLogger()) {
- Usage: logger.SetNamespace("Canary");
- Usage: var dimensionSet = new DimensionSet();
- Usage: dimensionSet.AddDimension("Service", "aggregator");

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-embedded-metrics-dotnet/blob/main/README.md
- README SHA: 0ffcaa7855bf718a375d24bcd72b022a8e043d72
- Manifests: scripts/cwagent/Dockerfile, tests/Amazon.CloudWatch.EMF.Canary/Dockerfile
- Sampled source files: src/Amazon.CloudWatch.EMF.Web/ApplicationBuilderExtensions.cs, src/Amazon.CloudWatch.EMF.Web/ServiceCollectionExtensions.cs, src/Amazon.CloudWatch.EMF/AssemblyInfo.cs, src/Amazon.CloudWatch.EMF/Config/Configuration.cs
- Git tree state: captured
- Evidence fingerprint: e76fb1eb54da2970c0acd0fdfe507a4d9bb76bcb6a85c957ab4f37d7826ae2f4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
