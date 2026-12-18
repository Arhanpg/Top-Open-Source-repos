# SAP/gigya-dotnet-sdk

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/gigya-dotnet-sdk
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T00:03:18+00:00

## Project purpose

Modern .NET 9 SDK for SAP Customer Data Cloud (Gigya) API.

## Why this project is used

SAP CDC (Gigya) dotnet sdk for server

## Core features

- **Full API Compatibility**: Drop-in replacement for the legacy SDK: **Full API Compatibility**: Drop-in replacement for the legacy SDK
  - Evidence: README.md#Features
- **Modern .NET 9**: Built with the latest .NET features and best practices: **Modern .NET 9**: Built with the latest .NET features and best practices
  - Evidence: README.md#Features
- **Nullable Reference Types**: Full nullable annotations for better null safety: **Nullable Reference Types**: Full nullable annotations for better null safety
  - Evidence: README.md#Features
- **Async/Await Support**: Native async methods with CancellationToken support: **Async/Await Support**: Native async methods with CancellationToken support
  - Evidence: README.md#Features
- **mTLS Authentication**: Support for mutual TLS authentication with client certificates: **mTLS Authentication**: Support for mutual TLS authentication with client certificates
  - Evidence: README.md#Features
- **Dependency Injection**: Built-in support for Microsoft.Extensions.DependencyInjection: **Dependency Injection**: Built-in support for Microsoft.Extensions.DependencyInjection
  - Evidence: README.md#Features

## Technology stack

- Languages: C#
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Gigya.Socialize.SDK.Tests/GSArrayTests.cs, Gigya.Socialize.SDK.Tests/GSAuthMtlsRequestTests.cs, Gigya.Socialize.SDK.Tests/GSExceptionTests.cs, Gigya.Socialize.SDK.Tests/GSLoggerTests.cs

## Setup and usage

- Basic Usage: using Gigya.Socialize.SDK;
- Basic Usage: // Create a request with API key and secret
- Basic Usage: var request = new GSRequest("your-api-key", "your-secret-key", "accounts.getAccountInfo");
- Basic Usage: request.SetParam("UID", "user-uid");
- Basic Usage: GSResponse response = request.Send();
- Basic Usage: // Check the response
- Basic Usage: if (response.GetErrorCode() == 0)
- Basic Usage: Console.WriteLine(response.GetResponseText());

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/gigya-dotnet-sdk/blob/main/README.md
- README SHA: b6d7af84f7bd69103d2ed236f15f54a7626c9589
- Manifests: none
- Sampled source files: Gigya.Socialize.SDK.Tests/GSArrayTests.cs, Gigya.Socialize.SDK.Tests/GSAuthMtlsRequestTests.cs, Gigya.Socialize.SDK.Tests/GSExceptionTests.cs, Gigya.Socialize.SDK.Tests/GSLoggerTests.cs
- Git tree state: captured
- Evidence fingerprint: 2d17b8e968e40b4f8eea86cecbf8d2406c8184abdc772c0057e2108dc8a1cae8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
