---
repository: m87-labs/moondream
url: https://github.com/m87-labs/moondream
category: computer-vision-multimedia
subcategory: vision-language-models
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, requirements.txt, model/demo source layout and Apache-2.0 LICENSE inspected
---

# m87-labs/moondream

**GitHub:** [https://github.com/m87-labs/moondream](https://github.com/m87-labs/moondream)  
**Category:** Computer vision and multimedia / compact vision-language models  
**Default branch:** `main`  
**Audit status:** Manual static review of the model variants, usage paths, Python requirements and license. No model weights were downloaded, loaded or benchmarked.

## Technology stack

- **Model family:** Moondream vision-language models; README describes 2B and 0.5B parameter variants.
- **Runtime:** Python/PyTorch; `requirements.txt` pins Torch 2.8.0, Transformers 4.56.1, Accelerate 1.10.1, Pillow-SIMD, pyvips and Gradio 4.38.1.
- **Examples:** Python examples, notebooks, Gradio/webcam demos, recipes and tests are included in the repository.
- **Execution modes:** README says the model can run locally or in the cloud, with a hosted demo and separate getting-started documentation.
- **License:** Apache-2.0 for the repository code.

## Core features

- Compact vision-language model family for image understanding.
- README describes Moondream 2B for general-purpose image understanding such as image captioning, visual question answering and object detection.
- README describes Moondream 0.5B as a smaller model intended as a distillation target for edge-device deployment.
- Provides local example scripts and Gradio demos, alongside notebooks and recipes.
- Supports research/developer workflows where a smaller VLM is preferred over a much larger general-purpose multimodal model.

## Why and how it is useful

Moondream is useful for experimentation with compact VLMs, especially for image captioning, VQA and visual grounding/object-detection-style tasks. Its smaller model variants make it relevant to edge/local inference research, though practical deployment still depends on model weights, runtime version, precision and hardware.

## Evidence and verification status

- [Upstream README](https://github.com/m87-labs/moondream/blob/main/README.md)
- [Python requirements](https://github.com/m87-labs/moondream/blob/main/requirements.txt)
- [LICENSE](https://github.com/m87-labs/moondream/blob/main/LICENSE)
- [Source/examples tree](https://github.com/m87-labs/moondream/tree/main)
- Verified: documented 2B/0.5B model roles, task examples, PyTorch/Transformers dependencies, local/cloud positioning and Apache-2.0 repository license.
- **Model-license caveat:** Apache-2.0 applies to the repository code. Confirm the license and terms attached to the actual model checkpoint/weights and any hosted inference service before redistribution or commercial use.
- **Compatibility caveat:** The inspected requirements pin specific Torch, Transformers, Accelerate and image-processing packages. Use a compatible Python/PyTorch/CUDA environment rather than assuming the source runs on every edge device.
- **Benchmark caveat:** “Runs anywhere” and capability descriptions in the README are project positioning; this audit did not measure latency, memory, accuracy or device coverage.
- Not verified: model weight availability, hardware footprint, quantized inference, accuracy, image-size limits, throughput or production deployment.
