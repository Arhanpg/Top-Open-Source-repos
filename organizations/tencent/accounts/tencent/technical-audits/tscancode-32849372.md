# Tencent/TscanCode

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/TscanCode
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:34:10+00:00

## Project purpose

Tencent is pleased to support the open source community by making TscanCode available.

## Why this project is used

A static code analyzer for C++, C#, Lua

## Core features

- lua crash fix and more useful checkers: lua crash fix and more useful checkers
  - Evidence: README.md#Highlights in v2.15.02 (2022-04-28)
- lua5.4 support: lua5.4 support
  - Evidence: README.md#Highlights in v2.15.01 (2022-01-19)
- a lot of bugfixes and new features: a lot of bugfixes and new features
  - Evidence: README.md#Highlights in v2.15.01 (2022-01-19)
- Rule Package was released on GUI, easier for rule customization;: Rule Package was released on GUI, easier for rule customization;
  - Evidence: README.md#Highlights in v2.14.24 (2018-02-24)
- GUI supports marking false-positive errors now.: GUI supports marking false-positive errors now.
  - Evidence: README.md#Highlights in v2.14.24 (2018-02-24)

## Technology stack

- Languages: C++, Makefile, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: trunk/cli/main.cpp, trunk/lib/astutils.cpp, trunk/lib/astutils.h, trunk/lib/check.cpp

## Setup and usage

- Usage at a glance: This simple example contains a potential null pointer defect. Checking if p is null indicates that p might be null, so dereferencing p *p is not safe outside the if-scope.
- Usage at a glance: printf("p is null!");
- Usage at a glance: printf("p is %d", *p);
- Usage at a glance: ./tscancode --xml func.cpp 2>result.xml
- Usage at a glance: Error list, result.xml:
- Usage at a glance: <error file="func.cpp" line="7" id="nullpointer" subid="dereferenceAfterCheck" severity="error"
- Usage at a glance: msg="Comparing [p] to null at line 3 implies [p] might be null. Dereferencing null pointer [p]." />
- Usage at a glance: There are more examples:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/TscanCode/blob/master/README.md
- README SHA: a71757169a5ba541eef270910e743ad0b468bcdd
- Manifests: trunk/Makefile
- Sampled source files: trunk/cli/main.cpp, trunk/lib/astutils.cpp, trunk/lib/astutils.h, trunk/lib/check.cpp
- Git tree state: captured
- Evidence fingerprint: 7e8aac97e19f9f39aea853e49aaf7f0c3c5397b3c596b00f85cda800148980ff

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
