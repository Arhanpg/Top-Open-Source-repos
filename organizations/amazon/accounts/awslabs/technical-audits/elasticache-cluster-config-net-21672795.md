# awslabs/elasticache-cluster-config-net

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/elasticache-cluster-config-net
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:35:44+00:00

## Project purpose

Amazon ElastiCache Cluster Configuration is an enhanced .NET library that supports connecting to an Amazon ElastiCache cluster for Auto Discovery. This client library is an extension built upon Enyim and is released under the Apache 2.0 License.

## Why this project is used

A configuration object for Enyim's MemcachedClient that enables the use of Amazon ElastiCache's Auto Discovery feature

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

Architecture is not interpreted in evidence-only mode. Sampled source files: Amazon.ElastiCacheCluster/ClusterClient.cs, Amazon.ElastiCacheCluster/ClusterConfigSettings.cs, Amazon.ElastiCacheCluster/ConfigurationPoller.cs, Amazon.ElastiCacheCluster/DiscoveryNode.cs

## Setup and usage

- Usage: To use Amazon ElastiCache with Auto Discovery, the ElastiCacheClusterConfig object must be passed to the MemcachedClient object. An ElastiCacheClusterConfig can be created from the App.config if there is a clusterclient section or you can pass a different section.
- Usage: var client = new MemcachedClient(new ElastiCacheClusterConfig());
- Usage: ElastiCacheClusterConfig can also be instantiated by providing it an AutoConfigSetup or simply provide the hostname and port like so:
- Usage: var client = new MemcachedClient(new ElastiCacheClusterConfig("hostname", 11211));
- Usage: Once instantiation occurs in this way, MemcachedClient can be used the same way as the Enyim Client. The only difference is a background process polls the cluster and updates nodes when changes occur.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/elasticache-cluster-config-net/blob/master/README.md
- README SHA: 0098f99b3c4be915ca49848b90f12f42f140cbcb
- Manifests: none
- Sampled source files: Amazon.ElastiCacheCluster/ClusterClient.cs, Amazon.ElastiCacheCluster/ClusterConfigSettings.cs, Amazon.ElastiCacheCluster/ConfigurationPoller.cs, Amazon.ElastiCacheCluster/DiscoveryNode.cs
- Git tree state: captured
- Evidence fingerprint: 4f4bed78a909c491904112e741cbfd5f596833294e7764cb67e3e86e5c678896

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
