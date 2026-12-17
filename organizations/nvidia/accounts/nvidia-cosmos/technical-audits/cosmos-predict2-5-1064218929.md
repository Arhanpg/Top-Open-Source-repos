# nvidia-cosmos/cosmos-predict2.5

- Company/account: NVIDIA / nvidia-cosmos (official-project-linked account)
- Repository: https://github.com/nvidia-cosmos/cosmos-predict2.5
- Branch: main; repository ID: 1064218929
- Current upstream head inspected: `102f0328d5269c12a177c557b72983e28ade8569` (2026-12-10)
- Source-code licence: Apache-2.0; model weights: NVIDIA Open Model License
- Audit status: manual_reviewed
- Scope: README, source licence, package metadata, Dockerfile, entrypoint/release scripts, object-storage authentication helper and file-handler registration.
- Confidence: medium; static selected-source review.

## Purpose and lifecycle

Cosmos-Predict2.5 is a world foundation model codebase for predicting future states of the physical world in video form, including text/image/video-to-world and robot/multiview workflows. The repository README now prominently states that the project is no longer under active development and will receive only limited maintenance updates; future releases, documentation and support are directed to Cosmos 3. This is a material maintenance/lifecycle consideration for new deployments and long-lived integrations.

The package metadata declares Python `>=3.10`, POSIX/Linux, NVIDIA CUDA and a beta development classifier. The project uses a uv workspace and exposes CUDA-oriented optional extras; its Dockerfile defaults to an NVIDIA CUDA 12.8.1 cuDNN development image.

## Findings

**Do not conflate source and model licences.** The README says Cosmos source code is Apache-2.0, while Cosmos model weights are released under the separate NVIDIA Open Model License. Downloaded checkpoints and other model artefacts therefore require a separate licence review; the source repository's Apache badge does not automatically license the weights.

**The container entrypoint suppresses dependency-sync failures.** `bin/entrypoint.sh` runs `uv sync --locked --extra=${CUDA_NAME} || true` before executing the container command. The `|| true` means a failed dependency sync does not stop startup or surface a failing exit code at that step. This can leave a container with missing or stale dependencies and obscure the actual setup error. Consider making sync failure fatal in deployment images, or gate the best-effort path behind an explicit opt-in with clear diagnostics. This is a reliability/operability concern, not a confirmed security vulnerability.

**Storage credentials may come from environment variables or a local file.** The inspected `open_auth` helper selects an environment-backed object-storage config for recognized deployment environments when the corresponding environment mapping exists; otherwise it opens the supplied credential file. Its helper rejects missing required environment values, and the inspected code does not log credential contents. Protect both the environment injection path and file permissions; never include these credential documents in logs or support bundles.

**Remote handlers expand the I/O trust boundary.** The inspected file-I/O module registers HTTP and OneDrive handlers. Treat model/config/data paths as trusted inputs, restrict outbound network access for training/inference containers and avoid pointing the loader at untrusted endpoints. This is a deployment recommendation based on enabled handlers, not evidence of an SSRF exploit.

## Verification boundary

No dependency installation, Docker build, checkpoint download, model inference, training run, dataset transfer, test suite, benchmark or security scan was performed. Model quality and hardware compatibility claims were not reproduced.

## Evidence

- [README: lifecycle status and model licences](https://github.com/nvidia-cosmos/cosmos-predict2.5/blob/main/README.md)
- [Source package metadata](https://github.com/nvidia-cosmos/cosmos-predict2.5/blob/main/pyproject.toml)
- [Source licence](https://github.com/nvidia-cosmos/cosmos-predict2.5/blob/main/LICENSE)
- [Dockerfile](https://github.com/nvidia-cosmos/cosmos-predict2.5/blob/main/Dockerfile)
- [Container entrypoint](https://github.com/nvidia-cosmos/cosmos-predict2.5/blob/main/bin/entrypoint.sh)
- [Release script](https://github.com/nvidia-cosmos/cosmos-predict2.5/blob/main/bin/release.sh)
- [Object-storage authentication helper](https://github.com/nvidia-cosmos/cosmos-predict2.5/blob/main/cosmos_predict2/_src/imaginaire/utils/easy_io/backends/auto_auth.py)
- [HTTP and OneDrive file-handler registration](https://github.com/nvidia-cosmos/cosmos-predict2.5/blob/main/cosmos_predict2/_src/imaginaire/lazy_config/file_io.py)

Static README, licence, package/build configuration and selected-source review only; no runtime verification.
