# NVIDIA/FastPhotoStyle

- Repository: https://github.com/NVIDIA/FastPhotoStyle
- Branch / ID: master / 121539858
- Licence: CC BY-NC-SA 4.0 (non-commercial Creative Commons licence; not a permissive software licence).
- Audit status: manual_reviewed
- Manual review date: 2026-12-18

## Purpose and features
A 2018 photorealistic image stylization research implementation. Given a content image and a style image, it transfers style while attempting to preserve photorealistic structure. Features include VGG encoder/decoder feature transforms, optional semantic segmentation masks, demo processing scripts, faster mode, post-processing, and Torch7-to-PyTorch weight conversion.

## Technology and architecture
Python, PyTorch, NumPy, Pillow and CUDA. The README badges Python 2.7/3.5; the Dockerfile uses Ubuntu 16.04, CUDA 9.1/cuDNN 7, Anaconda 5.0.1 and PyTorch 0.4.1. PhotoWCT extracts multi-level VGG features and computes feature-statistics transforms, optionally constraining region matching through segmentation masks. The converter depends on the legacy torch.utils.serialization.load_lua API.

## Maintenance, licence and safety caveats
Last push: 2023-06-07. Runtime guidance dates to 2018 and is obsolete as a modern install recipe. CC BY-NC-SA 4.0 includes a non-commercial restriction and share-alike obligation; do not assume commercial redistribution rights. Legacy torch.load/checkpoint conversion should only consume trusted model files. No vulnerability was confirmed by this static review.

## Evidence and review boundary
[README](https://github.com/NVIDIA/FastPhotoStyle/blob/master/README.md); [LICENSE](https://github.com/NVIDIA/FastPhotoStyle/blob/master/LICENSE.md); [Dockerfile](https://github.com/NVIDIA/FastPhotoStyle/blob/master/Dockerfile); [demo.py](https://github.com/NVIDIA/FastPhotoStyle/blob/master/demo.py); [converter.py](https://github.com/NVIDIA/FastPhotoStyle/blob/master/converter.py); [photo_wct.py](https://github.com/NVIDIA/FastPhotoStyle/blob/master/photo_wct.py).

No install, model download, image inference, CUDA execution, checkpoint conversion, benchmark or security test was performed.
