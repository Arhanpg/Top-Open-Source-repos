# Tencent/sqlcipher

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/sqlcipher
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:53:01+00:00

## Project purpose

SQLCipher extends the SQLite database library to add security enhancements that make it more suitable for encrypted local data storage such as on-the-fly encryption, tamper evidence, and key derivation. Based on SQLite, SQLCipher closely tracks SQLite and periodically integrates stable SQLite release features.

## Why this project is used

SQLCipher is an SQLite extension that provides 256 bit AES encryption of database files.

## Core features

- Fast performance with as little as 5-15% overhead for encryption on many operations: Fast performance with as little as 5-15% overhead for encryption on many operations
  - Evidence: README.md#Features
- 100% of data in the database file is encrypted: 100% of data in the database file is encrypted
  - Evidence: README.md#Features
- Good security practices (CBC mode, HMAC, key derivation): Good security practices (CBC mode, HMAC, key derivation)
  - Evidence: README.md#Features
- Zero-configuration and application level cryptography: Zero-configuration and application level cryptography
  - Evidence: README.md#Features
- Algorithms provided by the peer reviewed OpenSSL crypto library.: Algorithms provided by the peer reviewed OpenSSL crypto library.
  - Evidence: README.md#Features
- Configurable crypto providers: Configurable crypto providers
  - Evidence: README.md#Features

## Technology stack

- Languages: C, Tcl, Shell, M4, Makefile, C++, Yacc, Batchfile, C#, Roff, Ruby, Objective-C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/alter.c, src/analyze.c, src/attach.c, src/auth.c

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/sqlcipher/blob/master/README.md
- README SHA: 28bf75de3ac78e1705aa0c8436679ec23ddb1900
- Manifests: ext/lsm1/Makefile
- Sampled source files: src/alter.c, src/analyze.c, src/attach.c, src/auth.c
- Git tree state: captured
- Evidence fingerprint: c428c4c3c0db05feaf8336ef8b955c5e72b5e5efef9e22f0ff7400d0994acc0b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
