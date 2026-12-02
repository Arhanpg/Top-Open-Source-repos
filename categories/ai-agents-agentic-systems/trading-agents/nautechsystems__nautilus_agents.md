---
repository: nautechsystems/nautilus_agents
url: https://github.com/nautechsystems/nautilus_agents
category: ai-agents-agentic-systems
subcategory: trading-agents
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Cargo.toml, protocol/API boundaries and LGPL-3.0-only LICENSE inspected
---

# nautechsystems/nautilus_agents

**GitHub:** [https://github.com/nautechsystems/nautilus_agents](https://github.com/nautechsystems/nautilus_agents)  
**Category:** AI agents and agentic systems / trading-policy SDKs  
**Default branch:** `master`  
**Audit status:** Manual static review of the Rust crate, protocol types, authority boundaries and license. No exchange connection, trading policy or order was run.

## Technology stack

- **Language/runtime:** Rust 2024 edition; `Cargo.toml` declares Rust 1.100.0.
- **Package:** `nautilus-agents` crate, version 0.2.0 in the inspected source tree.
- **Core dependencies:** Serde/Serde JSON, JSON Schema, UUID, Futures utilities/timers, error handling and AWS-LC-RS.
- **Protocol:** Versioned schema/DTO layer for identities, observations, proposals, capabilities, errors and receipts.
- **Integration boundary:** Transport-neutral client trait; the crate does not bundle an exchange or NautilusTrader transport.
- **License:** LGPL-3.0-only.

## Core features

- Provides a public SDK for authoring and assuring policies that propose narrow semantic actions to NautilusTrader.
- Defines protocol-native observations, requests, proposals, policy identity, traces, receipts and error types.
- Includes a proposal-policy trait, asynchronous runner, timeout handling and capture of unwinding panics while creating/polling a policy future.
- Supports agent-side traces and retention-aware JSONL recording.
- Includes local advisory validation checks and side-by-side policy evaluation.
- Protocol 1.0 exposes one live semantic proposal type: `ReducePosition`.
- Includes schemas, fixtures, field metadata, embedded conformance assets and deterministic test values behind the `testkit` feature.

## Why and how it is useful

Nautilus Agents is useful as a constrained policy-authoring and assurance boundary for agent-assisted trading systems. It lets an agent inspect a defined observation and propose a narrow risk-reducing action, while NautilusTrader remains responsible for revalidation and every production decision/execution step. The SDK deliberately separates reasoning/proposal evidence from exchange authority.

## Evidence and verification status

- [Upstream README](https://github.com/nautechsystems/nautilus_agents/blob/master/README.md)
- [Cargo.toml](https://github.com/nautechsystems/nautilus_agents/blob/master/Cargo.toml)
- [LICENSE](https://github.com/nautechsystems/nautilus_agents/blob/master/LICENSE)
- Verified: Rust edition/version requirement, crate version, protocol/action scope, transport boundary, local assurance features and LGPL-3.0-only license.
- **Critical maturity caveat:** README labels the project “early alpha,” says protocol 1.0/API may change, and explicitly says it is not ready for production use. The documented 0.2.0 source tree is not published on crates.io at the inspected point; docs.rs may refer to the latest published version instead.
- **Authority/safety caveat:** The README states the agent process receives no engine or venue authority. NautilusTrader constructs observations, validates proposals and controls production decisions/execution; local advisory checks are not authorization to trade.
- **License caveat:** LGPL-3.0-only has conditions for distributing modified versions and combined works. Check the license when linking or redistributing this crate.
- Not verified: trading performance, exchange/broker connectivity, proposal acceptance, risk controls in a live environment, or production readiness.
