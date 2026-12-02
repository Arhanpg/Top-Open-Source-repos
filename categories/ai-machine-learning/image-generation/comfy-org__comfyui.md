---
repository: Comfy-Org/ComfyUI
url: https://github.com/Comfy-Org/ComfyUI
category: ai-machine-learning
subcategory: image-generation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, requirements.txt and root LICENSE inspected
---

# Comfy-Org/ComfyUI

**GitHub:** [https://github.com/Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)  
**Category:** AI and machine learning / visual generation workflow engines  
**Default branch:** `master`  
**Audit status:** Manual static review of current documentation, dependency manifest and license. No workflow graph, model checkpoint or generated output was executed.

## Technology stack

- **Language/runtime:** Python 3.10+ in `pyproject.toml`; README recommends Python 3.12–3.14 and cautions that 3.15 may have dependency/custom-node issues.
- **Core ML stack:** PyTorch, TorchVision, TorchSDE, NumPy, Transformers, Tokenizers and Safetensors.
- **Image/video/audio processing:** Pillow, SciPy, PyAV, Einops and optional Kornia, Spandrel, PyOpenGL and related packages.
- **Server/application:** Python application with API endpoints, asynchronous execution queue, SQLAlchemy/Alembic and an extensible node/plugin architecture.
- **Distribution:** Local Python install, Windows portable build, desktop application and Comfy cloud offering.
- **License:** GNU GPL-3.0.

## Core features

- Visual node-graph engine for creating and reusing image, video, audio, 3D and text workflows.
- Supports a broad range of diffusion, video, audio, vision and text-generation model families through built-in nodes and workflow templates.
- Handles checkpoints and individual components such as VAEs, text encoders, LoRAs, ControlNets, adapters and upscalers.
- Includes inpainting, outpainting, masks/compositing, model merging, upscaling, frame interpolation, segmentation and depth-related processing.
- Supports JSON workflow save/load and can restore a workflow from generated media metadata where available.
- Provides reusable subgraphs, App Mode, custom nodes, workflow templates and a local API for integration into production pipelines.
- Uses asynchronous queueing, partial graph re-execution, VRAM/RAM management, model offloading and quantized model support.
- Core can run offline; optional partner/API nodes connect to hosted services and can be disabled separately.

## Why and how it is useful

ComfyUI is useful for building repeatable, composable media-generation pipelines where node-level control, model interchange and workflow reproducibility matter. It can serve as a visual R&D tool for image/video/audio/3D generation and as a backend engine that exposes a controlled workflow through its API or App Mode.

## Evidence and verification status

- [Upstream README](https://github.com/Comfy-Org/ComfyUI/blob/master/README.md)
- [Package metadata](https://github.com/Comfy-Org/ComfyUI/blob/master/pyproject.toml)
- [Runtime requirements](https://github.com/Comfy-Org/ComfyUI/blob/master/requirements.txt)
- [Root LICENSE](https://github.com/Comfy-Org/ComfyUI/blob/master/LICENSE)
- Verified: declared package version 0.47.0 in the inspected manifest, Python requirement, runtime dependency set, workflow/feature descriptions and GPL-3.0 license.
- **Hardware caveat:** README recommends Torch 2.7 or newer and CUDA 13.0+ for NVIDIA 20-series and newer GPUs in its current installation notes. Exact support still depends on the selected PyTorch wheel, driver and model.
- **Partner-node caveat:** Core workflows can stay local, but partner/API nodes may invoke external hosted services. Treat those separately when assessing privacy, cost and offline operation.
- Not verified: VRAM minimum claims, model compatibility for every workflow, custom-node security, performance, output quality, cloud behavior or production deployment.
