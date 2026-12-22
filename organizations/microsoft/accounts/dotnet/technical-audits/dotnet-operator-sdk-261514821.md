# dotnet/dotnet-operator-sdk

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/dotnet-operator-sdk
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:41:19+00:00

## Project purpose

**Build Kubernetes Operators in .NET with Ease**

## Why this project is used

KubeOps is a Kubernetes operator sdk in dotnet. Strongly inspired by kubebuilder.

## Core features

- **Define CRDs in C#:** Model your Custom Resource Definitions (CRDs) using plain C# classes and attributes.: **Define CRDs in C#:** Model your Custom Resource Definitions (CRDs) using plain C# classes and attributes.
  - Evidence: README.md#Key Features
- **Controller Logic:** Implement reconciliation logic using the IEntityController interface.: **Controller Logic:** Implement reconciliation logic using the IEntityController interface.
  - Evidence: README.md#Key Features
- **Finalizers:** Add cleanup logic before resource deletion with IEntityFinalizer .: **Finalizers:** Add cleanup logic before resource deletion with IEntityFinalizer .
  - Evidence: README.md#Key Features
- **Webhooks:** Create Admission (validating/mutating) and Conversion webhooks integrated with ASP.NET Core.: **Webhooks:** Create Admission (validating/mutating) and Conversion webhooks integrated with ASP.NET Core.
  - Evidence: README.md#Key Features
- **Code Generation:** Includes Roslyn source generators and a CLI tool (kubeops) to automate boilerplate code for CRDs, controllers, and RBAC rules.: **Code Generation:** Includes Roslyn source generators and a CLI tool (kubeops) to automate boilerplate code for CRDs, controllers, and RBAC rules.
  - Evidence: README.md#Key Features
- **Enhanced Kubernetes Client:** Provides convenience methods built on top of the official client library.: **Enhanced Kubernetes Client:** Provides convenience methods built on top of the official client library.
  - Evidence: README.md#Key Features
- **Leader Election:** Automatic handling for high-availability operator deployments.: **Leader Election:** Automatic handling for high-availability operator deployments.
  - Evidence: README.md#Key Features
- **Metrics:** Built-in OpenTelemetry metrics for the reconciliation queue, reconciler, and watchers, exportable via any OpenTelemetry exporter.: **Metrics:** Built-in OpenTelemetry metrics for the reconciliation queue, reconciler, and watchers, exportable via any OpenTelemetry exporter.
  - Evidence: README.md#Key Features

## Technology stack

- Languages: C#, JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @docusaurus/core, @docusaurus/faster, @docusaurus/module-type-aliases, @docusaurus/plugin-client-redirects, @docusaurus/preset-classic, @docusaurus/theme-mermaid, @docusaurus/types, @easyops-cn/docusaurus-search-local, @fontsource/ibm-plex-mono, @fontsource/ibm-plex-sans, @mdx-js/react, @semantic-release/commit-analyzer, @semantic-release/core, @semantic-release/github, @semantic-release/release-notes-generator, clsx, conventional-changelog-conventionalcommits, conventional-commits-parser, patch-package, react, react-dom, semantic-release, semantic-release-net
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/KubeOps.Abstractions/Builder/EntityLoggingScopeEnricherBuilderExtensions.cs, src/KubeOps.Abstractions/Builder/FieldManagerName.cs, src/KubeOps.Abstractions/Builder/IOperatorBuilder.cs, src/KubeOps.Abstractions/Builder/KubeOpsGeneratedRegistrationsAttribute.cs

## Setup and usage

- Getting Started: There are two ways to start building an operator with KubeOps:
- Getting Started: 1. **Using the normal dotnet console template:**
- Getting Started: # Create a new console project
- Getting Started: dotnet new console -n MyOperator
- Getting Started: # Add the KubeOps.Operator package
- Getting Started: dotnet add package KubeOps.Operator
- Getting Started: 2. **Using the project templates:**
- Getting Started: # Install the templates

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/dotnet-operator-sdk/blob/main/README.md
- README SHA: 01d65c596ec7a77e9594377e8dd26a6844e8cdaa
- Manifests: .release/package.json, docs/package.json
- Sampled source files: src/KubeOps.Abstractions/Builder/EntityLoggingScopeEnricherBuilderExtensions.cs, src/KubeOps.Abstractions/Builder/FieldManagerName.cs, src/KubeOps.Abstractions/Builder/IOperatorBuilder.cs, src/KubeOps.Abstractions/Builder/KubeOpsGeneratedRegistrationsAttribute.cs
- Git tree state: captured
- Evidence fingerprint: 90d94f71437b7e6cf58249cdd5379b6b4b08b4d0d242075b95fad7fafa6c9c59

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
