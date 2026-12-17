# aws/aws-dotnet-ai

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-dotnet-ai
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:33:27+00:00

## Project purpose

This repository contains .NET libraries for building AI agents on AWS. Built on top of Microsoft Agent Framework and Amazon Bedrock AgentCore, these packages provide a zero-friction path from local development to production deployment.

## Why this project is used

.NET libraries for building AI agents and integrating generative AI on AWS, including Amazon Bedrock and Amazon Bedrock AgentCore

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, HTML, JavaScript, CSS, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/AWS.AgentCore.Testing/wwwroot/app.js, src/AWS.AgentCore.Hosting/AgentCoreMemoryProvider.cs, src/AWS.AgentCore.Hosting/AgentCoreOptions.cs, src/AWS.AgentCore.Hosting/AgentCoreRuntimeContext.cs

## Setup and usage

- Quick Start: dotnet new web -n MyAgent
- Quick Start: dotnet add package AWS.AgentCore.Hosting
- Quick Start: See the AWS.AgentCore.Hosting README for complete getting-started instructions and code samples.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/aws-dotnet-ai/blob/main/README.md
- README SHA: c0a1e8f44aa04bba24df1b6b7fc4c382c5b509da
- Manifests: sampleapps/AnnotationsSample/Dockerfile, sampleapps/AnnotationsStreamingAgent/Dockerfile, sampleapps/MicrosoftAgentFrameworkSample/Dockerfile, sampleapps/NativeAotAnnotations/Dockerfile, sampleapps/NativeAotExtensions/Dockerfile, sampleapps/RemoteMcpAgent/Dockerfile
- Sampled source files: src/AWS.AgentCore.Testing/wwwroot/app.js, src/AWS.AgentCore.Hosting/AgentCoreMemoryProvider.cs, src/AWS.AgentCore.Hosting/AgentCoreOptions.cs, src/AWS.AgentCore.Hosting/AgentCoreRuntimeContext.cs
- Git tree state: captured
- Evidence fingerprint: 49dca486feedf83b34a140d8c60c369188bec5b4028d0e2cfe93e338afaa2a5f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
