# Tencent/rapidjson

- Company: Tencent
- GitHub account: [Tencent](https://github.com/Tencent)
- Mapping status: verified
- Repository: [Tencent/rapidjson](https://github.com/Tencent/rapidjson)
- Branch: master; repository ID: 17391973
- Latest commit inspected: 297637bc0a0f00dc504dbc1a47ebdaa577f8ae19
- Licence: MIT for main project with third-party exceptions
- Evidence state: manual static review completed
- Review scope: README, CMake, test configuration and licence inspected; no build/tests/benchmarks.

## Project overview

Header-only C++ JSON parser/generator with SAX and DOM APIs, Unicode handling, JSON Pointer, JSON Schema and optional SIMD features.

## Build and compatibility

CMake project version 1.1.0, minimum CMake 3.5; C++11 default, optional C++17/C++20. Documentation, examples and tests are enabled by default. GoogleTest test targets are created only when GTestSrc is found. GNU/Clang builds use native CPU optimization by default when not cross-compiling; review this flag for portable distribution binaries.

## Licence

The checked-in licence states MIT for the main project except third-party components, including BSD-licensed msinttypes and the JSON-licensed bin/jsonchecker. The licence file explains that excluding bin/jsonchecker avoids that JSON licence. GitHub's SPDX metadata is NOASSERTION.

## Evidence

- [README](https://github.com/Tencent/rapidjson/blob/master/readme.md)
- [CMake](https://github.com/Tencent/rapidjson/blob/master/CMakeLists.txt)
- [Test CMake](https://github.com/Tencent/rapidjson/blob/master/test/CMakeLists.txt)
- [Licence](https://github.com/Tencent/rapidjson/blob/master/license.txt)

Static README/build/licence review; no compile, tests, fuzzing or benchmark.
