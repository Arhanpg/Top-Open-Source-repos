# NVIDIA/aerial-cuda-accelerated-ran

- Repository: https://github.com/NVIDIA/aerial-cuda-accelerated-ran
- Default branch / repository ID: main / 1080750691
- Stars at review: 828
- Licence: Apache-2.0 for root repository source. The LICENSE explicitly says NGC Aerial containers and downloaded NVIDIA/third-party components have separate terms and acknowledgements.
- Audit status: manual_reviewed
- Manual review date: 2026-12-18

## Project purpose

NVIDIA Aerial CUDA-Accelerated RAN is an open-source SDK for building AI-native 5G/6G radio-access-network software, including physical-layer, MAC and fronthaul/reference workflows on NVIDIA accelerated computing platforms.

## Core features

- cuPHY GPU physical-layer processing for 5G NR: channel coding, modulation/demodulation, MIMO and channel estimation.
- cuMAC accelerated Layer-2 scheduling and multi-cell examples.
- O-RAN fronthaul driver and radio-unit emulator/reference paths.
- pyAerial Python bindings and ML/research integrations with frameworks such as TensorFlow and Sionna.
- MATLAB-based 5G waveform generation and test-vector material.

## Technology and architecture

- Large C++20/CUDA 17/CMake SDK with CUDA architecture selection, multiple CMake subprojects, Python components, MATLAB reference code, container recipes and deployment utilities.
- Root CMake requires CMake 3.25 and fails early unless a supported toolchain file is provided (native, x86-64 or Grace cross-compilation examples). Default CUDA architectures in the root build are 80-real and 90-real unless overridden.
- The selected standalone E3 agent YAML parser validates mapping shape, rejects unknown keys, validates scalar conversions, requires non-zero ports and row depths, constrains the TDD pattern to D/S/U with at least one uplink slot, checks SRS periodicity against slot length, and ensures configured cells fit in the smallest ring depth.
- Replay mode additionally checks that the configured trace path points to a readable regular file. These checks apply to the sampled standalone parser; they should not be generalized to every configuration parser across the repository.

## Security, licence and deployment caveats

- The source repo is Apache-2.0, but container images and bundled/downloaded vendor/third-party components are covered by separate acknowledgement and licence terms. Inspect these before redistribution or commercial deployment.
- This is a hardware/platform-specific SDK requiring supported GPU architecture, NIC/fronthaul interfaces, timing configuration and an NVIDIA Aerial deployment environment. A successful source-level review does not validate 3GPP/O-RAN conformance or real-time telecom behavior.
- The repository SECURITY.md directs reports to NVIDIA PSIRT rather than public GitHub issues.
- Treat YAML, trace, test-vector and network-interface configuration as deployment-critical inputs; use reviewed configurations and restrict write access to them.
- No confirmed vulnerability was established by this selected static review.

## Evidence and review boundary

- [README](https://github.com/NVIDIA/aerial-cuda-accelerated-ran/blob/main/README.md)
- [Apache-2.0 LICENSE and third-party terms note](https://github.com/NVIDIA/aerial-cuda-accelerated-ran/blob/main/LICENSE)
- [SECURITY.md](https://github.com/NVIDIA/aerial-cuda-accelerated-ran/blob/main/SECURITY.md)
- [Root CMake/toolchain setup](https://github.com/NVIDIA/aerial-cuda-accelerated-ran/blob/main/CMakeLists.txt)
- [Standalone E3 YAML configuration validation](https://github.com/NVIDIA/aerial-cuda-accelerated-ran/blob/main/cuPHY-CP/e3agent-standalone/src/config.cpp)
- [Synthetic E3 buffer setup](https://github.com/NVIDIA/aerial-cuda-accelerated-ran/blob/main/cuPHY-CP/e3agent-standalone/src/synth.cpp)
- [RU emulator YAML configuration parser](https://github.com/NVIDIA/aerial-cuda-accelerated-ran/blob/main/cuPHY-CP/ru-emulator/ru_emulator/config_parser.cpp)
- [cuMAC-CP configuration mapping](https://github.com/NVIDIA/aerial-cuda-accelerated-ran/blob/main/cuMAC-CP/src/cumac_cp_configs.cpp)

No CMake configure/build, GPU run, NIC/fronthaul test, simulator launch, Kubernetes/container deployment, 3GPP conformance test, load test or security assessment was performed.
