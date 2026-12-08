# microsoft/SmartKC-A-Smartphone-based-Corneal-Topographer

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/SmartKC-A-Smartphone-based-Corneal-Topographer](https://github.com/microsoft/SmartKC-A-Smartphone-based-Corneal-Topographer)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/SmartKC-A-Smartphone-based-Corneal-Topographer/blob/main/README.md)
- README blob SHA: 9c3c3b78e9ed5b8ff46bb4e1998b7190df60f711
- README bytes captured: 14369
- README truncated at capture limit: False
- Repository ID: 423710474
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This is the official implementation for the SmartKC project. SmartKC is a smartphone based corneal topographer.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:49:48+00:00

### Short excerpt (up to 300 words)

> The image analysis pipeline Python3.8.XX numpy==1.18.1 opencv-contrib-python==4.4.0.46 scikit-image==0.18.1

### README headings

- SmartKC: Analysis Pipeline
- Dependencies
- External Libraries
- Image Processing Pipeline Overview
- Example Code Snippet:
- assuming args has camera-parameters, base_dir, start/end angle, jump, model-file, working_distance, number of mires, upsample flag
- getting parameters for corneal_top_obj
- create the corneal_top_gen class object
- get details for current test image
- call function to run pipeline and generate_topography_maps
- expects image to be in .jpg format
- Running Script
- Sample outputs
- About the code:
- Additional Modules
- Documentation
- SmartKC Mobile App
- SmartKC Hardware
- Disclaimer
- Contributing
- Legal Notices

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Image Processing Pipeline Overview

> The image analysis pipeline

### Technology and requirements: Dependencies

> Python3.8.XX numpy==1.18.1 opencv-contrib-python==4.4.0.46 scikit-image==0.18.1

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 1,778,452 |
| Python | 259,840 |
| Kotlin | 172,603 |
| C++ | 1,084 |
| AIDL | 995 |
| Shell | 243 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: Flask, Jinja2, MarkupSafe, Pillow, PyWavelets, Werkzeug, certifi, charset-normalizer, click, cycler, h5py, idna, imageio, itsdangerous, joblib, kiwisolver, matplotlib, networkx, numpy, nvidia-cublas-cu11
- azure_function/file_uploader/requirements.txt (capture: captured) — dependency clues: azure-functions, azure-identity, azure-storage-blob
- mobile_app/smartkc_mobile_app_src/build.gradle (capture: captured)
- mobile_app/smartkc_mobile_app_src/app/build.gradle (capture: captured)
- mobile_app/smartkc_mobile_app_src/openCVLibrary2411/build.gradle (capture: captured)
- mobile_app/smartkc_mobile_app_src/zoomage/build.gradle (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: CC-BY-4.0
- Stars at capture: 68
- Forks at capture: 29
- Last updated: 2026-12-02T01:49:04Z
- Last pushed: 2026-09-16T03:37:31Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/SmartKC-A-Smartphone-based-Corneal-Topographer)
- [README](https://github.com/microsoft/SmartKC-A-Smartphone-based-Corneal-Topographer/blob/main/README.md)
- [Issues](https://github.com/microsoft/SmartKC-A-Smartphone-based-Corneal-Topographer/issues)
- [Releases](https://github.com/microsoft/SmartKC-A-Smartphone-based-Corneal-Topographer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
