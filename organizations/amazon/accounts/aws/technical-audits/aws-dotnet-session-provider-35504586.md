# aws/aws-dotnet-session-provider

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-dotnet-session-provider
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:55:45+00:00

## Project purpose

> [!Warning] > We are announcing the **deprecation** of the AWS DynamoDB Session State Provider for .NET. Support for this library will continue for the next six months and will officially end on **November 14, 2025**. After that date, we will no longer publish updates to the library, including security or critical bug fixes. > You can learn more on the deprecation announcement via the Announcing the end of support for AWS DynamoDB Session State Provider blog post.

## Why this project is used

A session state provider for ASP.NET applications that stores the sessions in Amazon DynamoDB

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, ASP.NET
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/DynamoDBSessionStateStore.cs, src/Properties/AssemblyInfo.cs, SampleWebApp/Default.aspx.cs, SampleWebApp/Default.aspx.designer.cs

## Setup and usage

- Usage Information: This project builds a ASP.NET Session State provider that stores session in a DynamoDB table. The session state provider can retrieved from [NuGet][nuget-package].
- Usage Information: For more information on using the session manager, see the session manager section in the [AWS SDK for .NET Developer Guide][developer-guide].

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-dotnet-session-provider/blob/master/README.md
- README SHA: e580a33627974912ec0b1b022a894dfe3eb625fa
- Manifests: none
- Sampled source files: src/DynamoDBSessionStateStore.cs, src/Properties/AssemblyInfo.cs, SampleWebApp/Default.aspx.cs, SampleWebApp/Default.aspx.designer.cs
- Git tree state: captured
- Evidence fingerprint: 0cf57ae1de7ccbec3b9d68e87ba0e02b871ca85855cad6b4014d9c340addb990

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
