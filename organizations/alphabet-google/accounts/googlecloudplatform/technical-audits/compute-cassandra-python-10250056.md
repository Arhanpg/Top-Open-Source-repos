# GoogleCloudPlatform/compute-cassandra-python

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/compute-cassandra-python
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:38:04+00:00

## Project purpose

This project is no longer actively developed or maintained.

## Why this project is used

Cassandra Cluster running on Google Compute Engine guideline

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: tools/common.py, tools/create_cluster.py, tools/destroy_cluster.py

## Setup and usage

- CQL: Getting Started: It's beyond the scope of this guide to create a real Cassandra schema,
- CQL: Getting Started: but here are a few commands that will demonstrate that your cluster is
- CQL: Getting Started: Start by SSH'ing into one of your cluster nodes, for example:
- CQL: Getting Started: $ gcutil ssh --zone us-central1-a cassnode-a-2
- CQL: Getting Started: Once logged in, fire up the included python-based CQL interpreter and create
- CQL: Getting Started: a demo keyspace. In the example below, a keyspace is created with the
- CQL: Getting Started: NetworkTopologyStrategy class with a data replication factor of 2 for each
- CQL: Getting Started: zone. A few informational commands show some the keyspace's properties and

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/compute-cassandra-python/blob/master/README.md
- README SHA: f3579085efc8bf0267144cde73cf3586b6109638
- Manifests: none
- Sampled source files: tools/common.py, tools/create_cluster.py, tools/destroy_cluster.py
- Git tree state: captured
- Evidence fingerprint: 1a5da5c5386ff82d346f10a5439e1d73b04881c9ddc5b4792bf39baf6be2a5b7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
