# RapidJSON — Header-Only C++ JSON Parser and Generator

- Company association: Tencent (README credits THL A29 Limited, a Tencent company, and Milo Yip)
- Upstream: [Tencent/rapidjson](https://github.com/Tencent/rapidjson)
- Branch: master
- Latest inspected commit: 297637bc0a0f00dc504dbc1a47ebdaa577f8ae19 (3 November 2026)
- Current review: README, CMake, test configuration and licence inspected
- Licence: MIT for main project source/binaries except listed third-party components.

## What the repository is about

RapidJSON is a fast, header-only C++ JSON parser/generator with SAX-style streaming and DOM document APIs. README documents Unicode encoding detection/transcoding, JSON Pointer, JSON Schema, optional SIMD and a compact memory-oriented representation.

## Build configuration

- CMake 3.5 minimum; project version configured as 1.1.0.
- C++11 default; optional C++17 and C++20.
- Documentation, examples and tests default ON.
- GoogleTest unit/performance targets are only added if GTestSrc is found.
- GNU/Clang builds enable RAPIDJSON_ENABLE_INSTRUMENTATION_OPT by default; native -march/-mcpu flags can make binaries specific to the build CPU. Choose an explicit CPU baseline or disable this option for portable redistribution.

## Licence and redistribution

GitHub reports SPDX NOASSERTION. Checked-in license.txt says MIT for the main project except for enumerated third-party components, including msinttypes (BSD) and bin/jsonchecker (JSON licence with an additional condition). The licence file says excluding bin/jsonchecker avoids the JSON licence. Preserve the applicable third-party notices.

## Practical fit and limitations

Useful for C++ applications requiring header-only JSON parsing/generation and SAX/DOM APIs. The README's compatibility table is historical and needs current verification. No compiler build, unit/performance test, fuzzing, benchmark or dependency/security scan was run.
