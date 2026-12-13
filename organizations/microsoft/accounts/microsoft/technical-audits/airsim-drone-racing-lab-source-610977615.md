# microsoft/AirSim-Drone-Racing-Lab-Source

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AirSim-Drone-Racing-Lab-Source
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T09:10:04+00:00

## Project purpose

git clone --recurse-submodules -j8 bizair@vs-ssh.visualstudio.com:v3/bizair/Research/airsim_drone_racing_lab cd external/gflags_airsim; git checkout linux-autobuild; cd ../; cd external/glog_airsim; git checkout linux-autobuild; cd external/nlopt_airsim; git checkout linux-autobuild;

## Why this project is used

AirSim source + Envs behind https://github.com/microsoft/AirSim-Drone-Racing-Lab

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, C#, Python, C, CMake, Shell, Batchfile, ShaderLab, PowerShell, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: airsim, msgpack-rpc-python, numpy, opencv-contrib-python, pyaudio
- Build/package tools: CMake configuration, Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: DroneShell/src/main.cpp, GazeboDrone/src/main.cpp, AirLibUnitTests/main.cpp, DroneServer/main.cpp

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AirSim-Drone-Racing-Lab-Source/blob/main/README.md
- README SHA: 3fd1aaf5c709c02a5280d0dbc8b3ba1b6b739e92
- Manifests: cmake/CMakeLists.txt, GazeboDrone/CMakeLists.txt, PythonClient/requirements.txt, PythonClient/setup.py, azure/app/requirements.txt, azure/docker/Dockerfile
- Sampled source files: DroneShell/src/main.cpp, GazeboDrone/src/main.cpp, AirLibUnitTests/main.cpp, DroneServer/main.cpp
- Git tree state: captured
- Evidence fingerprint: 77dd0472c0a0e3ebe8fd29ff3336c034c2c09dcc048741e70c71cec3abb6f5df

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
