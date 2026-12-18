---
repository: wrong-nebula/sculta
url: https://github.com/wrong-nebula/sculta
category: ai-agents-agentic-systems
subcategory: agent-tools
discovery_date: 2026-12-18
audit_status: batch2_verified
audit_date: 2026-12-18
verification_scope: README, GPL-3.0-or-later LICENSE, Cargo workspace, MCP server and filesystem-root enforcement implementation inspected
---

# wrong-nebula/sculta

**GitHub:** [https://github.com/wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)  
**Category:** AI agents and agentic systems / MCP tools for CAD and 3D modeling  
**Default branch:** `main`  
**Repository metadata at review:** 31,859 stars; GPL-3.0-or-later licence; latest push 2026-12-14.  
**Audit status:** New discovery; manual static review of the native modeling engine, MCP tool contract and filesystem boundary. No model export or geometry benchmark was run.

## Technology stack

- Pure Rust workspace; Cargo declares edition 2021, Rust 1.82 and GPL-3.0-or-later.
- Crates include core geometry, declarative language, CLI, MCP server, native server, WASM and CAD/printing integrations.
- Native binary and WASM builds are advertised; the README reports a very small distribution footprint.
- MCP server uses stdio JSON-RPC and exposes eval, inspect, transaction control and export tools.

## Core features

- Declarative Sculta-Pipe language for modeling operations and geometric selectors.
- Mesh primitives, boolean operations, bevel/shell/loft/sweep, feature queries and geometric linting.
- Transactional scene snapshots, rollback, undo and reset.
- GLB, STEP, 3MF, STL, OBJ, SVG and PNG export paths, with an optional Blender bridge for blend output.
- Headless, native, WASM and MCP interfaces designed for agent workflows.

## Source-level review observations

- The MCP module documents four tools: eval, inspect, transaction control and export. Eval is transactional and strict mode is documented to roll back on failure.
- MCP file roots are opt-in. The shared root parser states that an empty root list means unrestricted file access, which is also the default when neither --root nor SCULTA_MCP_ROOT is set.
- When roots are supplied, each path is resolved and checked against canonical allowed roots; malformed, empty or non-directory root values are rejected rather than silently dropped.
- Operators embedding Sculta as an agent tool should set one or more explicit roots and run the MCP process under a low-privilege OS account.

## Limitations and licence considerations

- GPL-3.0-or-later is copyleft; review distribution, linking and derivative-work obligations before incorporating it into a proprietary application.
- Published speed, memory and pass-rate comparisons are upstream claims and were not independently reproduced.
- If MCP file import/export is exposed to an agent without root restrictions, the documented unrestricted default allows broader path access than many sandboxed MCP tools.
- No confirmed vulnerability was established by the selected static review.

## Evidence and review boundary

- [README](https://github.com/wrong-nebula/sculta/blob/main/README.md)
- [GPL-3.0-or-later LICENSE](https://github.com/wrong-nebula/sculta/blob/main/LICENSE)
- [Cargo workspace](https://github.com/wrong-nebula/sculta/blob/main/Cargo.toml)
- [MCP server](https://github.com/wrong-nebula/sculta/blob/main/crates/sculta-mcp/src/main.rs)
- [Filesystem roots implementation](https://github.com/wrong-nebula/sculta/blob/main/crates/sculta-core/src/fs_roots.rs)

No cargo build, MCP client connection, file import/export, Blender bridge, CAD generation, geometric correctness test, performance benchmark or security test was performed.
