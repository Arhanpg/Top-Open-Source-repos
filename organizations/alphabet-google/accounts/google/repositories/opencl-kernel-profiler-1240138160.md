# google/opencl-kernel-profiler

- Company: Alphabet (Google)
- GitHub account: [https://github.com/google](https://github.com/google)
- Mapping status: verified
- Repository: [google/opencl-kernel-profiler](https://github.com/google/opencl-kernel-profiler)
- Default branch: main
- README: [Open upstream README](https://github.com/google/opencl-kernel-profiler/blob/main/README.md)
- README blob SHA: c9f35398eafed29e1a8684c0c4d4b72e8ad285e4
- README bytes captured: 11543
- README truncated at capture limit: False
- Repository ID: 1240138160
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Perfetto-based profiler for OpenCL kernel

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T12:54:53+00:00

### Short excerpt (up to 300 words)

> The layer intercepts OpenCL opencl-kernel-profiler depends on the

### README headings

- OpenCL Kernel Profiler
- Legal
- Dependencies
- Building
- Build Options
- Running with OpenCL Kernel Profiler
- On ChromeOS
- On Android
- Environment Variables
- Using the Trace
- Trace Extraction and Replay (`clkp-extractor` & `clkp-runner`)
- `clkp-extractor`
- List all recorded kernel dispatches and command buffer executions in a trace
- Extract all OpenCL events into a compact trace
- Extract a specific dispatch window [start_dispatch, end_dispatch]
- `clkp-runner`
- Replay a trace with 5 warmup iterations and 20 measured iterations
- Report profiling statistics per dispatch_id instead of aggregating by target
- Dumping Kernel Sources to Disk
- How it Works

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How it Works

> The layer intercepts OpenCL

### Technology and requirements: Dependencies

> opencl-kernel-profiler depends on the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C++ | 279,294 |
| C | 7,432 |
| Shell | 6,292 |
| CMake | 5,237 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- CMakeLists.txt (capture: captured)
- tests/CMakeLists.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-05T14:50:57Z
- Last pushed: 2026-11-27T02:14:01Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/google/opencl-kernel-profiler)
- [README](https://github.com/google/opencl-kernel-profiler/blob/main/README.md)
- [Issues](https://github.com/google/opencl-kernel-profiler/issues)
- [Releases](https://github.com/google/opencl-kernel-profiler/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
