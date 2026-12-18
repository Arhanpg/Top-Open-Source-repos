# NVIDIA/SOL-ExecBench

- Repository: https://github.com/NVIDIA/SOL-ExecBench
- Default branch / repository ID: main / 1173029243
- Stars at review: 356
- Licence: Apache-2.0
- Audit status: manual_reviewed
- Manual review date: 2026-12-18

## Project purpose

SOL-ExecBench (Speed-Of-Light ExecBench) is a GPU kernel evaluation framework for measuring custom kernel correctness and performance relative to a hardware roofline model.

## Core features

- Real-world kernel tasks across PyTorch, Triton, CUTLASS, cuDNN, CuTe DSL, cuTile and CUDA C++.
- Dataset and trace formats separating kernel Definition, workload, Solution and evaluation record.
- Correctness/performance evaluation and JSON/JSONL trace output.
- Benchmark options for warmup, iteration count, clock locking and reference comparisons.
- B200 roofline-based SOL-Score and public benchmark dataset/leaderboard.

## Technology and architecture

- Python 3.12+ package, Torch 2.9.0 and CUDA 13.1 bindings/tooling, including CUDA Tile 1.2.0 and CuPy CUDA 13.x.
- BenchmarkConfig defaults to 10 warmup runs and 50 iterations; validates warmups >=0 and iterations >0. GPU clock locking and reference benchmarking are opt-in.
- Trace schemas encode correctness, performance, environment and execution status; validators require status-appropriate correctness/performance fields and nonnegative metrics.
- Status values include incorrect-shape/dtype failures and explicit suspicious-execution statuses for monkey-patching, thread injection and lazy outputs.
- README says reference evaluation is disabled by default because a slow reference may take over an hour; official runs use B200 with locked 1500 MHz SM clocks.

## Benchmark integrity, reproducibility and security caveats

- Benchmark results depend on GPU architecture, clocks, CPU-side load, compiler/toolchain and workload. README notes approximately 5% run-to-run variance and up to 10% for many-small-kernel submissions.
- Dataset and trace files are external input; validate provenance and pin the Hugging Face dataset revision before controlled benchmark use.
- Benchmark kernels execute GPU code; run third-party submissions in an isolated environment with limited credentials and no production data.
- SECURITY.md routes vulnerability reports to NVIDIA PSIRT rather than public GitHub issues.
- No confirmed vulnerability was established by this selected static review.

## Evidence and review boundary

[README, benchmark controls and trace format](https://github.com/NVIDIA/SOL-ExecBench/blob/main/README.md); [Apache-2.0 LICENSE](https://github.com/NVIDIA/SOL-ExecBench/blob/main/LICENSE); [SECURITY.md](https://github.com/NVIDIA/SOL-ExecBench/blob/main/SECURITY.md); [pyproject.toml](https://github.com/NVIDIA/SOL-ExecBench/blob/main/pyproject.toml); [benchmark configuration validation](https://github.com/NVIDIA/SOL-ExecBench/blob/main/src/sol_execbench/core/bench/config/benchmark_config.py); [trace and evaluation schema](https://github.com/NVIDIA/SOL-ExecBench/blob/main/src/sol_execbench/core/data/trace.py).

No benchmark dataset download, third-party kernel execution, GPU run, performance measurement, clock lock or security test was performed.
