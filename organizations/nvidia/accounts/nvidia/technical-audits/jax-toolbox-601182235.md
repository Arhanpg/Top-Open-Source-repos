# NVIDIA/JAX-Toolbox

- Repository: https://github.com/NVIDIA/JAX-Toolbox
- Default branch / repository ID: main / 601182235
- Stars at review: 441
- Licence: scoped dual licence — Apache-2.0 for source code and CC BY-4.0 for documentation, skills and assets. Third-party repositories and images may have separate terms.
- Audit status: manual_reviewed
- Manual review date: 2026-12-18

## Project purpose

JAX Toolbox is NVIDIA's curated ecosystem for JAX and XLA on NVIDIA GPUs. It brings together installation/runtime guidance, educational material, optimization and profiling tutorials, container images, framework integrations and experiments for large-scale JAX workloads.

## Core features

- Monthly NGC JAX and MaxText container releases plus nightly/staging images.
- Documentation for GPU installation, profiling, distributed communication, scaling and XLA customization.
- JAX and XLA enhancements, Transformer Engine, MaxText, Flax, TorchAX and related integration projects.
- Tutorials for JAX GPU kernels, LLM training, inference, host offloading and profiling.
- JAX inference-offloading prototype with controller/broker gRPC APIs and key-value transfer.

## Technology and architecture

- JAX/XLA, CUDA, Python, containers, distributed collectives and gRPC.
- December 2026 README lists NGC JAX 26.11 with CUDA 13.5.0 and JAX 0.12.0, including Rubin support and experimental TensorIR/CUDA Tile IR generation for SM90+ with CUDA 13.3+.
- LICENSE.md scopes Apache-2.0 to source code and CC BY-4.0 to documentation, skills and assets.
- Container manifest tracks upstream JAX/XLA/Flax/Transformer Engine sources and recorded verified commit IDs.
- Inference-offloading client packs typed protobuf values and passes optional session-id metadata to controller KVPut/KVGet; the sampled client methods do not attach a user credential themselves.

## Licence, build and deployment caveats

- Apply the dual licence by file category. The CC BY-4.0 scope covers documentation/skills/assets; source code is Apache-2.0. Check third-party repositories, models and container images separately.
- Nightly and staging containers may include pending XLA changes; do not treat them as equivalent to a stable NGC monthly release. Pin a released image and record its digest for production.
- JAX/XLA/CUDA/driver/framework combinations are tightly coupled to GPU architecture.
- The inference-offloading controller client relies on gRPC channel/auth setup elsewhere; secure channel configuration and session authorization need validation in the owning application.
- No confirmed vulnerability was established by this selected static review.

## Evidence and review boundary

[README and release information](https://github.com/NVIDIA/JAX-Toolbox/blob/main/README.md); [scoped Apache-2.0 / CC BY-4.0 licence](https://github.com/NVIDIA/JAX-Toolbox/blob/main/LICENSE.md); [verified upstream source manifest](https://github.com/NVIDIA/JAX-Toolbox/blob/main/.github/container/manifest.yaml); [inference-offloading controller client](https://github.com/NVIDIA/JAX-Toolbox/blob/main/jax-inference-offloading/jax_inference_offloading/controller/client_base.py).

No container launch, JAX compilation, XLA execution, distributed training, inference-offloading controller, GPU benchmark or security test was run.
