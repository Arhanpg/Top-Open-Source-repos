# microsoft/service-fabric-yarp

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/service-fabric-yarp](https://github.com/microsoft/service-fabric-yarp)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/service-fabric-yarp/blob/main/README.md)
- README blob SHA: 1c99b73fe417e1f0bd40afa53cf40b0a1345cb61
- README bytes captured: 76625
- README truncated at capture limit: False
- Repository ID: 379396271
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

YARP integration with Service Fabric

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:00:12+00:00

### Short excerpt (up to 300 words)

> The fastest way to SFYarp sits between an **Service Fabric compatibility.** Service

### README headings

- ServiceFabricYarp (SFYarp) — reverse proxy for Service Fabric
- Table of Contents
- Background
- When to use SFYarp
- Migrating from the built-in reverse proxy
- Compatibility and limitations
- How it works
- Quickstart on Service Fabric managed cluster (SFMC)
- Deploying SFYarp
- Deploying via ARM (recommended for production)
- Deploying via PowerShell (dev/test only)
- Connect to your cluster (adjust for your auth model)
- Optionally remove a previous deployment
- Remove-ServiceFabricApplication -ApplicationName fabric:/YarpProxyApp -Force
- Unregister-ServiceFabricApplicationType -ApplicationTypeName YarpProxyAppType -ApplicationTypeVersion <version> -Force
- Configuring services with labels
- Supported labels
- URI format for addressing services
- Placement, sizing, and resource governance
- TLS and certificates
- SNI certificate selection
- Certificate naming (SAN/CN)
- Deploying certificates to nodes
- Private key ACLs (`<EndpointCertificate>` declaration)
- Extension ordering race on SFMC scale-out
- In-cluster service-to-service traffic
- Certificate rotation
- SFYarp-to-backend TLS
- L7 gateway integration
- Network lockdown (NSG and Service Tags)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quickstart on Service Fabric managed cluster (SFMC)

> The fastest way to

### Architecture and design: How it works

> SFYarp sits between an

### Limitations and security: Compatibility and limitations

> **Service Fabric compatibility.** Service

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C# | 680,592 |
| PowerShell | 17,862 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- YarpSF.sln (capture: captured)
- src/EchoService/EchoService.csproj (capture: captured)
- src/FabricDiscovery.Core/FabricDiscovery.Core.csproj (capture: captured)
- src/FabricDiscovery.Service/FabricDiscovery.Service.csproj (capture: captured)
- src/FabricUtil/FabricUtil.csproj (capture: captured)
- src/RemoteConfig.Client/RemoteConfig.Client.csproj (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 38
- Forks at capture: 8
- Last updated: 2026-10-19T17:52:20Z
- Last pushed: 2026-10-19T17:52:15Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/service-fabric-yarp)
- [README](https://github.com/microsoft/service-fabric-yarp/blob/main/README.md)
- [Issues](https://github.com/microsoft/service-fabric-yarp/issues)
- [Releases](https://github.com/microsoft/service-fabric-yarp/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
