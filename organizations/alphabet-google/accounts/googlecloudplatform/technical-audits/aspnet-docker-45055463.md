# GoogleCloudPlatform/aspnet-docker

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/aspnet-docker
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:43:50+00:00

## Project purpose

This repo containes the definition of the Docker images for the .NET runtime to be able to run ASP.NET Core apps on App Engine Flexible environment as well as the runtime builder which will generate the necessary Dockerfile to build ASP.NET Core apps pushed to App Engine Flex.

## Why this project is used

This repo containes the definition of the Docker images for the .NET runtime to be able to run ASP.NET Core apps on App Engine Flexible environment as well as the runtime builder which will generate the necessary Dockerfile to build ASP.NET Core apps pushed to App Engine Flex.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, C#, Dockerfile, Python, NASL
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: builder/src/prepare_project.py, runtimes/versions/aspnetcore-1.0/functional_tests/app/Program.cs, runtimes/versions/aspnetcore-1.1/functional_tests/app/Program.cs, runtimes/versions/aspnetcore-2.0/functional_tests/app/Program.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/aspnet-docker/blob/master/README.md
- README SHA: ea46e27d377243fbe3a7bc9d35d609732652aa8c
- Manifests: builder/functional_tests_validator/Dockerfile, builder/src/Dockerfile, runtimes/dockerfile_generator/Dockerfile, runtimes/versions/aspnetcore-1.0/image/Dockerfile, runtimes/versions/aspnetcore-1.1/image/Dockerfile, runtimes/versions/aspnetcore-2.0/image/Dockerfile
- Sampled source files: builder/src/prepare_project.py, runtimes/versions/aspnetcore-1.0/functional_tests/app/Program.cs, runtimes/versions/aspnetcore-1.1/functional_tests/app/Program.cs, runtimes/versions/aspnetcore-2.0/functional_tests/app/Program.cs
- Git tree state: captured
- Evidence fingerprint: 7f56143606cbe5299dcd97b3c95777e76502e7571f5fe9a1e25da49375d297fb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
