# NVIDIA/monai-cloud-api

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/monai-cloud-api
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:43:45+00:00

## Project purpose

> [!WARNING] > **Deprecated:** This repository is no longer maintained and is being archived. Its contents, including documentation, examples, and early-access information, are retained for historical reference only and may be outdated.

## Why this project is used

MONAI Cloud API developments for intelligent imaging and learning tools, fostering innovation in medical imaging and AI-driven services.

## Core features

- **Interactive AI Annotation**:: **Interactive AI Annotation**:
  - Evidence: README.md#Key Features
- Utilizes the VISTA-3D foundation model.: Utilizes the VISTA-3D foundation model.
  - Evidence: README.md#Key Features
- Supports interactive AI annotation, enabling ongoing improvement of AI models through user feedback and new data integration.: Supports interactive AI annotation, enabling ongoing improvement of AI models through user feedback and new data integration.
  - Evidence: README.md#Key Features
- **Auto3DSeg**:: **Auto3DSeg**:
  - Evidence: README.md#Key Features
- Focuses on automating the process of 3D segmentation model creation.: Focuses on automating the process of 3D segmentation model creation.
  - Evidence: README.md#Key Features
- Implements best practices to deliver state-of-the-art segmentation performance: Implements best practices to deliver state-of-the-art segmentation performance
  - Evidence: README.md#Key Features
- **VISTA-3D Model**:: **VISTA-3D Model**:
  - Evidence: README.md#Key Features
- A robust foundation model, trained on 132 classes encompassing various organs and tumors.: A robust foundation model, trained on 132 classes encompassing various organs and tumors.
  - Evidence: README.md#Key Features
- The model's training and validation involved CT images from over 4,000 patients, ensuring its high accuracy and reliability for medical image analysis.: The model's training and validation involved CT images from over 4,000 patients, ensuring its high accuracy and reliability for medical image analysis.
  - Evidence: README.md#Key Features
- **VISTA-2D Model**:: **VISTA-2D Model**:
  - Evidence: README.md#Key Features
- VISTA-2D is a cutting-edge model specifically designed for cell image segmentation.: VISTA-2D is a cutting-edge model specifically designed for cell image segmentation.
  - Evidence: README.md#Key Features
- Built on the flexible Meta SAM architecture and adapted for cell imaging, VISTA-2D outperforms the current leading model, Cellpose 2.0. It can be fine-tuned on : Built on the flexible Meta SAM architecture and adapted for cell imaging, VISTA-2D outperforms the current leading model, Cellpose 2.0. It can be fine-tuned on customer-specific data to deliver unparalleled accuracy in segmenting cells and employs a more generalized approach that adapts more easily to different cell types.
  - Evidence: README.md#Key Features
- **MAISI Model**: **MAISI Model**
  - Evidence: README.md#Key Features
- The Synthetic Data Generation Model is an advanced generative AI model that creates high-quality 3D CT images with or without anatomical annotations.: The Synthetic Data Generation Model is an advanced generative AI model that creates high-quality 3D CT images with or without anatomical annotations.
  - Evidence: README.md#Key Features
- It generates high-resolution images (512 × 512 × 512) with a voxel size of 1.0 × 1.0 × 1.0 mm³ and supports up to 132 anatomical classes, including organs and t: It generates high-resolution images (512 × 512 × 512) with a voxel size of 1.0 × 1.0 × 1.0 mm³ and supports up to 132 anatomical classes, including organs and tumors.
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Jupyter Notebook, TypeScript, JavaScript, CSS, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @babel/core, @babel/plugin-proposal-class-properties, @babel/plugin-proposal-object-rest-spread, @babel/plugin-proposal-private-methods, @babel/plugin-syntax-dynamic-import, @babel/plugin-transform-arrow-functions, @babel/plugin-transform-regenerator, @babel/plugin-transform-runtime, @babel/plugin-transform-typescript, @babel/preset-env, @babel/preset-react, @babel/preset-typescript, @babel/runtime, @cornerstonejs/tools, @ohif/core, @ohif/extension-cornerstone, @ohif/extension-default, @ohif/i18n, arraybuffer-concat, axios, babel-eslint, babel-loader, babel-plugin-inline-react-svg, bootstrap, chroma-js, clean-webpack-plugin, copy-webpack-plugin, cross-env, dotenv, eslint, eslint-loader, md5.js, ndarray, nrrd-js, pako, prop-types, react, react-color, react-dom, react-i18next, react-router, react-router-dom, react-select, webpack, webpack-cli, webpack-merge
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: plugins/ohif/extensions/monai-service/src/components/actions/ActiveLearning.tsx, plugins/ohif/extensions/monai-service/src/components/actions/AutoSegmentation.tsx, plugins/ohif/extensions/monai-service/src/components/actions/BaseTab.tsx, plugins/ohif/extensions/monai-service/src/components/actions/ClassPrompts.tsx

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/monai-cloud-api/blob/main/README.md
- README SHA: edf28930ec4311792a9217a204b4448cbf3813e4
- Manifests: plugins/ohif/dockerfile, plugins/ohif/Makefile, plugins/ohif/extensions/monai-service/package.json, plugins/ohif/modes/monai-service/package.json
- Sampled source files: plugins/ohif/extensions/monai-service/src/components/actions/ActiveLearning.tsx, plugins/ohif/extensions/monai-service/src/components/actions/AutoSegmentation.tsx, plugins/ohif/extensions/monai-service/src/components/actions/BaseTab.tsx, plugins/ohif/extensions/monai-service/src/components/actions/ClassPrompts.tsx
- Git tree state: captured
- Evidence fingerprint: 2539102195a827f820f86370b60d97dd498e4951d64f1416d56eca8f283cb443

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
