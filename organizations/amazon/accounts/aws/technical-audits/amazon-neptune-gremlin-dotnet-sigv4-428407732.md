# aws/amazon-neptune-gremlin-dotnet-sigv4

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-neptune-gremlin-dotnet-sigv4
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:59:13+00:00

## Project purpose

This project provides a custom library that extends the Apache TinkerPop Gremlin.NET client to enable AWS IAM Signature Version 4 signing for establishing authenticated connections to Amazon Neptune.

## Why this project is used

A custom library for Amazon Neptune that enables AWS Signature Version 4 signing by extending the Apache TinkerPop Gremlin .NET client.

## Core features

No separately supported feature list extracted.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: src/SigV4RequestSigner.cs, example/NeptuneGremlinNETSigV4Example.cs

## Setup and usage

- Usage: A snippet of the code from NeptuneGremlinNETSigV4Example.cs:
- Usage: var neptune_host = "neptune-endpoint"; // ex: mycluster.cluster.us-east-1.neptune.amazonaws.com
- Usage: var neptune_port = 8182;
- Usage: var gremlinServer = new GremlinServer(neptune_host, neptune_port);
- Usage: var gremlinClient = new GremlinClient(gremlinServer,
- Usage: webSocketConfiguration: new SigV4RequestSigner().signRequest(neptune_host, neptune_port));
- Usage: var remoteConnection = new DriverRemoteConnection(gremlinClient);
- Usage: var g = Traversal().WithRemote(remoteConnection);

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/amazon-neptune-gremlin-dotnet-sigv4/blob/main/README.md
- README SHA: 743b9949d6350b701aeba866482730893620ada2
- Manifests: none
- Sampled source files: src/SigV4RequestSigner.cs, example/NeptuneGremlinNETSigV4Example.cs
- Git tree state: captured
- Evidence fingerprint: 9b4dc8cea100cee62caac10f9735f3393f79199754b3c22d14ccc17bd1f7269b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
