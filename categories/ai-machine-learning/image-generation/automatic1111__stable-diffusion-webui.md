---
repository: AUTOMATIC1111/stable-diffusion-webui
url: https://github.com/AUTOMATIC1111/stable-diffusion-webui
category: ai-machine-learning
subcategory: image-generation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, requirements.txt, requirements_versions.txt and LICENSE.txt inspected
---

# AUTOMATIC1111/stable-diffusion-webui

**GitHub:** [https://github.com/AUTOMATIC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui)  
**Category:** AI and machine learning / image generation interfaces  
**Default branch:** `master`  
**Audit status:** Manual static review of the Web UI feature list, pinned dependencies and license. No install, model download, extension review or image generation run was performed.

## Technology stack

- **Language/runtime:** Python; repository Windows instructions specify Python 3.10.6 for the documented automatic installation path.
- **Web interface:** Gradio, with FastAPI for API/server components.
- **Deep learning:** PyTorch, PyTorch Lightning, Accelerate, TorchDiffEq and TorchSDE.
- **Image/model utilities:** Pillow, NumPy, OpenCLIP, Kornia, scikit-image, Safetensors, GFPGAN/FaceXLib-related tooling and other upscaling/restoration dependencies.
- **Configuration / processing:** OmegaConf, Einops, Lark, DiskCache, GitPython and image metadata libraries.
- **Dependency evidence:** `requirements.txt` plus `requirements_versions.txt`, which pins a legacy-compatible environment.
- **License:** GNU AGPL-3.0 (root `LICENSE.txt`).

## Core features

- Browser-based interface for Stable Diffusion image generation.
- Text-to-image and image-to-image generation, inpainting, outpainting, color sketching and loopback processing.
- Prompt weighting, negative prompts, prompt editing, styles, variations and composable multiple-prompt generation.
- Sampling controls, seed handling, high-resolution fix, tiling, batch processing and live generation previews.
- Textual inversion, hypernetwork and LoRA workflows, plus image preprocessing for training data.
- Image upscaling/restoration integrations including GFPGAN, CodeFormer, RealESRGAN, ESRGAN, SwinIR/Swin2SR and LDSR.
- Stores generation parameters in image metadata where supported and can restore settings from images.
- Community extensions and custom scripts expand the interface; API access is also documented.

## Why and how it is useful

The project is useful as a flexible local UI for experimenting with Stable Diffusion checkpoints and image-generation workflows. It exposes many model controls through a familiar browser interface and offers extensions for training, image editing, upscaling and batch workflows. It is best treated as a configurable interface around externally obtained model weights, not as a standalone image model.

## Evidence and verification status

- [Upstream README](https://github.com/AUTOMATIC1111/stable-diffusion-webui/blob/master/README.md)
- [Runtime requirements](https://github.com/AUTOMATIC1111/stable-diffusion-webui/blob/master/requirements.txt)
- [Pinned requirements](https://github.com/AUTOMATIC1111/stable-diffusion-webui/blob/master/requirements_versions.txt)
- [LICENSE.txt](https://github.com/AUTOMATIC1111/stable-diffusion-webui/blob/master/LICENSE.txt)
- Verified: documented feature set, primary framework dependencies, Python 3.10.6 Windows setup statement, legacy pinned dependency set and AGPL-3.0 license.
- **Maintenance/compatibility caveat:** The checked-in environment pins old versions including Gradio 3.41.2 and Transformers 4.30.2. Do not assume the project runs with current package versions without following its own install path and validating the selected GPU stack.
- **Network deployment / license caveat:** AGPL-3.0 has source-sharing obligations for modified versions used over a network; review the license before exposing a modified service to users.
- **Security caveat:** README documents an option to enable arbitrary Python execution from the UI using `--allow-code`. Do not expose such a configuration to untrusted users without a separate security review and isolation.
- Not verified: current compatibility of extensions, model license terms, image quality, GPU performance, security of plugins or production readiness.
