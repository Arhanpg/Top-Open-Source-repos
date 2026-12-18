# NVIDIA/MinkowskiEngine

- Repository: https://github.com/NVIDIA/MinkowskiEngine
- Branch / ID: master / 179401695
- Licence: MIT
- Audit status: manual_reviewed
- Manual review date: 2026-12-18

## Purpose and features
PyTorch-based automatic-differentiation library for high-dimensional sparse tensors, especially spatially sparse 3D inputs used in point-cloud perception and reconstruction. Features include sparse convolutions, pooling, unpooling, broadcasting, coordinate maps, segmentation/classification/reconstruction examples, quantization utilities, CPU/CUDA coordinate paths and multi-GPU training.

## Technology and architecture
Python, PyTorch, C++ and CUDA extension code built through setuptools/PyTorch C++ extensions and Ninja. Coordinate management selects CUDA coordinate maps when the backend reports CUDA availability, otherwise CPU maps, with an override API. Sparse tensors represent coordinates separately from features. setup.py uses PyTorch extension machinery and explicitly rejects Windows. README states Python >=3.6, PyTorch >=1.7 and CUDA >=10.1.243 with PyTorch/CUDA version alignment; however, requirements.txt pins torch >=1.4,<1.7, a material mismatch.

## Maintenance and compatibility caveats
README news stops in 2021; last push was 2024-03-05. Treat published support as legacy until tested against a specific PyTorch/CUDA/compiler combination. The requirements-vs-README mismatch can produce inconsistent environment resolution. Windows is explicitly unsupported. No vulnerability was confirmed by this static review.

## Evidence and review boundary
[README](https://github.com/NVIDIA/MinkowskiEngine/blob/master/README.md); [LICENSE](https://github.com/NVIDIA/MinkowskiEngine/blob/master/LICENSE); [setup.py](https://github.com/NVIDIA/MinkowskiEngine/blob/master/setup.py); [requirements.txt](https://github.com/NVIDIA/MinkowskiEngine/blob/master/requirements.txt); [Coordinate manager](https://github.com/NVIDIA/MinkowskiEngine/blob/master/MinkowskiEngine/MinkowskiCoordinateManager.py); [Quantization](https://github.com/NVIDIA/MinkowskiEngine/blob/master/MinkowskiEngine/utils/quantization.py); [Sparse tensor](https://github.com/NVIDIA/MinkowskiEngine/blob/master/MinkowskiEngine/MinkowskiSparseTensor.py).

No extension build, CUDA compilation, dataset training, multi-GPU run, inference, benchmark or security test was performed.
