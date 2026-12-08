# baidu/sofa-pbrpc

- Company: Baidu
- Account: baidu
- Repository: https://github.com/baidu/sofa-pbrpc
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:46:00+00:00

## Project purpose

sofa-pbrpc ==========

## Why this project is used

A light-weight RPC implement of google protobuf RPC framework.

## Core features

- High performace.: High performace.
  - Evidence: README.md#Features
- Easy to use. Refer to sample code in './sample'.: Easy to use. Refer to sample code in './sample'.
  - Evidence: README.md#Features
- Supports sync call and async call. Refer to './sample/echo'.: Supports sync call and async call. Refer to './sample/echo'.
  - Evidence: README.md#Features
- Supports three level (service/method/request) timeout. Refer to './sample/timeout_sample'.: Supports three level (service/method/request) timeout. Refer to './sample/timeout_sample'.
  - Evidence: README.md#Features
- Supports transparent compression. Refer to './sample/compress_sample'.: Supports transparent compression. Refer to './sample/compress_sample'.
  - Evidence: README.md#Features
- Supports mock test. Refer to './sample/mock_sample'.: Supports mock test. Refer to './sample/mock_sample'.
  - Evidence: README.md#Features
- Supports network flow control.: Supports network flow control.
  - Evidence: README.md#Features
- Supports auto connecting and reconnecting.: Supports auto connecting and reconnecting.
  - Evidence: README.md#Features
- Supports keep alive time of idle connections.: Supports keep alive time of idle connections.
  - Evidence: README.md#Features
- Supports statistics for profiling.: Supports statistics for profiling.
  - Evidence: README.md#Features
- Supports multi-server load balance and fault tolerance.: Supports multi-server load balance and fault tolerance.
  - Evidence: README.md#Features
- Supports http protocol.: Supports http protocol.
  - Evidence: README.md#Features
- Provides web monitor.: Provides web monitor.
  - Evidence: README.md#Features
- Provides python client library.: Provides python client library.
  - Evidence: README.md#Features

## Technology stack

- Languages: C++, Python, Perl, Makefile, Shell, Starlark, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/compile_proto.sh, src/rapidjson/document.h, src/rapidjson/filestream.h, src/rapidjson/internal/pow10.h

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/baidu/sofa-pbrpc/blob/master/README.md
- README SHA: 002ea74bd53d7aec8c4592a2e6ef84735044494c
- Manifests: Makefile, python/setup.py, unit-test/Makefile, sample/compress_sample/Makefile, sample/echo/Makefile, sample/mock_sample/Makefile
- Sampled source files: src/compile_proto.sh, src/rapidjson/document.h, src/rapidjson/filestream.h, src/rapidjson/internal/pow10.h
- Git tree state: captured
- Evidence fingerprint: 0eff41ef158ef26cfe3bb02c4dda1b30e42e8101583a3d95931768289d48dd6f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
