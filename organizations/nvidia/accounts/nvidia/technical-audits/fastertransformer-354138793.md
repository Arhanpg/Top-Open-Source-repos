# NVIDIA/FasterTransformer

- Repository: https://github.com/NVIDIA/FasterTransformer
- Branch / ID: main / 354138793
- Licence: Apache-2.0
- Audit status: manual_reviewed
- Manual review date: 2026-12-18

## Purpose and features
Legacy C++/CUDA transformer inference implementation for optimized encoder/decoder components including BERT and GPT. Features include optimized kernels, FP16/INT8 paths, Tensor Core acceleration, tensor/pipeline-parallel inference through NCCL, and PyTorch/TensorFlow/Triton integration examples.

## Technology and architecture
C++, CUDA, cuBLAS/cuBLASLt, cuDNN, NCCL and CMake. Root CMake requires CUDA 10.2 or newer. The sampled GPT example reads model dimensions, paths, batch sizes, token inputs and decoding options from an INI configuration. ParallelGpt partitions work across tensor-parallel and pipeline-parallel groups and allocates buffers based on batch, beam, input and hidden dimensions. CUTLASS MoE/mixed-GEMM build options default on, and CMake may execute git submodule update --init 3rdparty/cutlass during configure.

## Maintenance and deployment caveats
The README explicitly says development moved to TensorRT-LLM and this repo will receive no further development; last push was 2024-03-27. Prefer TensorRT-LLM for new NVIDIA LLM inference deployments. Pin the CUTLASS submodule and build in a controlled environment. Historical CUDA/framework requirements are not a current compatibility guarantee. No vulnerability was confirmed by this static review.

## Evidence and review boundary
[README](https://github.com/NVIDIA/FasterTransformer/blob/main/README.md); [LICENSE](https://github.com/NVIDIA/FasterTransformer/blob/main/LICENSE); [CMakeLists.txt](https://github.com/NVIDIA/FasterTransformer/blob/main/CMakeLists.txt); [GPT example](https://github.com/NVIDIA/FasterTransformer/blob/main/examples/cpp/gpt/gpt_example.cc); [ParallelGpt.cc](https://github.com/NVIDIA/FasterTransformer/blob/main/src/fastertransformer/models/multi_gpu_gpt/ParallelGpt.cc); [TensorParallelDecoderSelfAttentionLayer.h](https://github.com/NVIDIA/FasterTransformer/blob/main/src/fastertransformer/layers/attention_layers/TensorParallelDecoderSelfAttentionLayer.h).

No build, CUTLASS download, model conversion, GPU inference, multi-GPU run, benchmark or security test was performed.
