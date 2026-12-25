# NVIDIA/earth2studio

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/earth2studio
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:39:11+00:00

## Project purpose

> [!IMPORTANT] > **1.0.0**: This is a major release with breaking changes from pre-1.0 releases. > See the migration guide > if you need help transitioning, or point your agent to it. > To install the legacy version, please refer to the > 0.20.0 installation instructions.

## Why this project is used

Open-source deep-learning framework for exploring, building and deploying AI weather/climate workflows.

## Core features

- [**Forecast**][e2studio_px_api] with global and regional prognostic AI models.: [**Forecast**][e2studio_px_api] with global and regional prognostic AI models.
  - Evidence: README.md#Main Features
- [**Diagnose**][e2studio_dx_api] derived fields such as precipitation, wind speed and downscaled output.: [**Diagnose**][e2studio_dx_api] derived fields such as precipitation, wind speed and downscaled output.
  - Evidence: README.md#Main Features
- [**Assimilate**][e2studio_da_api] sparse observations into global and regional analyses.: [**Assimilate**][e2studio_da_api] sparse observations into global and regional analyses.
  - Evidence: README.md#Main Features
- [**Fetch**][e2studio_data_api] analysis, forecast and observation data from public sources.: [**Fetch**][e2studio_data_api] analysis, forecast and observation data from public sources.
  - Evidence: README.md#Main Features
- [**Compose**][e2studio_examples_url] ensembles and coupled multi-model workflows.: [**Compose**][e2studio_examples_url] ensembles and coupled multi-model workflows.
  - Evidence: README.md#Main Features
- [**Store**][e2studio_io_api] results to Zarr, NetCDF and more.: [**Store**][e2studio_io_api] results to Zarr, NetCDF and more.
  - Evidence: README.md#Main Features

## Technology stack

- Languages: Python, Standard ML, Shell, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: aiobotocore, aiohappyeyeballs, aiohttp, aioitertools, aiosignal, annotated-doc, anyio, attrs, bokeh, botocore, certifi, cffi, cftime, charset-normalizer, click, cloudpickle, colorama, contourpy, cryptography, cuda-bindings, cuda-pathfinder, cuda-python, cuda-toolkit, cupy-cuda13x, dask, decorator, distributed, donfig, filelock, frozenlist, fsspec, gcsfs, google-api-core, google-auth, google-auth-oauthlib, google-cloud-core, google-cloud-storage, google-cloud-storage-control, google-crc32c, google-resumable-media, googleapis-common-protos, grpc-google-iam-v1, grpcio, grpcio-status, h11, h5netcdf, h5py, hatchling, hf-xet, httpcore, httpx, huggingface-hub, idna, importlib-metadata, jinja2, jmespath, librmm-cu13, locket, loguru, lz4, markdown-it-py, markupsafe, mdurl, mpmath, msgpack, multidict, narwhals, netCDF4, netcdf4, networkx, ninja, numcodecs, numpy, nvidia-cublas, nvidia-cuda-cupti, nvidia-cuda-nvrtc, nvidia-cuda-runtime, nvidia-cudnn-cu13, nvidia-cufft, nvidia-cufile, nvidia-curand, nvidia-cusolver, nvidia-cusparse, nvidia-cusparselt-cu13, nvidia-nccl-cu13, nvidia-nvjitlink, nvidia-nvshmem-cu13, nvidia-nvtx, oauthlib, obspec, obstore, packaging, pandas, partd, pathspec, pillow, pluggy, propcache, proto-plus, protobuf, psutil, pyarrow, pygrib, pyproj, python-dotenv, rich, rmm-cu13, s3fs, torch, tqdm, xarray, zarr
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: recipes/eval/src/report/main.py, recipes/eval/main.py, recipes/hens/main.py, recipes/s2s/main.py

## Setup and usage

- Installation and Examples: Each model has different dependencies; the install guide provides the exact commands for your setup.
- Installation and Examples: | Resource | What's there |
- Installation and Examples: | [**Install**][e2studio_install_url] | Environments, model-specific extras, hardware |
- Installation and Examples: | [**Examples**][e2studio_examples_url] | Deterministic, ensemble, diagnostic and coupled workflows |
- Installation and Examples: | [**User Guide**][e2studio_userguide_url] | Components, design philosophy and extending the package |
- Installation and Examples: | [**API**][e2studio_api_url] | Every [prognostic][e2studio_px_api], [diagnostic][e2studio_dx_api] and [data source][e2studio_data_api] |

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/earth2studio/blob/main/README.md
- README SHA: 5a1536052da25f85199dfa44df128a72cc04385f
- Manifests: Makefile, pyproject.toml, requirements.txt, setup.py, docs/Makefile, test/Dockerfile
- Sampled source files: recipes/eval/src/report/main.py, recipes/eval/main.py, recipes/hens/main.py, recipes/s2s/main.py
- Git tree state: captured
- Evidence fingerprint: 862601e4f0fcf7ccdeff0cb358f8062b05a410514ecfd7aac494a47f7478eae4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
