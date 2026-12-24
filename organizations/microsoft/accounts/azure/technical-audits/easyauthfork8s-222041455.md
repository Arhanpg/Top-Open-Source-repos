# Azure/EasyAuthForK8s

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/EasyAuthForK8s
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:37:56+00:00

## Project purpose

EasyAuth for Kubernetes is a simple Identity and Access Management module that allows you to protect applications in a kubernetes cluster without having to modify application source code.

## Why this project is used

Easily add Azure AD Authentication to any app running on Kubernetes

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Shell, Mustache, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: sample/EasyAuthForK8s.Sample/wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js, sample/EasyAuthForK8s.Sample/wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js, src/EasyAuthForK8s.Web/Authorization/ScopeHandler.cs, src/EasyAuthForK8s.Web/Authorization/ScopeRequirement.cs

## Setup and usage

- Quickstart using Azure Cloud Shell: Try it out by setting up a new AKS cluster with a sample application that uses EasyAuth. Launch Cloud Shell, then run the following bash commands:
- Quickstart using Azure Cloud Shell: git clone https://github.com/Azure/EasyAuthForK8s.git

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/EasyAuthForK8s/blob/master/README.md
- README SHA: 65ba3e6887c4ae9a47ad27e870f5162da2bc0d58
- Manifests: Dockerfile, sample/EasyAuthForK8s.Sample/Dockerfile
- Sampled source files: sample/EasyAuthForK8s.Sample/wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js, sample/EasyAuthForK8s.Sample/wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js, src/EasyAuthForK8s.Web/Authorization/ScopeHandler.cs, src/EasyAuthForK8s.Web/Authorization/ScopeRequirement.cs
- Git tree state: captured
- Evidence fingerprint: b42246ceee8a8ceefbacc634eb0e7a1430823fe4bf257bbb05bbd0f8b9bedc8e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
