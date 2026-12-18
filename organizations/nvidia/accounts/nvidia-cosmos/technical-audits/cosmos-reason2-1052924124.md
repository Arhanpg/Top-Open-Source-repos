# nvidia-cosmos/cosmos-reason2

- Account: NVIDIA / nvidia-cosmos (official-project-linked)
- Upstream: https://github.com/nvidia-cosmos/cosmos-reason2 — `main`
- Repository ID: 1052924124; inspected head: `a3b4a1db4065fe13c4b1f4d2fb8605bad647f4b9`
- Source licence: Apache-2.0; model weights are separately licensed under the NVIDIA Open Model License.
- Audit status: manual_reviewed
- Scope: README, source licence, Python workspace metadata, inference utility, sample inference, quantization utility and Dockerfile.
- Confidence: medium; static review of example, packaging and model-serving assumptions.

## Purpose and lifecycle

Cosmos-Reason2 is a vision-language reasoning model family for Physical AI and robotics. The repository contains documentation, examples and utilities; the README says it is not required to run inference. The README also announces Cosmos 3 as the successor and states that this repository receives limited maintenance, with current models and development directed to [NVIDIA/Cosmos](https://github.com/NVIDIA/Cosmos).

The Apache-2.0 licence applies to repository source. The README separately identifies the NVIDIA Open Model License for model weights. Redistributors and deployers should review both rather than assume Apache-2.0 governs the weights.

## Security and deployment findings

**The online inference helper assumes a trusted local model server.** The client uses `api_key="EMPTY"` and a plaintext `http://{host}:{port}/v1` base URL; the default host is `localhost`. This is a local example, not remote access control. If the vLLM endpoint is moved to another host, keep it on a private isolated network and add authenticated TLS at the serving layer.

**Image/video inputs may be local paths or URLs.** Caller-supplied media is handed to Qwen vision-processing utilities and vLLM. Treat media as untrusted parser input, use known sources, bound file size and processing resources, and consider the privacy of remote URLs and temporary debug outputs. The YAML input configuration uses `yaml.safe_load` and Pydantic validation with extra fields forbidden, which are useful validation measures.

**Quantization downloads remote model and dataset assets.** The quantization utility downloads the model and `lmms-lab/flickr30k` calibration dataset through Hugging Face tooling. For reproducible or controlled builds, pin immutable model revisions and dataset versions, use trusted repositories and protect Hugging Face credentials. The inspected subprocess calls use argument arrays rather than shell command strings.

**The CUDA/PyTorch/vLLM stack is selected by explicit extras.** The package declares CUDA 12.8 and CUDA 13.0 variants with different PyTorch/vLLM dependencies. Confirm the selected driver, CUDA toolkit, GPU architecture and model revision together; do not mix incompatible wheel indexes or assume the same stack works across all target devices.

## Licence and verification boundary

Repository source: Apache-2.0. Model weights: NVIDIA Open Model License. Current development is directed to Cosmos 3; this repository is limited maintenance.

No dependency installation, model download, online server, GPU inference, model quantization, media fuzzing, benchmark or security scan was run. No live service or exploitability claim is made.

## Evidence

- [README, project lifecycle and source/model licence distinction](https://github.com/nvidia-cosmos/cosmos-reason2/blob/main/README.md) · [Apache-2.0 source licence](https://github.com/nvidia-cosmos/cosmos-reason2/blob/main/LICENSE)
- [Workspace CUDA extras](https://github.com/nvidia-cosmos/cosmos-reason2/blob/main/pyproject.toml) · [Inference utility dependencies](https://github.com/nvidia-cosmos/cosmos-reason2/blob/main/cosmos_reason2_utils/pyproject.toml)
- [Inference CLI and online client](https://github.com/nvidia-cosmos/cosmos-reason2/blob/main/cosmos_reason2_utils/cosmos_reason2_utils/script/inference.py) · [Minimal inference sample](https://github.com/nvidia-cosmos/cosmos-reason2/blob/main/scripts/inference_sample.py)
- [Quantization and dataset download](https://github.com/nvidia-cosmos/cosmos-reason2/blob/main/scripts/quantize.py) · [Docker build](https://github.com/nvidia-cosmos/cosmos-reason2/blob/main/Dockerfile)

Static README, licence, packaging and selected Python/Docker source review only; no runtime verification.
