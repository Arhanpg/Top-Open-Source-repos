# PhysicsNeMo — Physics and Scientific Machine Learning Framework

- **Company association:** NVIDIA
- **Upstream:** [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo)
- **Default branch inspected:** `main`
- **Review status:** Manual README and pyproject.toml review
- **License:** Apache-2.0
- **Evidence:** [README](https://github.com/NVIDIA/physicsnemo/blob/main/README.md) · [pyproject.toml](https://github.com/NVIDIA/physicsnemo/blob/main/pyproject.toml)

## What the repository is about

NVIDIA PhysicsNeMo is an open-source PyTorch framework for physics machine learning, scientific machine learning and AI for science and engineering. The README describes reusable library components together with end-to-end training recipes.

It targets scientific and engineering problems where models learn physical processes, approximate simulations or forecast physical systems from data and governing structure.

## Why researchers and engineers use it

Scientific workflows often require large training pipelines, specialized neural-network architectures, simulation-oriented data processing and GPU acceleration. PhysicsNeMo provides reusable components and recipes intended to reduce the effort of building, training and fine-tuning physics-informed and scientific ML models.

## Core features and use cases documented upstream

1. **Reusable ML components:** framework components for constructing scientific/physics ML models.
2. **End-to-end training recipes:** example workflows for training and evaluating models.
3. **Computational fluid dynamics:** examples include external aerodynamics and data-center airflow/thermal prediction.
4. **Weather modelling:** README showcases regional weather forecasting workflows.
5. **Geophysics:** example workflows include diffusion-based full-waveform inversion.
6. **Healthcare flow modelling:** the README showcases patient-specific blood-flow examples.
7. **Manufacturing and materials:** examples include metal sintering and deformation prediction.
8. **PyTorch-native framework:** the README explicitly describes it as a PyTorch framework.

These items describe examples and use cases in the repository; they do not mean every model is a single turnkey production service.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Main language | Python |
| Deep-learning framework | PyTorch (`torch>=2.13.0` in the inspected project metadata) |
| Python requirement | `>=3.11,<3.15` in the inspected pyproject |
| Build backend | Hatchling |
| Dependency / environment management | uv-managed project configuration |
| Core numerical / ML dependencies | NumPy, Warp, timm, einops, jaxtyping, TensorDict |
| Data / scientific tooling | h5py, cftime, fsspec, s3fs |
| Training/configuration utilities | Hydra Core, OmegaConf, tqdm, psutil, NVTX |
| GPU ecosystem | CUDA 12 and CUDA 13 extras and NVIDIA/PyTorch wheel indexes are described in the pyproject |

The dependency list above reflects direct project metadata. Optional extras select CUDA- and extension-specific packages; they are not all required for a basic CPU installation.

## Installation and configuration

The README provides a CUDA 13 example installation using `pip install "nvidia-physicsnemo[cu13]"` and directs users to installation options for CUDA 12, basic and source installations. The pyproject describes CUDA-specific optional dependency groups and separate package indexes.

## Practical fit

PhysicsNeMo is suited to research and engineering teams building machine-learning surrogates, physics-aware models and scientific workflows in domains such as CFD, weather, geophysics, materials and healthcare. GPU/CUDA requirements and the chosen optional extras need to match the target environment.

## Review boundary

This brief is based on the upstream README and pyproject.toml. It does not reproduce any example training run, check model accuracy, benchmark GPU performance or validate all optional dependency combinations.

## Upstream references

- [Repository](https://github.com/NVIDIA/physicsnemo)
- [README](https://github.com/NVIDIA/physicsnemo/blob/main/README.md)
- [pyproject.toml](https://github.com/NVIDIA/physicsnemo/blob/main/pyproject.toml)
- [PhysicsNeMo documentation](https://docs.nvidia.com/physicsnemo/latest/)
