# Tencent/sluaunreal

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/sluaunreal
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:47:25+00:00

## Project purpose

Slua-unreal is an unreal4 plugin, which allows you to use Lua language to develop game logic and hot fix your code. It gives you 3 ways to wrap your C++ interface to Lua, including reflection by blueprint, C++ template and static code generation. It also enables a two-way communication between blueprint and Lua. The advantage of Lua over C++ is that it requires no compilation for logic change, which significantly speeds up game development process.

## Why this project is used

lua dev plugin for unreal engine 4 or 5

## Core features

- Automatic export of blueprint API to the Lua interface: Automatic export of blueprint API to the Lua interface
  - Evidence: README.md#Features
- Supporting RPC (Remote Procedure Call) functions: Supporting RPC (Remote Procedure Call) functions
  - Evidence: README.md#Features
- Overriding any blueprint function with a Lua function: Overriding any blueprint function with a Lua function
  - Evidence: README.md#Features
- Calling Lua functions as callback functions for blueprint events: Calling Lua functions as callback functions for blueprint events
  - Evidence: README.md#Features
- Normal C++ functions and classes exported by C++ template: Normal C++ functions and classes exported by C++ template
  - Evidence: README.md#Features
- Auto code generation to wrap your normal C++ function for use in Lua: Auto code generation to wrap your normal C++ function for use in Lua
  - Evidence: README.md#Features
- Supporting enum, FVector etc: Supporting enum, FVector etc
  - Evidence: README.md#Features
- Operator overloading in FVector or other struct class: Operator overloading in FVector or other struct class
  - Evidence: README.md#Features
- Allowing manual addition of a non-blueprint function to UObject: Allowing manual addition of a non-blueprint function to UObject
  - Evidence: README.md#Features
- Calling Lua functions from blueprint, vice versa: Calling Lua functions from blueprint, vice versa
  - Evidence: README.md#Features
- Dead loop detection and error reporting when a dead loop is detected: Dead loop detection and error reporting when a dead loop is detected
  - Evidence: README.md#Features
- Multi-state for different runtime environments: Multi-state for different runtime environments
  - Evidence: README.md#Features
- CPU profiling: CPU profiling
  - Evidence: README.md#Features
- Multithread Lua GC (Garbage Collection): Multithread Lua GC (Garbage Collection)
  - Evidence: README.md#Features

## Technology stack

- Languages: C++, CMake, Lua, C#, C, Shell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Plugins/lua_wrapper/Source/lua_wrapper/lua_wrapper.Build.cs, Plugins/lua_wrapper/Source/lua_wrapper/Private/lua_wrapper.cpp, Plugins/lua_wrapper/Source/lua_wrapper/Private/lua_wrapperCommands.cpp, Plugins/lua_wrapper/Source/lua_wrapper/Private/lua_wrapperStyle.cpp

## Setup and usage

- Usage at a glance: -- import blueprint class to use
- Usage at a glance: local Button = import('Button');
- Usage at a glance: local ButtonStyle = import('ButtonStyle');
- Usage at a glance: local TextBlock = import('TextBlock');
- Usage at a glance: local SluaTestCase=import('SluaTestCase');
- Usage at a glance: -- call static function of uclass
- Usage at a glance: SluaTestCase.StaticFunc()
- Usage at a glance: local txt=TextBlock();

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/sluaunreal/blob/master/README.md
- README SHA: 0954b2b2a16b7b3a07c5e7b7d6a1a052213f4d36
- Manifests: Plugins/slua_unreal/CMakeLists.txt
- Sampled source files: Plugins/lua_wrapper/Source/lua_wrapper/lua_wrapper.Build.cs, Plugins/lua_wrapper/Source/lua_wrapper/Private/lua_wrapper.cpp, Plugins/lua_wrapper/Source/lua_wrapper/Private/lua_wrapperCommands.cpp, Plugins/lua_wrapper/Source/lua_wrapper/Private/lua_wrapperStyle.cpp
- Git tree state: captured
- Evidence fingerprint: 799a5131d09e9b2c936aa542b8aaad8beecd10717cd964c38935908fc78d0761

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
