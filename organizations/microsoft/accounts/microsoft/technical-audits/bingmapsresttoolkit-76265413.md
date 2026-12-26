# microsoft/BingMapsRESTToolkit

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/BingMapsRESTToolkit
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:12:20+00:00

## Project purpose

> [!WARNING] > **Bing Maps for Enterprise is deprecated and will be retired** > * Enterprise account customers can continue to use Bing Maps for Enterprise services **until June 30th, 2028**. > * Free (Basic) account customers can continue to use Bing Maps for Enterprise services until **June 30th, 2025**. > * To avoid service disruptions, all implementations using Bing Maps for Enterprise REST APIs and SDKs will need to be updated to use Azure Maps by the retirement date that applies to your Bing Maps for Enterprise account type. > * For migration documentation, please see Bing Maps Migration Overview. > * For more details on the retirement, see the announcement on the Bing Maps Blog.

## Why this project is used

This is a portable class library which makes it easy to access the Bing Maps REST services from .NET.

## Core features

- Uses HTTPS by default.: Uses HTTPS by default.
  - Evidence: README.md#Toolkit Features
- Implements the documented best practices for Bing Maps. For example, it automatically encodes query parameters. A commonly overlooked stepped which greatly redu: Implements the documented best practices for Bing Maps. For example, it automatically encodes query parameters. A commonly overlooked stepped which greatly reduces the chances of invalid queries being sent to the service.
  - Evidence: README.md#Toolkit Features
- Handles errors and rate limiting by catching exception and returning response with error message.: Handles errors and rate limiting by catching exception and returning response with error message.
  - Evidence: README.md#Toolkit Features
- Automatically determines when a POST request should be made instead of a GET request.: Automatically determines when a POST request should be made instead of a GET request.
  - Evidence: README.md#Toolkit Features
- Fast indexed lookups of Distance Matrix results.: Fast indexed lookups of Distance Matrix results.
  - Evidence: README.md#Toolkit Features
- Supports calculating driving, truck, walking and transit routes that have more than 25 waypoints.: Supports calculating driving, truck, walking and transit routes that have more than 25 waypoints.
  - Evidence: README.md#Toolkit Features
- **Travelling Salesmen** algorithms that tie into the distance matrix API documentation.: **Travelling Salesmen** algorithms that tie into the distance matrix API documentation.
  - Evidence: README.md#Toolkit Features
- **Truck routing based Distance Matricies** - The Bing Maps distance matric API does not support truck routing based matricies. This library adds support for thi: **Truck routing based Distance Matricies** - The Bing Maps distance matric API does not support truck routing based matricies. This library adds support for this by wrapping the truck routing API.
  - Evidence: README.md#Toolkit Features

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

Architecture is not interpreted in evidence-only mode. Sampled source files: Samples/Console/RESTToolkitTestConsoleApp.NetStandard/Program.cs, Samples/Console/RESTToolkitTestConsoleApp.NetStandard/Properties/AssemblyInfo.cs, Samples/Console/RESTToolkitTestConsoleApp/Program.cs, Samples/Console/RESTToolkitTestConsoleApp/Properties/AssemblyInfo.cs

## Setup and usage

No setup information established.

## Limitations and caveats

- Supported Platforms: * .NET Framework 4.5+
- Supported Platforms: * Universal Windows Platform (UWP)
- Supported Platforms: * Xamarin.iOS (Classic)

## Evidence and provenance

- README: https://github.com/microsoft/BingMapsRESTToolkit/blob/master/README.md
- README SHA: c14d2a6aaae3517fa0b8990492e287ff81207c0b
- Manifests: none
- Sampled source files: Samples/Console/RESTToolkitTestConsoleApp.NetStandard/Program.cs, Samples/Console/RESTToolkitTestConsoleApp.NetStandard/Properties/AssemblyInfo.cs, Samples/Console/RESTToolkitTestConsoleApp/Program.cs, Samples/Console/RESTToolkitTestConsoleApp/Properties/AssemblyInfo.cs
- Git tree state: captured
- Evidence fingerprint: 23f520ced3c13ef55eed7d454f1de0a909cce837c48af1475903c13f785164ca

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
