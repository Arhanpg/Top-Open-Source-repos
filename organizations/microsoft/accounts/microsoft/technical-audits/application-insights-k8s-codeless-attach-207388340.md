# microsoft/Application-Insights-K8s-Codeless-Attach

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Application-Insights-K8s-Codeless-Attach
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:22:42+00:00

## Project purpose

Allow Kubernetes deployed application written in Java, Node.JS, .Net Core to export telemetry to Azure Application Insights without the need for the application to be instrumented using the Azure SDK.

## Why this project is used

Solution for onboarding Kubernetes/AKS workloads onto Application Insights monitoring.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Go, Shell, Java, JavaScript, Batchfile, Dockerfile, Smarty
- Frameworks/libraries: Unknown / not established
- Dependency names: @kubernetes/client-node, @types/node, applicationinsights, chai, dot-prop, github.com/hpcloud/tail, github.com/microsoft/ApplicationInsights-Go, github.com/mitchellh/go-ps, http-proxy-agent, https-proxy-agent, log4js, mocha, toml, ts-node, typings
- Build/package tools: Docker build configuration, Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/server.ts, agents/logsuploader/main.go, samples/codedAttachGo/main.go, samples/codelessAttachNode/app.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Application-Insights-K8s-Codeless-Attach/blob/master/README.md
- README SHA: baad7fd563140a733f3c397807b94a188722146c
- Manifests: agents/Dockerfile, src/Dockerfile, src/package.json, agents/logsuploader/go.mod, agents/node/package.json, samples/codedAttachGo/Dockerfile
- Sampled source files: src/server.ts, agents/logsuploader/main.go, samples/codedAttachGo/main.go, samples/codelessAttachNode/app.js
- Git tree state: captured
- Evidence fingerprint: 50670444b307c4f02f7a147f0fc5b5dfba1dc08d5a254548abc47ea593349b5c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
