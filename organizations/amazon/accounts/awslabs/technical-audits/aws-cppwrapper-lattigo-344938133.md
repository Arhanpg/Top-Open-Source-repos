# awslabs/aws-cppwrapper-lattigo

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-cppwrapper-lattigo
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:52:57+00:00

## Project purpose

This library provides partial C++ bindings for the Lattigo v4.1.0 Go-lang homomorphic encryption library. This wrapper does not attempt to provide a bindings for all public Lattigo APIs, but new bindings are quite easy to add and PRs are welcome.

## Why this project is used

This library provides partial C++ bindings for the Lattigo v4.1.0 Go-lang homomorphic encryption library. This wrapper does not attempt to provide a bindings for all public Lattigo APIs, but new bindings are quite easy to add and PRs are welcome.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, C++, CMake, Shell, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/gowrapper/ckks/bootstrap.go, src/gowrapper/ckks/bootstrap_params.go, src/gowrapper/ckks/ciphertext.go, src/gowrapper/ckks/dckks.go

## Setup and usage

- Usage: This library uses the CMake build system. You can build the library by running
- Usage: cmake -Bbuild -GNinja
- Usage: If you are using clang, you may need to compile dependent libraries with -Wno-c99-extensions to suppress warnings in the cgo-generated header files.
- Usage: This library includes examples which matches some of the corresponding Lattigo examples as closely as possible.
- Usage: The examples can be run with
- Usage: cmake -Bbuild -GNinja -DLATTICPP_BUILD_EXAMPLES=ON
- Usage: ninja -Cbuild run_bootstrapexample
- Usage: ninja -Cbuild run_eulerexample

## Limitations and caveats

- Security: Lattigo is an experimental library and should only be used for research purposes. This wrapper directly calls Lattigo, and does not provide any additional security measures. Use it with care, for RESEARCH ONLY.
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-cppwrapper-lattigo/blob/main/README.md
- README SHA: 97009421bd678ad50b6169f60d1513f75737b26f
- Manifests: CMakeLists.txt, examples/CMakeLists.txt, src/CMakeLists.txt, src/gowrapper/CMakeLists.txt, src/gowrapper/go.mod, src/latticpp/CMakeLists.txt
- Sampled source files: src/gowrapper/ckks/bootstrap.go, src/gowrapper/ckks/bootstrap_params.go, src/gowrapper/ckks/ciphertext.go, src/gowrapper/ckks/dckks.go
- Git tree state: captured
- Evidence fingerprint: 5f8cc1344fe9ffb8d507518e462f11f99bc9bcb3b7103cd527b8c3a711714801

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
