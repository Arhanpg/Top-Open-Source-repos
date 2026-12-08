# microsoft/service-fabric-healer

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/service-fabric-healer](https://github.com/microsoft/service-fabric-healer)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/service-fabric-healer/blob/main/README.md)
- README blob SHA: 124e2a3c6bb941dc5d614e827301542c9d08ed80
- README bytes captured: 11593
- README truncated at capture limit: False
- Repository ID: 317649601
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Service Fabric Auto-Repair Service with Declarative Logic for Repair Policy Specification. Targets both Windows and Linux SF clusters.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:57:00+00:00

### Short excerpt (up to 300 words)

> To quickly learn how

### README headings

- FabricHealer 1.3.2 - NET8, SF Runtime 10.x and above.
- Service Fabric Auto-Repair Service with Declarative Logic for Repair Policy Specification.
- Build and run
- Deploy FabricHealer
- ARM Deployment
- PowerShell Deployment
- ./Build-FabricObserver -RuntimeId linux-x64
- FH can be deployed with a single instance or run on all nodes. Note that for certain repairs, it must be deployed to all nodes (InstanceCount = -1). If you employ Disk repair and/or System service process restarts, deploy with InstanceCount set to -1.
- Using FabricHealer
- Repair ephemeral port usage issue for application service process
- Ephemeral Ports - Number of ports in use for any SF service process belonging to the specified SF Application.
- Attempt the restart code package mitigation for the offending service if the number of ephemeral ports it has opened is greater than 5000.
- Maximum of 5 repairs within a 5 hour window.
- Repair memory usage issue for application service process
- Memory - Percent In Use for any SF service process belonging to the specified SF Application.
- Attempt the restart code package mitigation for the offending service if the percentage (of total) physical memory it is consuming is at or exceeding 70.
- Maximum of 3 repairs within a 30 minute window.
- Quickstart
- Operational Telemetry
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quickstart

> To quickly learn how

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C# | 749,737 |
| PowerShell | 17,601 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- FabricHealer.sln (capture: captured)
- FabricHealer/FabricHealer.csproj (capture: captured)
- FabricHealerProxy/FabricHealerProxy.csproj (capture: captured)
- FHTest/FHTest.csproj (capture: captured)
- SampleHealerPlugin/SampleHealerPlugin.csproj (capture: captured)
- TelemetryLib/TelemetryLib.csproj (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 22
- Forks at capture: 8
- Last updated: 2026-10-06T20:52:40Z
- Last pushed: 2026-12-02T00:21:42Z
- Topics: auto-mitigation, csharp, guan, linux, logic-programming, net6, service-fabric, windows

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/service-fabric-healer)
- [README](https://github.com/microsoft/service-fabric-healer/blob/main/README.md)
- [Issues](https://github.com/microsoft/service-fabric-healer/issues)
- [Releases](https://github.com/microsoft/service-fabric-healer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
