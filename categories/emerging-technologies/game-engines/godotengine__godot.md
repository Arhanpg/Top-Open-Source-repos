---
repository: godotengine/godot
url: https://github.com/godotengine/godot
category: emerging-technologies
subcategory: game-engines
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, SConstruct, pyproject.toml lint configuration and MIT LICENSE.txt inspected
---

# godotengine/godot

**GitHub:** [https://github.com/godotengine/godot](https://github.com/godotengine/godot)  
**Category:** Emerging technologies / 2D and 3D cross-platform game engine  
**Default branch:** `master`  
**Audit status:** Manual static review of the native engine source, SCons build entry point, project tooling and MIT license. No editor binary, game export or platform target was built.

## Technology stack

- **Core implementation:** Native C++ engine source (with platform-specific modules and drivers).
- **Build system:** SCons, with `SConstruct` enforcing SCons 4.4+ and Python 3.10+.
- **Scripting:** Godot's built-in GDScript and supported language integrations such as C#/.NET in applicable builds.
- **Engine structure:** Core, scene system, editor, drivers, servers, platform backends, modules and third-party libraries.
- **License:** MIT.

## Core features

- Provides a unified editor and runtime for 2D and 3D games.
- Includes common game-development tools such as scene/node composition, scripting, animation, physics, rendering, audio and asset workflows.
- Exports games to desktop platforms, mobile platforms and web targets; console export paths may involve platform-holder access/third-party arrangements.
- Provides official editor binaries, export templates, documentation, demos and community assets.
- Supports building the engine from source for custom platforms and configurations.

## Why and how it is useful

Godot is useful for independent game developers, educators and teams who want an open-source engine with an integrated editor and cross-platform export tooling. Its permissive MIT license and source availability make it attractive for learning engine architecture and building projects without royalties to the engine vendor.

## Evidence and verification status

- [Upstream README](https://github.com/godotengine/godot/blob/master/README.md)
- [SCons build entry point](https://github.com/godotengine/godot/blob/master/SConstruct)
- [Python tooling configuration](https://github.com/godotengine/godot/blob/master/pyproject.toml)
- [LICENSE.txt](https://github.com/godotengine/godot/blob/master/LICENSE.txt)
- [Official documentation](https://docs.godotengine.org/)
- Verified: 2D/3D engine purpose, supported export target categories, C++/SCons build structure, Python/SCons minimum and MIT license.
- **Platform caveat:** Supported export targets and console access vary by release and platform. Use the official export documentation and platform-specific requirements rather than assuming every target is available from every build.
- **Third-party caveat:** The repository contains third-party code under its own notices. The root MIT license does not replace those component licenses.
- Not verified: engine compilation, renderer behavior, export builds, game performance, platform certification or plugin compatibility.
