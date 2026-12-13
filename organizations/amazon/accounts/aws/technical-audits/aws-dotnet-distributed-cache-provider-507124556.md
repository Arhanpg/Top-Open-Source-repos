# aws/aws-dotnet-distributed-cache-provider

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-dotnet-distributed-cache-provider
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:47:49+00:00

## Project purpose

The AWS .NET Distributed Cache Provider provides an implementation of the ASP.NET Core interface IDistributedCache backed by Amazon DynamoDB. A common use of an IDistributedCache implementation is to store ephemeral, non-critical session state data in ASP.NET Core applications.

## Why this project is used

An IDistributedCache implementation backed by Amazon DynamoDB.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: src/AWS.DistributedCacheProvider/DynamoDBDistributedCache.cs, src/AWS.DistributedCacheProvider/DynamoDBDistributedCacheException.cs, src/AWS.DistributedCacheProvider/DynamoDBDistributedCacheOptions.cs, src/AWS.DistributedCacheProvider/ExtensionMethods.cs

## Setup and usage

- Getting Started: Install the AWS.AspNetCore.DistributedCacheProvider package from NuGet.
- Getting Started: .NET uses dependency injection to provide services to different objects that rely on them. This library provides extensions to assist the user in injecting this implementation of IDistributedCache as a service for other objects to consume.

## Limitations and caveats

- Security: The AWS .NET Distributed Cache Provider relies on the AWS SDK for .NET for communicating with AWS. Refer to the security section in the AWS SDK for .NET Developer Guide for more information.
- Security: If you discover a potential security issue, refer to the security policy for reporting information.

## Evidence and provenance

- README: https://github.com/aws/aws-dotnet-distributed-cache-provider/blob/main/README.md
- README SHA: cb57c4fdb7b0a042ed9a340f01dcd9347f3b18bf
- Manifests: none
- Sampled source files: src/AWS.DistributedCacheProvider/DynamoDBDistributedCache.cs, src/AWS.DistributedCacheProvider/DynamoDBDistributedCacheException.cs, src/AWS.DistributedCacheProvider/DynamoDBDistributedCacheOptions.cs, src/AWS.DistributedCacheProvider/ExtensionMethods.cs
- Git tree state: captured
- Evidence fingerprint: f2ffcb580879124c3173f3b28a972cb1496899a0fd44c861b51312bc14ffbeb6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
