# NVIDIA/Dataset_Synthesizer

- Repository: https://github.com/NVIDIA/Dataset_Synthesizer
- Default branch / repository ID: master / 139643430
- Stars at review: 603
- Licence: CC BY-NC-SA 4.0 (non-commercial/share-alike Creative Commons licence; not permissive commercial software licensing).
- Audit status: manual_reviewed
- Manual review date: 2026-12-18

## Project purpose

NVIDIA Deep Learning Dataset Synthesizer (NDDS) is an Unreal Engine plugin/project for generating photorealistic synthetic computer-vision images with ground-truth metadata. It targets training and evaluating vision models where manual annotation is expensive or difficult.

## Core features

- RGB/image capture plus segmentation, depth, object pose, 3D bounding boxes, keypoints and custom stencils.
- Domain randomization of lighting, objects, camera positions, object poses, textures and distractors.
- Scene/camera path following and randomized object/material placement.
- Unreal Engine plugins for scene capture, data objects, utilities and deep-learning domain randomization.
- JSON annotation/scene/camera metadata alongside PNG/image exports.

## Technology and architecture

- Unreal Engine 4.22 project with C++ plugins and a large set of binary `.uasset`/map/mesh/material assets.
- The project uses Git LFS; README explicitly warns not to download it as a ZIP and directs users to clone with Git LFS.
- Scene data handler writes per-frame image data asynchronously through an image-export thread and writes annotations/settings as JSON. Default capture output folder is `NVCapturedData/`.
- Capture setup includes an image async-queue threshold; the selected data handler defaults `MaxSaveImageAsyncCount` to 100 and waits based on pending image count.
- Domain randomization manager can spawn configured actor classes and noise objects; material component swaps mesh/decal materials and reapplies random material parameter components.

## Maintenance, licensing and operational caveats

- Last upstream push was 2020-10-21; this is a legacy UE4.22 project, not an Unreal Engine 5 plugin. Expect engine/API and build-toolchain work before using it in a modern simulator.
- The root licence is CC BY-NC-SA 4.0, with a non-commercial restriction and share-alike terms; do not assume commercial redistribution rights.
- When the output-directory conflict policy is set to delete/replace an existing directory, the handler calls recursive directory deletion. Choose a dedicated capture directory and back up existing datasets before running a batch.
- The README documents a UE4.22 material-randomization shutdown issue with more than ten objects changing material each frame, causing a hang/delayed memory release; it also notes Vulkan does not capture depth/class segmentation in the described version.
- No confirmed vulnerability was established by this selected static review.

## Evidence and review boundary

- [NDDS README and Git LFS instructions](https://github.com/NVIDIA/Dataset_Synthesizer/blob/master/readme.md)
- [CC BY-NC-SA 4.0 LICENSE](https://github.com/NVIDIA/Dataset_Synthesizer/blob/master/LICENSE.txt)
- [UE4 project descriptor (EngineAssociation 4.22)](https://github.com/NVIDIA/Dataset_Synthesizer/blob/master/Source/NDDS.uproject)
- [Scene annotation exporter](https://github.com/NVIDIA/Dataset_Synthesizer/blob/master/Source/Plugins/NVSceneCapturer/Source/NVSceneCapturer/Private/NVSceneFeatureExtractor_DataExport.cpp)
- [Image feature exporter](https://github.com/NVIDIA/Dataset_Synthesizer/blob/master/Source/Plugins/NVSceneCapturer/Source/NVSceneCapturer/Private/NVSceneFeatureExtractor_ImageExport.cpp)
- [Scene-data output handler](https://github.com/NVIDIA/Dataset_Synthesizer/blob/master/Source/Plugins/NVSceneCapturer/Source/NVSceneCapturer/Private/NVSceneDataHandler.cpp)
- [Image exporter and asynchronous PNG writer](https://github.com/NVIDIA/Dataset_Synthesizer/blob/master/Source/Plugins/NVSceneCapturer/Source/NVSceneCapturer/Private/NVImageExporter.cpp)
- [Domain-randomization scene manager](https://github.com/NVIDIA/Dataset_Synthesizer/blob/master/Source/Plugins/DomainRandomizationDNN/Source/DomainRandomizationDNN/Public/DRSceneManager.cpp)
- [Random material component](https://github.com/NVIDIA/Dataset_Synthesizer/blob/master/Source/Plugins/DomainRandomizationDNN/Source/DomainRandomizationDNN/Public/Components/RandomMaterialComponent.cpp)

No Unreal Editor launch, scene capture, annotation validation, output overwrite, Git LFS checkout, dataset export, benchmark or security test was performed.
