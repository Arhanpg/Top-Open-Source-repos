# microsoft/ApplicationInsights-Kubernetes

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/ApplicationInsights-Kubernetes
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:03:10+00:00

## Project purpose

Application Insights for Kubernetes enhances telemetries with K8s properties, works for .NET Core/.NET 6 applications in Kubernetes clusters.

## Why this project is used

Enrich the telemetry data for .NET applications running inside containers that are managed by Kubernetes.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Dockerfile, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/ApplicationInsights.Kubernetes.HostingStartup/ApplicationInsightsForK8sHostingStartup.cs, src/ApplicationInsights.Kubernetes.HostingStartup/AssemblyInfo.cs, src/ApplicationInsights.Kubernetes/AssemblyInfo.cs, src/ApplicationInsights.Kubernetes/ClusterEnvironmentCheck.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/ApplicationInsights-Kubernetes/blob/develop/README.md
- README SHA: f8fe3356522e1d44749202dc5c7334b828f1e425
- Manifests: Dockerfile, dev/F5WebApi/dockerfile, examples/BasicConsoleAppILogger/Dockerfile, examples/BuildOutOfContainer/Dockerfile, examples/GetK8sInfoByCode/dockerfile, examples/MultipleIKeys/dockerfile
- Sampled source files: src/ApplicationInsights.Kubernetes.HostingStartup/ApplicationInsightsForK8sHostingStartup.cs, src/ApplicationInsights.Kubernetes.HostingStartup/AssemblyInfo.cs, src/ApplicationInsights.Kubernetes/AssemblyInfo.cs, src/ApplicationInsights.Kubernetes/ClusterEnvironmentCheck.cs
- Git tree state: captured
- Evidence fingerprint: 1e6d45ca1eeaa8dbf635688f64b5fbaf815b2701129f909ddd110dff00327d38

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
