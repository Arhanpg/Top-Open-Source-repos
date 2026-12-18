# NVIDIA/DeepLearningExamples

- Company: NVIDIA
- GitHub account: [NVIDIA](https://github.com/NVIDIA)
- Repository: https://github.com/NVIDIA/DeepLearningExamples
- Default branch inspected: master
- Repository ID: 131881622
- Licence: NOASSERTION at repository level; no root LICENSE was located in the inspected repository root. Individual model/subproject folders may carry their own licence and dependency terms.
- Audit status: manual_reviewed
- Confidence: medium for catalogue purpose and the reviewed ConvNets subtree; low for repository-wide licence and current compatibility.
- Manual review date: 2026-12-18

## Project purpose

DeepLearningExamples is a broad archive/catalogue of model-specific training and inference implementations across multiple frameworks, task domains and NVIDIA GPU generations.

## Core features

- README indexes model examples across PyTorch, TensorFlow/TensorFlow2, MXNet, PaddlePaddle and other stacks.
- Covers image classification, detection, segmentation, language modeling, recommendation, speech and other workloads.
- Some entries include TensorRT, ONNX, Triton and NVIDIA Deep Learning Container integration paths.
- The reviewed PyTorch ConvNets subtree includes ResNet, ResNeXt and EfficientNet variants, and documents training accuracy/performance tables.

## Technology and maintenance observations

- Repository combines Python, CUDA, C++, shell, Docker, notebooks, CMake and model-specific scripts.
- The reviewed ConvNets example performance measurements refer to older PyTorch NGC container releases 20.12 and 21.03 and V100/A100/DGX systems. These are historical results, not current benchmark claims.
- Repository metadata showed last push in August 2024 at the time of review. Treat the project as a valuable reference archive, not proof that every included recipe is currently maintained or compatible with current CUDA, framework or model releases.
- The specific ConvNets requirements file is very small and pins legacy dependency versions; other subprojects have their own build files, requirements and runtime combinations.

## Licence and reuse caveats

- No single root-level licence was located in the inspected root. Some model directories contain their own notices; licensing status of each folder must be assessed before copying, modifying or redistributing it.
- Do not assume all model code, pretrained weights, datasets and external checkpoints share one licence.
- Model checkpoints, sample datasets and third-party dependencies may have distinct terms.

## Evidence

- [Repository README](https://github.com/NVIDIA/DeepLearningExamples/blob/master/README.md)
- [PyTorch ConvNets README](https://github.com/NVIDIA/DeepLearningExamples/blob/master/PyTorch/Classification/ConvNets/README.md)
- [ConvNets requirements](https://github.com/NVIDIA/DeepLearningExamples/blob/master/PyTorch/Classification/ConvNets/requirements.txt)

## Review boundary

Manual static review of the repository README and the selected ConvNets subtree. No exhaustive review of every model folder or licence was performed. No model training, inference, build, GPU execution, benchmark reproduction or security testing was run.
