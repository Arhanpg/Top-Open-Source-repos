# Tencent/rapidjson

- Company/account: Tencent / [Tencent](https://github.com/Tencent)
- Repository: https://github.com/Tencent/rapidjson
- Branch: master; repository ID: 17391973
- Latest inspected commit: 297637bc0a0f00dc504dbc1a47ebdaa577f8ae19 (3 November 2026)
- Licence: MIT for main project with third-party exceptions
- Audit status: manual_reviewed
- Review scope: README, CMakeLists.txt, test CMake and licence inspected; no compile, tests, fuzzing or benchmarks.
- Confidence: high for static build/licence interpretation; medium for current compiler compatibility.

## Purpose and capabilities

RapidJSON is a header-only C++ JSON parser and generator with SAX event APIs and a DOM document API. README documents UTF-8/16/32 handling, JSON Pointer, JSON Schema, optional SIMD, memory-conscious data structures and optional relaxed JSON syntax.

## Build and portability

- CMake minimum 3.5; project version configured as 1.1.0.
- C++11 default; optional C++17/C++20.
- Docs, examples and tests default ON.
- test/CMakeLists.txt adds GoogleTest unit/performance targets only when GTestSrc is found.
- RAPIDJSON_ENABLE_INSTRUMENTATION_OPT defaults ON. GNU/Clang builds may add -march=native or -mcpu=native when not cross-compiling.

**Portability finding:** native CPU flags can produce binaries that are not compatible with older or different CPU generations. Choose a target baseline or disable RAPIDJSON_ENABLE_INSTRUMENTATION_OPT for portable release artifacts. This is a build portability concern, not a demonstrated vulnerability.

## Licence finding

GitHub reports SPDX NOASSERTION, but license.txt states MIT for the main source and binaries except enumerated third-party components. It identifies msinttypes under BSD and bin/jsonchecker under the JSON licence, with its additional use condition. The file states excluding bin/jsonchecker avoids that JSON licence. Preserve/review third-party terms when redistributing.

## Maintenance and limits

Repository is not archived; the latest inspected commit (3 November 2026) fixes integer overflow in Writer::WriteString for long strings. One commit does not establish complete vulnerability coverage. No build, tests, fuzzing, sanitizers, performance benchmark or dependency scan was run.

## Evidence

- [README](https://github.com/Tencent/rapidjson/blob/master/readme.md)
- [CMake](https://github.com/Tencent/rapidjson/blob/master/CMakeLists.txt)
- [Test CMake](https://github.com/Tencent/rapidjson/blob/master/test/CMakeLists.txt)
- [Licence](https://github.com/Tencent/rapidjson/blob/master/license.txt)
- [Latest inspected commit](https://github.com/Tencent/rapidjson/commit/297637bc0a0f00dc504dbc1a47ebdaa577f8ae19)

Static README, build, test-configuration and licence review only.
