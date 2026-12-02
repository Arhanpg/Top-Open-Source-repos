# Shopify/toxiproxy

- Company: Shopify (catalogue association; GitHub-account mapping remains unverified)
- GitHub account: [Shopify](https://github.com/Shopify)
- Repository: https://github.com/Shopify/toxiproxy
- Default branch inspected: main
- Repository ID: 23664475
- Audit status: manual_reviewed
- Manual review scope: README and go.mod inspected; no proxy was run and no fault-injection tests were executed.
- Confidence: medium

## Project purpose

Toxiproxy is a Go-based TCP proxy and framework for simulating network conditions in testing, CI and development environments.

## Why this project is used

It lets developers route test connections through a controllable proxy and inject deterministic or randomized network faults to test whether applications tolerate dependency failures and degraded network conditions.

## Core features

- **TCP proxy:** The repository contains the Go TCP proxy server, with clients controlling it through an HTTP API.
- **Latency and bandwidth simulation:** README lists latency and bandwidth toxic behaviours that can be applied to proxied connections.
- **Connection failure simulation:** Documented toxics include down, timeout, slow_close, reset_peer and packet_loss.
- **Traffic shaping and corruption patterns:** README also documents slicer and limit_data toxics for manipulating how traffic is delivered.
- **HTTP control API:** The client communicates with Toxiproxy over HTTP to create/configure proxies and apply toxic conditions.
- **Multi-language client ecosystem:** README links client libraries for Ruby, Go, Python, .NET, PHP, Node.js, Java, Haskell, Rust and Elixir.

## Technology stack

- Language/runtime: Go; go.mod declares module github.com/Shopify/toxiproxy/v2 and Go 1.27.0.
- Dependencies: Go modules include Gorilla Mux, Prometheus client, Zerolog, urfave/cli and terminal support packages.
- Architecture: Go TCP proxy controlled through an HTTP API; separate client libraries integrate test suites in other languages.
- Observability: Prometheus client dependency appears in go.mod; metrics are also a documented README section.
- Build/package: Go modules; exact release/package setup is described in the upstream README.

## Setup and usage

- README documents installing Toxiproxy, creating proxies and configuring applications to route test connections through them.
- Examples demonstrate adding 1000 ms latency to MySQL and taking down Redis proxies.

## Limitations and caveats

- Toxiproxy deliberately degrades or interrupts network traffic; use it only in isolated test/development environments with explicit target configuration.
- The Go implementation is the proxy; clients are separate projects and are not all bundled in this repository.
- No network fault-injection scenario was executed during this review.

## Evidence and provenance

- Upstream README: https://github.com/Shopify/toxiproxy/blob/main/README.md
- Build/dependency manifest: https://github.com/Shopify/toxiproxy/blob/main/go.mod
- Repository name, owner and default branch cross-checked against GitHub repository search results.
- This dossier summarizes maintainer-documented functionality. No source build, runtime execution, tests, deployment, benchmark or security scan was performed.

## Company attribution note

The repository is published under the GitHub account shown above. The catalogue configuration currently marks this account-to-company mapping as unverified; this dossier therefore does not present the company relationship as independently verified.
