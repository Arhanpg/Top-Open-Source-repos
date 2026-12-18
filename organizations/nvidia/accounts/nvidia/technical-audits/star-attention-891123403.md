# NVIDIA/Star-Attention

- Repository: https://github.com/NVIDIA/Star-Attention
- Default branch / repository ID: main / 891123403
- Stars at review: 390
- Licence: Apache-2.0
- Audit status: manual_reviewed
- Manual review date: 2026-12-18

## Project purpose

Star Attention is an inference method for long-context transformer models. It splits a long context into blocks, prepends a shared anchor block to each non-anchor block during context encoding, and distributes block processing across hosts. Query processing then aggregates local attention contributions to form sequence-global attention.

## Core features

- Blockwise-local context encoding with a shared anchor block.
- Distributed block execution across multiple hosts/GPUs.
- Query/token generation over the cached context with global attention aggregation.
- FlashAttention and ring-attention integration paths.
- RULER and BABILong benchmark scripts plus custom JSONL inference input.

## Technology and architecture

- Python, PyTorch, Transformers, FlashAttention 2 and distributed PyTorch.
- requirements.txt pins Torch 2.3.1, TorchAudio 2.3.1, TorchVision 0.18.1, Transformers 4.44.0 and flash-attn 2.6.3 against CUDA 12.1 wheels.
- The Llama attention integration reads rank/world-size from an initialized torch.distributed process group and implements rank-specific KV-cache behavior. In Star mode only the last rank may carry a non-empty KV cache; the code rejects incompatible states.
- The integration explicitly rejects Transformers StaticCache with the selected flash_attention_2 path.
- The FlashAttention wrapper uses version-sensitive Transformers helpers and adapts padding/non-contiguous position IDs before choosing Star or Ring attention functions.
- The RULER tokenizer calls Hugging Face AutoTokenizer.from_pretrained(..., trust_remote_code=True).

## Compatibility, security and benchmark caveats

- The checked-in requirements represent a specific 2024-era stack (Torch 2.3.1/Transformers 4.44.0/FlashAttention 2.6.3). Do not assume compatibility with modern Transformers internal APIs or newer cache implementations without retesting.
- trust_remote_code=True executes Python code from the selected model repository during tokenizer loading; use trusted model repositories and pin immutable revisions.
- Distributed rank/world-size, KV-cache ownership and model-specific block sizing must agree across every process. A mismatch can fail or produce invalid model execution.
- README reports up to 11x speedup and 97-100% accuracy retention against the tested baselines; these are upstream benchmark claims, not reproduced by this review.
- No confirmed vulnerability was established by this selected static review.

## Evidence and review boundary

- [README and two-phase algorithm](https://github.com/NVIDIA/Star-Attention/blob/main/README.md)
- [Apache-2.0 LICENSE](https://github.com/NVIDIA/Star-Attention/blob/main/LICENSE)
- [Pinned dependencies](https://github.com/NVIDIA/Star-Attention/blob/main/requirements.txt)
- [Llama attention and cache integration](https://github.com/NVIDIA/Star-Attention/blob/main/star_attention/modeling_llama.py)
- [FlashAttention/Star/Ring dispatch](https://github.com/NVIDIA/Star-Attention/blob/main/star_attention/modeling_flash_attention_utils.py)
- [Hugging Face tokenizer wrapper](https://github.com/NVIDIA/Star-Attention/blob/main/ruler/data/tokenizer.py)

No model download, distributed process launch, GPU inference, benchmark reproduction, tokenizer load, or security test was performed.
