---
repository: redis/redis
url: https://github.com/redis/redis
category: databases-storage
subcategory: key-value-databases
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, LICENSE.txt, source/build layout and Redis data-type/search descriptions inspected
---

# redis/redis

**GitHub:** [https://github.com/redis/redis](https://github.com/redis/redis)  
**Category:** Databases and storage / in-memory data structure and query engine  
**Default branch:** `unstable`  
**Audit status:** Manual static review of the current development branch's feature set, build instructions and licensing notice. No Redis server, module set, cluster or benchmark was run.

## Technology stack

- **Core implementation:** C and C++ source with a native build system and bundled modules.
- **Build tooling:** Make-based build; current README's Redis 8.10+ build instructions refer to GCC/Clang, LLVM 21, CMake 3.25–3.31.6, Rust 1.94, OpenSSL and Python 3.
- **Data model:** Strings, hashes, lists, sets, sorted sets, JSON, arrays, time series, streams and additional module-provided structures.
- **Query capabilities:** Redis Search supports indexing for hash/JSON documents, vector and full-text search, geospatial search and aggregations.
- **License:** Redis 8.0+ source is tri-licensed under Redis Source Available License v2 (RSALv2), Server Side Public License v1 (SSPLv1) or GNU Affero General Public License v3 (AGPLv3), according to the root license notice. Redis 7.2 and prior releases remain BSD-3-Clause.

## Core features

- Provides an in-memory key-value/data-structure server for caching and low-latency application state.
- Supports strings, lists, sets, hashes, sorted sets, streams, transactions and scripting.
- Can act as a session store, queue/message broker, event store and time-series/document store.
- Redis Search provides secondary indexes and query capabilities for JSON/hash data, including vector, full-text and geospatial search.
- README positions Redis as a vector store for AI applications, including semantic caching, short-/long-term memory and RAG retrieval.
- Offers starter projects, client libraries, Docker images and self-managed/cloud-hosted options.

## Why and how it is useful

Redis is useful for low-latency caching, distributed sessions, queues, leaderboards, counters, rate limiting, event streams, search and vector retrieval. Its data structures and optional processing/query modules support application workloads beyond simple key-value lookup.

## Evidence and verification status

- [Upstream README](https://github.com/redis/redis/blob/unstable/README.md)
- [License and contribution notice](https://github.com/redis/redis/blob/unstable/LICENSE.txt)
- [Source tree](https://github.com/redis/redis/tree/unstable/src)
- [Redis documentation](https://redis.io/docs/)
- Verified: development branch, README capabilities, current build prerequisites and root license notice distinguishing Redis 8+ from 7.2-and-earlier releases.
- **Critical license caveat:** Redis 8.0+ is not BSD-only. The root license notice describes a tri-licensing model for new Redis code contributions: RSALv2, SSPLv1 or AGPLv3. Review the selected license and its restrictions before offering Redis functionality as a service or redistributing a modified build.
- **Historical license caveat:** Redis 7.2 and earlier releases remain under the BSD-3-Clause terms described in the repository's contribution/license notices. Do not apply the older license to current Redis 8+ source.
- **Branch caveat:** The inspected default branch is `unstable` and its source version header uses a development placeholder. It should not be treated as a tagged stable release.
- Not verified: runtime performance, cluster failover, module compatibility, persistence durability, security configuration or release stability.
