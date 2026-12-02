# intel/hyperscan

- Company: Intel (catalogue company association; configured GitHub-account mapping remains unverified)
- GitHub account: [intel](https://github.com/intel)
- Repository: https://github.com/intel/hyperscan
- Default branch inspected: master
- Repository ID: 42895929
- Audit status: manual_reviewed
- Manual review scope: README and CMakeLists.txt inspected; source implementation not reviewed; no build or tests executed.
- Confidence: medium

## Project purpose

Hyperscan is a high-performance multiple regular-expression matching library. It implements a standalone C API with syntax aligned to commonly used libpcre regular expressions.

## Why this project is used

It is designed for applications that need to match many regular expressions efficiently, including matching across streams of input; the README identifies deep-packet-inspection stacks as a typical use case.

## Core features

- **Multi-pattern matching:** Matches large sets of regular expressions concurrently; the README describes use with up to tens of thousands of expressions.
- **Stream matching:** Supports matching regular expressions across streams of data, not only isolated input buffers.
- **Regular-expression compatibility:** Follows the commonly used libpcre regular-expression syntax while exposing its own standalone C API.
- **Native library integration:** Provides a C API suitable for integration into other native applications and inspection stacks.

## Technology stack

- Languages: C and C++ are declared in the CMake project; Python is used by build configuration helpers.
- Build system: CMake; the project CMakeLists declares the native C/C++ project.
- Build dependencies: OpenSSL, Boost, Python interpreter and Ragel are referenced by the inspected CMake configuration.
- Runtime/API: standalone native library with a C API; exact supported OS/CPU matrix was not established from the inspected README.
- License: README identifies BSD licensing.

## Setup and usage

- README directs users to the Developer Reference Guide for building the library and using its API.
- CMakeLists configures a release-with-debug-info default when no build type is specified.

## Limitations and caveats

- The README says the master branch contains the most recent release and development for the next release occurs on develop; branch choice matters.
- The README does not provide a complete performance benchmark or current hardware support matrix.
- No compilation, functional test or performance benchmark was executed.

## Evidence and provenance

- Upstream README: https://github.com/intel/hyperscan/blob/master/README.md
- Build/dependency manifest: https://github.com/intel/hyperscan/blob/master/CMakeLists.txt
- Repository owner/name and default branch cross-checked against GitHub repository search results.
- This dossier records maintainer-documented capabilities. No source build, runtime execution, test suite, deployment, benchmark or security scan was performed.

## Company attribution note

The repository is published under the GitHub account shown above. The catalogue's company-account mapping CSV currently marks this account mapping as unverified; the dossier therefore preserves that caveat instead of presenting the corporate relationship as independently verified.
