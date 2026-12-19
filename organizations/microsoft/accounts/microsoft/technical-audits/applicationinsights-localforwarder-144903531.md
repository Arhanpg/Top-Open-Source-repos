# microsoft/ApplicationInsights-LocalForwarder

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/ApplicationInsights-LocalForwarder
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:05:10+00:00

## Project purpose

Local Forwarder is an agent that collects Application Insights or OpenCensus telemetry from a variety of SDKs and routes it to the Application Insights backend. It's capable of running under Windows and Linux. You may also be able to run it under macOS, but that is not officially supported at this time.

## Why this project is used

Local Forwarder is an agent that collects Application Insights or OpenCensus telemetry from a variety of SDKs and routes it to the Application Insights backend.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @opencensus/exporter-ocagent, @opencensus/instrumentation-http, @opencensus/nodejs, @opencensus/propagation-tracecontext, Django, grpcio, opencensus
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Common/Diagnostics.cs, src/ConsoleHost/Program.cs, src/InternalsVisibleToAssemblyInfo.cs, src/Library/AiTelemetryConverter.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/ApplicationInsights-LocalForwarder/blob/master/README.md
- README SHA: 2c61072d81ded765474816d05dc079c5e4a397f8
- Manifests: examples/opencensus/go-app/Dockerfile, examples/opencensus/local-forwarder/Dockerfile, examples/opencensus/node-app/Dockerfile, examples/opencensus/node-app/package.json, examples/opencensus/python-app/Dockerfile, examples/opencensus/python-app/requirements.txt
- Sampled source files: src/Common/Diagnostics.cs, src/ConsoleHost/Program.cs, src/InternalsVisibleToAssemblyInfo.cs, src/Library/AiTelemetryConverter.cs
- Git tree state: captured
- Evidence fingerprint: 5d378994811257e2c23c6bfef4b4e52eeb306fe94b03ece139ae8291d08e9826

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
