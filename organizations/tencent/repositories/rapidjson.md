# RapidJSON — Header-Only C++ JSON Parser and Generator

- **Company association:** Tencent (the README credits THL A29 Limited, a Tencent company, and Milo Yip)
- **Upstream:** [Tencent/rapidjson](https://github.com/Tencent/rapidjson)
- **Default branch inspected:** `master`
- **Review status:** Manual README and CMake review
- **License:** GitHub repository metadata reports `NOASSERTION`; inspect the repository's LICENSE file and distribution terms before reuse.
- **Evidence:** [README](https://github.com/Tencent/rapidjson/blob/master/readme.md) · [CMakeLists.txt](https://github.com/Tencent/rapidjson/blob/master/CMakeLists.txt)

## What the repository is about

RapidJSON is a fast JSON parser and generator for C++. It provides both SAX-style event parsing and a DOM-style document API. The README describes the library as self-contained, header-only and designed to use little memory.

## Why developers use it

C++ applications often need to parse JSON from files, network responses or configuration and then inspect, modify or generate JSON values. RapidJSON provides parsing, DOM manipulation, SAX processing and serialization without requiring a separate compiled runtime library.

## Core features documented upstream

1. **DOM API:** parse JSON into a document tree, access values, modify values and serialize the result.
2. **SAX API:** event-oriented JSON parsing and writing for streaming or lower-level processing.
3. **Header-only distribution:** README says applications can use the headers by adding the `include/rapidjson` directory to the include path.
4. **Unicode handling:** UTF-8, UTF-16 and UTF-32 (little/big endian) detection, validation and transcoding.
5. **Memory-conscious representation:** README describes compact value storage and a fast memory allocator.
6. **Optional SIMD acceleration:** SSE2/SSE4.2 acceleration is mentioned as optional.
7. **JSON Pointer and JSON Schema:** the README's v1.1 highlights list these capabilities.
8. **Relaxed JSON syntax:** README mentions optional support for comments, trailing commas and NaN/Infinity.
9. **C++ range-based iteration:** README lists C++11 range-based for support for arrays and objects.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Primary language | C++ |
| Distribution model | Header-only library |
| Build system | CMake |
| C++ standard | C++11 enabled by default in inspected CMake; optional C++17 and C++20 switches |
| Optional documentation | Doxygen |
| Optional tests | GoogleTest via third-party submodule or external installation |
| Optional diagnostics | AddressSanitizer and UndefinedBehaviorSanitizer build options |
| Optional package distribution | vcpkg installation is referenced by README |

## Compatibility and lifecycle caveats

The README lists tested older compiler/platform combinations, including Visual C++ 2008/2010/2013, GNU C++, Clang on macOS/iOS and Android NDK. That compatibility table is historical; it should not be treated as a current tested matrix for modern compilers and platforms. The README highlights release v1.1.0 (2016), so check current repository activity and release notes before choosing it for a new dependency.

## Practical fit

RapidJSON may suit C++ applications that want a header-only JSON parser/generator and need both DOM and SAX APIs, Unicode conversion or compact data structures. Benchmark results should be reproduced on the target hardware and compiler rather than inferred from the word “fast” in the project description.

## Review boundary

This brief is based on the upstream README and CMake configuration. No current compiler build, unit test or performance benchmark was run. The repository's licensing terms need direct confirmation because GitHub metadata reports `NOASSERTION`.

## Upstream references

- [Repository](https://github.com/Tencent/rapidjson)
- [README](https://github.com/Tencent/rapidjson/blob/master/readme.md)
- [CMake configuration](https://github.com/Tencent/rapidjson/blob/master/CMakeLists.txt)
- [Feature list](https://github.com/Tencent/rapidjson/blob/master/doc/features.md)
