# NVBench — CUDA Kernel Benchmarking Library

- **Company association:** NVIDIA
- **Upstream:** [NVIDIA/nvbench](https://github.com/NVIDIA/nvbench)
- **Default branch inspected:** `main`
- **Review status:** Manual README and CMake review
- **License:** Apache-2.0 with LLVM exceptions
- **Evidence:** [README](https://github.com/NVIDIA/nvbench/blob/main/README.md) · [CMakeLists.txt](https://github.com/NVIDIA/nvbench/blob/main/CMakeLists.txt)

## What the repository is about

NVBench is a C++17 library designed to simplify benchmarking CUDA kernels. It provides benchmark registration, configurable parameter axes, measurement modes and result reporting.

The README describes the project as work in progress and warns that its contents are subject to change.

## Why CUDA developers use it

Kernel tuning requires repeated measurements across input sizes, launch settings and other parameters. NVBench offers a consistent benchmark harness for measuring a single host-side critical region and comparing kernel configurations for regression testing and tuning.

## Core features documented upstream

1. **Parameter sweeps:** dynamic numeric/string parameters and static type axes for exploring a benchmark's configuration space.
2. **Runtime customization:** command-line controls for redefining parameter axes, selecting CUDA devices, locking GPU clocks on supported hardware and selecting output formats.
3. **Throughput calculations:** reports item throughput (elements/second) and global memory bandwidth usage.
4. **Multiple output formats:** Markdown is the default; CSV is also supported.
5. **Manual timer mode:** benchmark implementations can explicitly start and stop a timer.
6. **Cold measurements:** individual runs with a clean device L2 cache; reports GPU and CPU times.
7. **Batch measurements:** executes a benchmark repeatedly and reports average execution time.
8. **CPU-only measurement mode:** supports host-side execution timing for non-GPU benchmarks, but is not intended for CPU microbenchmarking.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Main language | C++17 |
| GPU language/toolchain | CUDA C++ and NVCC |
| Build system | CMake (README requires >3.30.4) |
| CUDA toolkit | 12.0 and above according to README |
| Host compilers listed | g++ 7–14; clang++ 14–19 |
| CMake integration | CUDA Toolkit, optional NVML and CUPTI |
| Test/build controls | CMake options for testing, device testing, examples and executables |

## Scope and limitations

NVBench measures the CPU and CUDA GPU execution time of a single host-side critical region per benchmark. The README positions it for regression testing and parameter tuning of individual kernels, not end-to-end performance analysis of complete applications. For the latter, it recommends NVIDIA Nsight tools. The README also says CPU-only mode is not optimized for microbenchmarks.

## Practical fit

NVBench is appropriate for CUDA developers, library maintainers and performance engineers who want to compare kernel configurations and track low-level performance changes.

## Review boundary

This brief is based on the upstream README and CMake configuration. No CUDA benchmark executable was built or run; benchmark measurements in the README were not independently reproduced.

## Upstream references

- [Repository](https://github.com/NVIDIA/nvbench)
- [README](https://github.com/NVIDIA/nvbench/blob/main/README.md)
- [CMake configuration](https://github.com/NVIDIA/nvbench/blob/main/CMakeLists.txt)
