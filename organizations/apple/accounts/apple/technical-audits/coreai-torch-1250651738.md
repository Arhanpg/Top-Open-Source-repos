# apple/coreai-torch

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/coreai-torch
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-29T14:54:20+00:00

## Project purpose

Core AI PyTorch Extensions (coreai-torch) is a Python package that bridges PyTorch and Core AI. Use it to bring up an existing PyTorch model into Core AI IR, or to author Core AI models directly from PyTorch by composing the built-in composite op library (coreai_torch.composite_ops), authoring new ops via register_torch_lowering, and authoring inline Metal GPU kernels via TorchMetalKernel. The resulting IR can be compiled and executed efficiently by the Core AI inference stack.

## Why this project is used

Bridges PyTorch and Core AI. Convert existing models to Core AI IR, or author new ones from PyTorch via composite ops, custom op lowerings, and inline Metal GPU kernels.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: coreai-core, ml-dtypes, networkx, numpy, packaging, rich, scipy, strenum, sympy, torch, typing-extensions
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: coreai_torch/__init__.py, coreai_torch/__version__.py, coreai_torch/_composite_declaration.py, coreai_torch/_compression/__init__.py

## Setup and usage

- Installation: pip install coreai-torch
- Installation: Or from source with uv:
- Usage: TorchConverter accepts models in two forms. Pick based on what you have and whether you need externalization:
- Usage: | A decomposed ExportedProgram | add_exported_program() |
- Usage: | An nn.Module + need externalization | add_pytorch_module() with externalize_modules |
- Usage: | An nn.Module, no externalization | Either method — add_exported_program() is more direct |

## Limitations and caveats

- Security and code of conduct: Security vulnerability reporting and the Code of Conduct for this project are
- Security and code of conduct: governed at the org level via the
- Security and code of conduct: Apple Open Source .github repository.

## Evidence and provenance

- README: https://github.com/apple/coreai-torch/blob/main/README.md
- README SHA: c3181488f67eb31a14207199b2baff1c0f62f01c
- Manifests: pyproject.toml
- Sampled source files: coreai_torch/__init__.py, coreai_torch/__version__.py, coreai_torch/_composite_declaration.py, coreai_torch/_compression/__init__.py
- Git tree state: captured
- Evidence fingerprint: 055aa5dbe69ec66b50aa6b9e9412b5e545fdd58cba8a8fc12ccdffb6bdaa8539

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
