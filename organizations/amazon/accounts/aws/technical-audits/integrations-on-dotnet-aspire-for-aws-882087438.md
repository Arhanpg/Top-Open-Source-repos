# aws/integrations-on-dotnet-aspire-for-aws

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/integrations-on-dotnet-aspire-for-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:12:52+00:00

## Project purpose

This repository contains integrations with Aspire for AWS. The AWS integrations focus on provisioning and working with AWS application resources in development environment. Making the dev inner loop of iterating over application code with AWS resource seamless without having to leave the development environment.

## Why this project is used

This repository contains integrations with Aspire for AWS.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, HTML, CSS, JavaScript, TypeScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/node, tsx, typescript, vscode-jsonrpc
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Aspire.Hosting.AWS/AgentCore/AgentCoreLocalOptions.cs, src/Aspire.Hosting.AWS/AgentCore/AgentCoreResourceBuilderExtensions.cs, src/Aspire.Hosting.AWS/AgentCore/AgentCoreRuntimeAnnotation.cs, src/Aspire.Hosting.AWS/AWSBeforeStartEventHandler.cs

## Setup and usage

- Getting Started: Add an AWS CDK environment to your AppHost to enable deployment:
- Getting Started: // Add to opt-in to using the preview publish/deployment APIs.
- Getting Started: #pragma warning disable ASPIREAWSPUBLISHERS001
- Getting Started: var builder = DistributedApplication.CreateBuilder(args);
- Getting Started: // Add AWS CDK environment
- Getting Started: builder.AddAWSCDKEnvironment(
- Getting Started: cdkDefaultsProviderFactory: CDKDefaultsProviderFactory.Preview_V1
- Getting Started: // Add your resources

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/integrations-on-dotnet-aspire-for-aws/blob/main/README.md
- README SHA: 9aaa2d4755ba1fd4c9369cac6f85f4fb844831ea
- Manifests: playground/NodeAppHost/package.json, playground/Publishing/Publishing.HoroscopeAgent/Dockerfile
- Sampled source files: src/Aspire.Hosting.AWS/AgentCore/AgentCoreLocalOptions.cs, src/Aspire.Hosting.AWS/AgentCore/AgentCoreResourceBuilderExtensions.cs, src/Aspire.Hosting.AWS/AgentCore/AgentCoreRuntimeAnnotation.cs, src/Aspire.Hosting.AWS/AWSBeforeStartEventHandler.cs
- Git tree state: captured
- Evidence fingerprint: 7f7d0b422111c0674a27d1290d8638817f5bc9006895c5c6560e9f94974c4ebb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
