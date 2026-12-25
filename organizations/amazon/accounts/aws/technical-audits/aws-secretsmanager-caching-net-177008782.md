# aws/aws-secretsmanager-caching-net

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-secretsmanager-caching-net
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:17:52+00:00

## Project purpose

The AWS Secrets Manager caching client enables in-process caching of secrets for .NET applications.

## Why this project is used

The AWS Secrets Manager .NET caching client enables in-process caching of secrets for .NET applications.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Amazon.SecretsManager.Extensions.Caching/ISecretCacheHook.cs, src/Amazon.SecretsManager.Extensions.Caching/ISecretsManagerCache.cs, src/Amazon.SecretsManager.Extensions.Caching/SecretCacheConfiguration.cs, src/Amazon.SecretsManager.Extensions.Caching/SecretCacheItem.cs

## Setup and usage

- Getting Started: The following code sample demonstrates how to start using the caching client:
- Getting Started: using Amazon.SecretsManager.Extensions.Caching.SecretsManagerCache;
- Getting Started: namespace LambdaExample {
- Getting Started: public class CachingExample
- Getting Started: private SecretsManagerCache cache = new SecretsManagerCache();
- Getting Started: private const String MySecretName = "MySecret";
- Getting Started: public async Task FunctionHandlerAsync(String input, ILambdaContext context)
- Getting Started: String MySecret = await cache.GetSecretString(MySecretName);

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-secretsmanager-caching-net/blob/master/README.md
- README SHA: 8d396fa8e684ccecfd7beb4bc70bd8b5f8ab3ee8
- Manifests: none
- Sampled source files: src/Amazon.SecretsManager.Extensions.Caching/ISecretCacheHook.cs, src/Amazon.SecretsManager.Extensions.Caching/ISecretsManagerCache.cs, src/Amazon.SecretsManager.Extensions.Caching/SecretCacheConfiguration.cs, src/Amazon.SecretsManager.Extensions.Caching/SecretCacheItem.cs
- Git tree state: captured
- Evidence fingerprint: ff12a28d6a05b84af59f4f5d3ec175ef04e6107142890f35326389bc41fcda36

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
