# triton-inference-server/python_backend

- Company/account: NVIDIA / triton-inference-server (official-project-linked account)
- Repository: https://github.com/triton-inference-server/python_backend
- Branch: main; repository ID: 291857462
- Current upstream head inspected: `87a5caa2aefc88b4ff63c9c58dcea0a2fb9dc2d7` (2026-12-17)
- Licence: BSD-3-Clause
- Audit status: manual_reviewed
- Scope: README, licence, build configuration, shared-memory manager and Python backend stub launcher.
- Confidence: medium; static review of selected process and shared-memory code.

## Purpose and execution model

The Python backend enables Triton to serve models written in Python without writing a custom C++ backend. Its README documents model lifecycle callbacks (`auto_complete_config`, `initialize`, `execute`, `finalize`), ordinary and decoupled response modes, request cancellation, model loading, GPU interoperability and custom Python execution environments.

The C++ launcher derives the model file path from the configured model repository, version and optional `default_model_filename`, then starts a separate backend stub process. On POSIX it uses `fork` followed by `execv` or `execve`; a custom execution environment supplies a separate process environment. This is useful process separation for Python runtime isolation and lifecycle management, but the inspected launcher does not show a privilege drop, container boundary or OS sandbox around model code. Treat model repository files and custom execution environments as executable, trusted deployment inputs.

## Shared-memory boundary

The parent/stub IPC uses Boost.Interprocess shared memory. The inspected creator sets permissions to `S_IRUSR | S_IWUSR | S_IRGRP` (owner read/write and group read-only), creates the shared region and maps it read/write for backend communication. The child opens the named region with read/write access. This is an internal IPC mechanism; the client shared-memory option for Triton's public API does not disable it.

Operators should run Triton with a dedicated OS identity, isolate container/process namespaces and shared-memory namespaces, and avoid placing untrusted users in the server process's group. Ensure host `/dev/shm` sizing is sufficient for the configured model instances; the source reports that each Python backend model instance needs at least 1 MiB of shared memory and the container `--shm-size` may need adjustment.

## Operational and security recommendations

- Keep the model repository writable only by trusted deployment/build identities; do not allow arbitrary clients to add or modify Python model files.
- Treat model loading/unloading and custom Python environments as privileged administrative actions.
- Place Triton behind the network boundary described in the paired Triton server audit; use TLS/authentication and restrict management APIs.
- Apply OS/container controls independently of the backend child process. A subprocess alone is not a security sandbox.
- Monitor shared-memory capacity and stub lifecycle failures; resource exhaustion can affect all co-located model instances.

## Licence and verification boundary

The repository README and licence identify BSD-3-Clause. The inspected CMake and source files demonstrate how the stub and shared-memory IPC are built and launched; tests were not executed.

No CMake build, Python model launch, container execution, IPC stress test, shared-memory permission test, benchmark, sandbox validation or vulnerability scan was run.

## Evidence

- [README and Python model lifecycle](https://github.com/triton-inference-server/python_backend/blob/main/README.md)
- [BSD-3-Clause licence](https://github.com/triton-inference-server/python_backend/blob/main/LICENSE)
- [Build configuration](https://github.com/triton-inference-server/python_backend/blob/main/CMakeLists.txt)
- [Shared-memory region creation and permissions](https://github.com/triton-inference-server/python_backend/blob/main/src/shm_manager.cc)
- [Stub launcher and child process creation](https://github.com/triton-inference-server/python_backend/blob/main/src/stub_launcher.cc)

Static README, licence, build-config and selected process/IPC source review only; no runtime verification.
