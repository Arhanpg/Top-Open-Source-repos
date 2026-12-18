# NVIDIA/Stable-Diffusion-WebUI-TensorRT

- Repository: https://github.com/NVIDIA/Stable-Diffusion-WebUI-TensorRT
- Branch / ID: main / 702791636
- Licence: MIT (checked-in LICENSE attributes copyright to AUTOMATIC1111; dependencies and external models carry separate notices).
- Audit status: manual_reviewed
- Manual review date: 2026-12-18

## Purpose and features
Automatic1111 Stable Diffusion WebUI extension that exports models to TensorRT engines and accelerates image generation on NVIDIA RTX GPUs. README lists Stable Diffusion 1.5, 2.1, SDXL, SDXL Turbo and LCM. It creates static/dynamic engines for selected resolutions and batch sizes, integrates a TensorRT UNet into the WebUI and exports LoRA/LyCORIS weights.

## Technology and architecture
Python, PyTorch, ONNX, Polygraphy, TensorRT and Automatic1111 extension APIs. scripts/trt.py switches profiles, allocates device buffers and runs inference on the active CUDA stream. exporter.py exports ONNX inputs and computes/refits LoRA deltas. install.py pins TensorRT 9.0.1.post11.dev4 and cuDNN 8.9.4.25, using pip prerelease installation and NVIDIA's package index. README recommends 12 GB+ VRAM for SDXL/SDXL Turbo and requires resolutions to be multiples of 64.

## Maintenance and compatibility caveats
Last push was 2024-06-14. Treat driver minimums and TensorRT 9 prerelease pins as historical guidance, not a guarantee for current WebUI/PyTorch/CUDA/TensorRT. Verify package versions and provenance before running install.py; isolate it in a dedicated environment. Engine support depends on resolution, batch, GPU and profile. No vulnerability was confirmed by this static review.

## Evidence and review boundary
[README](https://github.com/NVIDIA/Stable-Diffusion-WebUI-TensorRT/blob/main/README.md); [LICENSE](https://github.com/NVIDIA/Stable-Diffusion-WebUI-TensorRT/blob/main/LICENSE); [TensorRT UNet](https://github.com/NVIDIA/Stable-Diffusion-WebUI-TensorRT/blob/main/scripts/trt.py); [ONNX/LoRA exporter](https://github.com/NVIDIA/Stable-Diffusion-WebUI-TensorRT/blob/main/exporter.py); [Installer](https://github.com/NVIDIA/Stable-Diffusion-WebUI-TensorRT/blob/main/install.py).

No install, package resolution, ONNX export, engine build, image inference, benchmark, model download or security test was performed.
