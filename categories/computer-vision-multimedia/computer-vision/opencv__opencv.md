---
repository: opencv/opencv
url: https://github.com/opencv/opencv
category: computer-vision-multimedia
subcategory: computer-vision
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README on 5.x, root CMakeLists.txt, module/source layout and Apache-2.0 LICENSE inspected
---

# opencv/opencv

**GitHub:** [https://github.com/opencv/opencv](https://github.com/opencv/opencv)  
**Category:** Computer vision and multimedia / computer-vision library  
**Default branch:** `5.x`  
**Audit status:** Manual static review of the main library repository, build configuration, module structure and license. No CMake build, sample application or benchmark was run.

## Technology stack

- **Primary languages:** C and C++, with APIs/bindings and language interfaces maintained across the OpenCV ecosystem.
- **Build system:** CMake with a large cross-platform configuration system; the root CMake file requires out-of-tree builds.
- **Core structure:** Native modules, headers, platform-specific implementations, applications, samples, documentation and third-party components.
- **Extension ecosystem:** The README links to `opencv_contrib` for additional functionality outside the core repository.
- **Platforms/acceleration:** The build system contains platform and hardware-backend configuration; actual available acceleration depends on the selected modules and build options.
- **License:** Apache-2.0 at the repository root.

## Core features

- Provides foundational computer-vision and image-processing primitives for native applications.
- Includes functionality for image and video processing, geometric transforms, feature extraction/matching, calibration, object/scene analysis and related vision workflows.
- Offers a modular native library and a broad sample/documentation ecosystem.
- Supports custom builds in which developers select modules and platform-specific options.
- Maintains a separate contributed-modules repository for additional algorithms and integrations.

## Why and how it is useful

OpenCV is useful as a general-purpose computer-vision foundation for image/video pipelines, robotics, industrial inspection, visual search, camera applications and research prototypes. Its native C/C++ implementation and modular build system make it suitable for applications that need lower-level image-processing operations rather than a single pretrained model.

## Evidence and verification status

- [Upstream README (5.x)](https://github.com/opencv/opencv/blob/5.x/README.md)
- [Root CMake build](https://github.com/opencv/opencv/blob/5.x/CMakeLists.txt)
- [Core module and source tree](https://github.com/opencv/opencv/tree/5.x/modules)
- [LICENSE](https://github.com/opencv/opencv/blob/5.x/LICENSE)
- Verified: current default branch, project purpose, contribution branch guidance, CMake build structure, source/module layout and Apache-2.0 root license.
- **Branch caveat:** The README says new work targets `5.x`; `4.x` accepts bug fixes and minor fixes. Select the branch/version intentionally when maintaining an existing application.
- **Build caveat:** OpenCV's CMake configuration is extensive and depends on selected modules, compilers, system libraries and optional acceleration backends. A source checkout is not a prebuilt binary.
- **Third-party licensing caveat:** The root Apache-2.0 license does not override licenses/notices for included third-party components or external contributed modules. Review the applicable component notices before redistribution.
- Not verified: compilation, Python/Java bindings, accelerator availability, model accuracy, image-processing correctness, performance or compatibility with a particular device.
