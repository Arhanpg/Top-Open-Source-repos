# Azure/Microsoft.Azure.StackExchangeRedis

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Microsoft.Azure.StackExchangeRedis
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:28:03+00:00

## Project purpose

--- ArtifactType: nupkg Documentation: https://learn.microsoft.com/azure/azure-cache-for-redis Language: C# Tags: Redis,Cache,StackExchange.Redis,Microsoft,Azure ---

## Why this project is used

Azure-specific wrapper for the StackExchange.Redis client library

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

Architecture is not interpreted in evidence-only mode. Sampled source files: src/AuthenticationOptions.cs, src/AzureCacheForRedisConfiguration.cs, src/AzureManagedRedisConfiguration.cs, src/AzureRedis.cs

## Setup and usage

- Usage: See sample/Sample.cs for detailed examples of how to use the extension for all supported authentication scenarios.
- Usage: High level instructions:
- Usage: 1. Add a reference to the Microsoft.Azure.StackExchangeRedis NuGet package in your Redis client project.
- Usage: 2. In your Redis connection code, first create a ConfigurationOptions instance. You can use the .Parse() method to create an instance from a Redis connection string or the Redis host name alone.
- Usage: var configurationOptions = ConfigurationOptions.Parse($"{redisHostName}:{redisPort}");
- Usage: 3. Use one of the _ConfigureForAzure*_ extension methods supplied by this package to configure the authentication options:
- Usage: // DefaultAzureCredential
- Usage: await configurationOptions.ConfigureForAzureWithTokenCredentialAsync(new DefaultAzureCredential());

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/Microsoft.Azure.StackExchangeRedis/blob/main/README.md
- README SHA: 9d4494936b6bd8cb7e84053981cc64c1dc40c391
- Manifests: none
- Sampled source files: src/AuthenticationOptions.cs, src/AzureCacheForRedisConfiguration.cs, src/AzureManagedRedisConfiguration.cs, src/AzureRedis.cs
- Git tree state: captured
- Evidence fingerprint: 92aadedbed9d3fb704eee0fbce6be263ac5cd516df10bd853ed445ab3a056bea

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
