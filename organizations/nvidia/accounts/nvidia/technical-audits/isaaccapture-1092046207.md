# NVIDIA/IsaacCapture

- Repository: https://github.com/NVIDIA/IsaacCapture
- Default branch / repository ID: main / 1092046207
- Stars at review: 470
- Licence: Apache-2.0 for core source; EgoPost model materials are separately licensed under OpenMDW-1.1, with separate rights-clearance responsibilities.
- Audit status: manual_reviewed
- Manual review date: 2026-12-18

## Project purpose

IsaacCapture is shared infrastructure for collecting human and robot demonstration data. It combines Isaac Teleop for robot-in-the-loop capture with an Ego Pipeline for human/egocentric capture and post-processing, sharing device plugins, retargeters and data utilities.

## Core features

- Teleoperation sessions, remote assist and camera streaming for robot demonstrations.
- Human/egocentric video capture and pose reconstruction/post-processing.
- Device plugins, retargeters, calibration and synchronized capture streams.
- Dataset quality tooling, gate configuration and episode evaluation.
- Conversion into LeRobot v2.1-style Parquet datasets with metadata, diagnostics and content-addressed cached artifacts.

## Technology and architecture

- Python 3.11+, C++ and TypeScript; CMake/scikit-build-core packaging with CMake >=3.27 and NumPy >=2.0 for the Python build path.
- Gate configuration is schema-driven: unknown settings are rejected, referenced files must resolve inside the benchmark directory, and transitive assets are SHA-256 digested into the effective gate configuration.
- Dataset identity is frozen from episode IDs, revisions and shard IDs. Gate results are checked against pinned criterion versions and matching episode/reader/profile identities.
- Conversion writer refuses to replace an existing output directory, creates a staging directory, writes Parquet and metadata, reads back its own data for validation and renames staging into the final dataset path.
- Conversion cache keys include artifact identity and gate settings and publishes NPZ data with an atomic rename. Cache loading uses NumPy with allow_pickle=False.
- The Ego Capture WebSocket server defaults to 127.0.0.1:8082. It caps accepted client control messages at 64 KiB, has bounded queues and shutdown deadlines, and rejects browser-origin requests with origins=[None]. The source explicitly says this origin filter is not authentication.

## Security, licensing and deployment caveats

- The default loopback bind is the primary server boundary. If an operator exposes the capture WebSocket on a non-loopback interface, network controls, authentication and TLS must be added; a non-browser client can omit or spoof Origin.
- The server's optional LiveKit delivery check requires wss:// for non-loopback URLs because it sends a viewer token to the room endpoint; network checks are opt-in and return time-bounded observations, not a lasting guarantee.
- Core source is Apache-2.0, but the README marks the EgoPost model materials under OpenMDW-1.1. That agreement covers model materials/artifacts and places responsibility on the user to clear rights of other persons and obtain required permissions.
- SECURITY.md records an accepted same-origin trade-off: documentation previews built from fork pull requests are published under the project's GitHub Pages origin after checks that revalidate repository/head/branch/commit. Treat the content as untrusted when viewing or linking previews; the repo acknowledges the origin-sharing risk.
- No confirmed vulnerability was established by this selected static review.

## Evidence and review boundary

- [README and licence scopes](https://github.com/NVIDIA/IsaacCapture/blob/main/README.md)
- [Apache-2.0 core LICENSE](https://github.com/NVIDIA/IsaacCapture/blob/main/LICENSE.md)
- [OpenMDW-1.1 model-materials terms](https://github.com/NVIDIA/IsaacCapture/blob/main/LICENSES/LicenseRef-OpenMDW-1.1.txt)
- [SECURITY.md and accepted documentation-preview risk](https://github.com/NVIDIA/IsaacCapture/blob/main/SECURITY.md)
- [Python/CMake project manifest](https://github.com/NVIDIA/IsaacCapture/blob/main/pyproject.toml)
- [Gate configuration and path/content digesting](https://github.com/NVIDIA/IsaacCapture/blob/main/data_quality_toolkit/sdk/config.py)
- [Frozen dataset identity and evaluation](https://github.com/NVIDIA/IsaacCapture/blob/main/data_quality_toolkit/sdk/dataset.py)
- [Staged dataset writer](https://github.com/NVIDIA/IsaacCapture/blob/main/data_quality_toolkit/sdk/conversion/writer.py)
- [Atomic content-keyed conversion cache](https://github.com/NVIDIA/IsaacCapture/blob/main/data_quality_toolkit/sdk/conversion/cache.py)
- [WebSocket capture server](https://github.com/NVIDIA/IsaacCapture/blob/main/examples/egocap/capture_server/capture_server/server.py)
- [Wire protocol validation](https://github.com/NVIDIA/IsaacCapture/blob/main/examples/egocap/capture_server/capture_server/protocol.py)
- [LiveKit URL/network checks](https://github.com/NVIDIA/IsaacCapture/blob/main/examples/egocap/capture_server/capture_server/network_check.py)

No camera stream, remote session, LiveKit delivery check, dataset conversion, cache race, GPU/robot capture or security test was run.
