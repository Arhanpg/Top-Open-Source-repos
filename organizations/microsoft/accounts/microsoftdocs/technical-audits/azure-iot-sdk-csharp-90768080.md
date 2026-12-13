# MicrosoftDocs/azure-iot-sdk-csharp

- Company: Microsoft
- Account: MicrosoftDocs
- Repository: https://github.com/MicrosoftDocs/azure-iot-sdk-csharp
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:59:42+00:00

## Project purpose

This project has adopted the Microsoft Open Source Code of Conduct. For more information see the Code of Conduct FAQ or contact opencode@microsoft.com with any additional questions or comments.

## Why this project is used

A C# SDK for connecting devices to Microsoft Azure IoT services

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Batchfile, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: device/Microsoft.Azure.Devices.Client.NetMF/HttpClient_43/Common/Extensions/NetMFStringExtensions.cs, device/Microsoft.Azure.Devices.Client.NetMF/HttpClient_43/Common/Extensions/WebHeaderCollectionExtensions.cs, device/Microsoft.Azure.Devices.Client.NetMF/HttpClient_43/Common/NetMF.WebUtility.cs, device/Microsoft.Azure.Devices.Client.NetMF/HttpClient_43/Common/SHA.cs

## Setup and usage

No setup information established.

## Limitations and caveats

- OS platforms and hardware compatibility: Azure IoT device SDKs can be used with a broad range of OS platforms and devices. The minimum requirements are for the device platform to support the following:
- OS platforms and hardware compatibility: - Being capable of establishing an IP connection: only IP-capable devices can communicate directly with Azure IoT Hub.
- OS platforms and hardware compatibility: - Support TLS: required to establish a secure communication channel with Azure IoT Hub.
- OS platforms and hardware compatibility: - Support SHA-256: necessary to generate the secure token for authenticating the device with the service.
- OS platforms and hardware compatibility: - Have a Real Time Clock or implement code to connect to an NTP server: necessary for both establishing the TLS connection and generating the secure token for authentication.
- OS platforms and hardware compatibility: - Having at least 64KB of RAM: the memory footprint of the SDK depends on the SDK and protocol used as well as the platform targeted. The smallest footprint is achieved using the C SDK targeting microcontrollers.
- OS platforms and hardware compatibility: You can find an exhaustive list of the OS platforms the various SDKs have been tested against in the Azure Certified for IoT device catalog. Note that you might still be able to use the SDKs on OS and hardware platforms that are not listed on this page: all the SDKs are open sourced and designed to be portable. If you have suggestions, feedback or 

## Evidence and provenance

- README: https://github.com/MicrosoftDocs/azure-iot-sdk-csharp/blob/master/readme.md
- README SHA: 594dd86074141ce2cb66d24a056810739d72d5cd
- Manifests: none
- Sampled source files: device/Microsoft.Azure.Devices.Client.NetMF/HttpClient_43/Common/Extensions/NetMFStringExtensions.cs, device/Microsoft.Azure.Devices.Client.NetMF/HttpClient_43/Common/Extensions/WebHeaderCollectionExtensions.cs, device/Microsoft.Azure.Devices.Client.NetMF/HttpClient_43/Common/NetMF.WebUtility.cs, device/Microsoft.Azure.Devices.Client.NetMF/HttpClient_43/Common/SHA.cs
- Git tree state: captured
- Evidence fingerprint: 4f9b81d267f7b6e2301e4515b278f32e3215ab5c535ec506b8f1ffc05875113d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
