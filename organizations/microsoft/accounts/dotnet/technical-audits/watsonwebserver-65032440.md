# dotnet/WatsonWebserver

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/WatsonWebserver
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T16:07:15+00:00

## Project purpose

Watson is a simple, fast, async C# web server for building REST APIs and HTTP services with a unified programming model across HTTP/1.1, HTTP/2, and HTTP/3.

## Why this project is used

Watson is the fastest, easiest way to build scalable RESTful and WebSocket servers and services in C#.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Python, Batchfile, PowerShell, HTML, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Test.Aot/AotCreateUserRequest.cs, src/Test.Aot/AotJsonContext.cs, src/Test.Aot/AotTlsChainCheck.cs, src/Test.Aot/AotUnregistered.cs

## Setup and usage

- Quick Start: using System.Threading.Tasks;
- Quick Start: using WatsonWebserver;
- Quick Start: using WatsonWebserver.Core;
- Quick Start: public static void Main(string[] args)
- Quick Start: WebserverSettings settings = new WebserverSettings("127.0.0.1", 9000);
- Quick Start: Webserver server = new Webserver(settings, DefaultRoute);
- Quick Start: Console.WriteLine("Watson listening on http://127.0.0.1:9000");
- Quick Start: private static async Task DefaultRoute(HttpContextBase ctx)

## Limitations and caveats

- Current limitations: - WebSocket support is HTTP/1.1-only in the current implementation
- Current limitations: - WebSocketSettings.EnableHttp2 and EnableHttp3 are present for future protocol expansion and do not enable HTTP/2 or HTTP/3 websocket runtime support today
- Current limitations: - Server-side WebSocketSession does not expose the raw underlying System.Net.WebSockets.WebSocket publicly; the companion client package exposes raw ClientWebSocket access through WatsonWebSocketClient.RawSocket
- Current limitations: - Receive semantics are message-oriented and session-owned
- Current limitations: - Optional subprotocol negotiation support is not yet exposed as a public configuration surface
- Current limitations: See WEBSOCKETS_API.md for the focused WebSocket API guide and MIGRATING_FROM_WATSONWEBSOCKET.md for WatsonWebsocket migration guidance.

## Evidence and provenance

- README: https://github.com/dotnet/WatsonWebserver/blob/main/README.md
- README SHA: ae059cbc25aec97582dbdeb80e2bb721392e2049
- Manifests: src/Test.Docker/Dockerfile
- Sampled source files: src/Test.Aot/AotCreateUserRequest.cs, src/Test.Aot/AotJsonContext.cs, src/Test.Aot/AotTlsChainCheck.cs, src/Test.Aot/AotUnregistered.cs
- Git tree state: captured
- Evidence fingerprint: a9053d8b0c80da88f59122285ac714c523fe7199b252d554993874efcf7d8aa4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
