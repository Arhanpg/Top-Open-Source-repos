# Tencent/TenDBCluster-TSpider

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/TenDBCluster-TSpider
- Default branch: tspider3.7
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:57:48+00:00

## Project purpose

TenDB Cluster is a MySQL distributed relational database solution developed and maintained by Tencent Game CROS DBA team. It consists of three core components: TSpider, TenDB and Tdbctl.

## Why this project is used

TSpider is the proxy node of TenDB Cluster.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, C, Perl, Yacc, HTML, Shell, Roff, CMake, BitBake, Objective-C, Pascal, M4, Java, Makefile, Batchfile, Puppet, SWIG, DTrace, XS, Lex, Ruby, JavaScript, Scilab, POV-Ray SDL, PHP, Raku, NASL, ReScript, Assembly
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: dbug/main.c, extra/yassl/src/buffer.cpp, extra/yassl/src/cert_wrapper.cpp, extra/yassl/src/crypto_wrapper.cpp

## Setup and usage

- Quick Start: More detail see chapter: Quick Deployment With Docker Compose

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/TenDBCluster-TSpider/blob/tspider3.7/README.md
- README SHA: da0cb3c5f1dd33e261303f4e45df7895516c6eb5
- Manifests: CMakeLists.txt, client/CMakeLists.txt, dbug/CMakeLists.txt, extra/CMakeLists.txt, include/CMakeLists.txt, libmariadb/CMakeLists.txt
- Sampled source files: dbug/main.c, extra/yassl/src/buffer.cpp, extra/yassl/src/cert_wrapper.cpp, extra/yassl/src/crypto_wrapper.cpp
- Git tree state: captured
- Evidence fingerprint: 9ac74b731153c81d34b71e36feafe1ca1a5485e1d9b256c929e3dd226ce117aa

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
