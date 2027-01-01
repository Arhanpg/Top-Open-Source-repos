# aws/porting-assistant-dotnet-client

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/porting-assistant-dotnet-client
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:43:44+00:00

## Project purpose

Porting Assistant for .NET provides tools such as Porting Assistant for .NET standalone tool and Porting Assistant for .NET Visual Studio IDE Extension. Both tools provide functionality that scans .NET Framework applications and generates a .NET compatibility assessment, helping customers port their applications to Linux faster.

## Why this project is used

The 'Porting Assistant for .NET' is a standalone compatibility analyzer that helps customers to port their .NET Framework (“.NET”) applications to .NET Core on Linux.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Shell, Visual Basic .NET
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/PortingAssistant.Client.Analysis/AnalysisHandler.cs, src/PortingAssistant.Client.Analysis/CacheService.cs, src/PortingAssistant.Client.Analysis/IAnalysisHandler.cs, src/PortingAssistant.Client.Analysis/ICacheService.cs

## Setup and usage

- Getting Started: * Add the Porting Assistant NuGet package source into your Nuget configuration.
- Getting Started: * https://s3-us-west-2.amazonaws.com/aws.portingassistant.dotnet.download/nuget/index.json
- Getting Started: * Add **PortingAssistant.Client** to your project as a Nuget Package.
- Getting Started: * Follow the example below to see how the library can be integrated into your application for analyzing and porting an application.
- Getting Started: var solutionPath = "/user/projects/TestProject/TestProject.sln";
- Getting Started: var outputPath = "/tmp/";
- Getting Started: /* Create configuration object */
- Getting Started: var configuration = new PortingAssistantConfiguration();

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/porting-assistant-dotnet-client/blob/main/README.md
- README SHA: 4beac7b438947f6baf96a34ae3c4595636f9d435
- Manifests: none
- Sampled source files: src/PortingAssistant.Client.Analysis/AnalysisHandler.cs, src/PortingAssistant.Client.Analysis/CacheService.cs, src/PortingAssistant.Client.Analysis/IAnalysisHandler.cs, src/PortingAssistant.Client.Analysis/ICacheService.cs
- Git tree state: captured
- Evidence fingerprint: 2c1351a1388980607c53886dca1a8023564f753a6e4488af76ca1340c3d1b4e6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
