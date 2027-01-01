# aws/porting-assistant-dotnet-visual-studio-ide-extension

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/porting-assistant-dotnet-visual-studio-ide-extension
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:46:56+00:00

## Project purpose

Porting Assistant for .NET is an analysis tool that scans .NET Framework applications and generates a .NET Core compatibility assessment, helping customers port their applications to Linux faster.

## Why this project is used

Porting Assistant for .NET is an analysis tool that scans .NET Framework applications and generates a .NET Core compatibility assessment, helping customers port their applications to Linux faster.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, HTML, Visual Basic .NET, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/PortingAssistantExtensionClientShared/Commands/AutoAssessmentCommand.cs, src/PortingAssistantExtensionClientShared/Commands/CommandsCommon.cs, src/PortingAssistantExtensionClientShared/Commands/ContactSupportCommand.cs, src/PortingAssistantExtensionClientShared/Commands/DisplaySettings.cs

## Setup and usage

- Getting Started: * Add the Porting Assistant NuGet package source into your Nuget configuration.
- Getting Started: * https://s3-us-west-2.amazonaws.com/aws.portingassistant.dotnet.download/nuget/index.json
- Getting Started: * Add **PortingAssistant.Client** to your project as a Nuget Package.
- Getting started with development: * Clone the Git repository.
- Getting started with development: * Install git-secrets https://github.com/awslabs/git-secrets
- Getting started with development: * Run git config core.hooksPath hooks
- Getting started with development: * Load the solution PortingAssistantVSExtension.sln using Visual Studio or Rider.
- Getting started with development: * Unload the Visual Studio Client project you do not want to build for. For example if you want to install on Visual Studio 2022, unload the Porting AssistantVSExtensionClient2019 project.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/porting-assistant-dotnet-visual-studio-ide-extension/blob/develop/README.md
- README SHA: 4839d51323ad20f25069b6249df514b0e9871b5d
- Manifests: none
- Sampled source files: src/PortingAssistantExtensionClientShared/Commands/AutoAssessmentCommand.cs, src/PortingAssistantExtensionClientShared/Commands/CommandsCommon.cs, src/PortingAssistantExtensionClientShared/Commands/ContactSupportCommand.cs, src/PortingAssistantExtensionClientShared/Commands/DisplaySettings.cs
- Git tree state: captured
- Evidence fingerprint: de25b589652c885e6b81db8e2dc834c679a5e3784933a261f57cd89d307eae8f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
