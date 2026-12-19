# NVIDIA/aerial-omniverse-digital-twin

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/aerial-omniverse-digital-twin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:03:25+00:00

## Project purpose

NVIDIA Aerial™ Omniverse™ Digital Twin (AODT) is a GPU-accelerated, physics-based simulation platform for radio propagation in large, detailed 3D environments. At its core is a high-fidelity electromagnetic (EM) solver that uses ray tracing to model how radio signals interact with the physical world: reflection, wall transmission, diffraction, diffuse scattering and vegetation attenuation. It accounts for realistic geometry built from detailed geospatial data covering buildings, terrain and vegetation, along with material properties, which can be calibrated from field measurements.

## Why this project is used

Aerial Omniverse Digital Twin (AODT)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, C++, Shell, CMake, C, Jupyter Notebook, Dockerfile, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, dracopy, gpxpy, numpy, omegaconf, osmium, pillow, pyproj, pyyaml, rasterio, requests, s2sphere, scipy, shapely, temporalio, trimesh, warp-lang
- Build/package tools: CMake configuration, Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: viewer/app/constants/index.ts, viewer/app/hooks/cesium/index.ts, viewer/app/hooks/database/index.ts, viewer/app/hooks/entities/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/aerial-omniverse-digital-twin/blob/main/README.md
- README SHA: 897eb2c99a3e2dce1bd0087ea3dd839eda20225f
- Manifests: client/CMakeLists.txt, client/pyproject.toml, gis/CMakeLists.txt, gis/Dockerfile, gis/pyproject.toml, mobility/pyproject.toml
- Sampled source files: viewer/app/constants/index.ts, viewer/app/hooks/cesium/index.ts, viewer/app/hooks/database/index.ts, viewer/app/hooks/entities/index.ts
- Git tree state: captured
- Evidence fingerprint: 6f10cacb78a22387d0df4ba50ad05f008f5b3e911ae7ce9b693656bebdad2e52

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
