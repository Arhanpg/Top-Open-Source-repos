# Filament — Real-Time Physically Based Rendering Engine

- **Company association:** Alphabet / Google
- **Upstream:** [google/filament](https://github.com/google/filament)
- **Default branch inspected:** `main`
- **Review status:** Manual README and CMake configuration review
- **License:** Apache-2.0
- **Evidence:** [README](https://github.com/google/filament/blob/main/README.md) · [CMake configuration](https://github.com/google/filament/blob/main/CMakeLists.txt)

## What the repository is about

Filament is a real-time physically based rendering (PBR) engine. The README describes it as a small, efficient rendering engine for Android, iOS, Linux, macOS, Windows and WebAssembly.

It supplies rendering libraries and related tooling for applications that need real-time 3D graphics, rather than a ready-made 3D editor or game.

## Why developers use it

An application can use Filament to render physically based materials and scenes across different graphics APIs and device classes while reusing a consistent rendering engine. The repository also includes material tooling, glTF loading and host-side utilities.

## Core features documented upstream

1. **Physically based rendering:** clustered forward rendering, Cook–Torrance specular BRDF, Lambertian diffuse shading, HDR/linear lighting and metallic material workflow.
2. **Material effects:** clear coat, anisotropic lighting, approximate translucent materials, diffuse transmission, cloth/sheen shading and custom surface shading.
3. **Lighting and shadows:** image-based lighting, physical light units, point/spot/directional lights, cascaded shadows and multiple shadow techniques.
4. **Screen-space effects:** ambient occlusion, reflections, refraction and global fog.
5. **Post-processing:** bloom, depth of field, tone mapping, color grading, TAA/FXAA/MSAA and lens flares.
6. **Graphics API backends:** OpenGL, OpenGL ES, Metal, Vulkan, WebGPU and WebGL 2 as listed by the README.
7. **Multiple developer APIs:** native C++, Java/JNI for Android and JavaScript.
8. **glTF 2.0 support:** loader support for documented geometry, animation and extension features.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Core implementation | C and C++ |
| Additional interfaces | Java/JNI on Android; JavaScript |
| Build system | CMake (top-level CMake requires 3.22.1) |
| Graphics backends | OpenGL, OpenGL ES, Metal, Vulkan, WebGPU, WebGL 2 |
| Asset format | glTF 2.0 |
| Web target | WebAssembly |
| Supported platforms | Android, iOS, Linux, macOS, Windows and WASM |

## Build and operational considerations

The README directs developers to the project's build manual and release archives. It specifically warns that host-side tools such as `matc` should come from the same release as the runtime library. Mixing tool versions and runtime binaries can produce incompatible material assets.

## Practical fit

Filament is relevant to 3D applications, visualization tools, simulation viewers, games and interactive product experiences that need a cross-platform renderer and physically based materials. Integration still requires platform-specific graphics packaging, assets and application code.

## Review boundary

This brief is based on the upstream README and top-level CMake configuration. No renderer build, GPU benchmark, visual-quality comparison or device compatibility test was performed.

## Upstream references

- [Repository](https://github.com/google/filament)
- [README](https://github.com/google/filament/blob/main/README.md)
- [Build manual](https://github.com/google/filament/blob/main/BUILDING.md)
- [Filament documentation](https://google.github.io/filament/Filament.html)
