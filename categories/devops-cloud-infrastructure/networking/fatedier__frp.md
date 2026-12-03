---
repository: fatedier/frp
url: https://github.com/fatedier/frp
category: devops-cloud-infrastructure
subcategory: networking
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, go.mod and Apache-2.0 LICENSE inspected
---

# fatedier/frp

**GitHub:** [https://github.com/fatedier/frp](https://github.com/fatedier/frp)  
**Category:** DevOps, cloud and infrastructure / reverse proxy and NAT traversal  
**Default branch:** `dev`  
**Audit status:** Manual static review of the Go reverse-proxy client/server design, protocol dependencies, configuration and license. No public tunnel or remote service exposure was configured.

## Technology stack

- **Language/runtime:** Go; `go.mod` declares Go 1.26.0.
- **Architecture:** Client/server reverse proxy with separate `frpc` and `frps` processes.
- **Networking:** TCP/UDP and HTTP/HTTPS proxying, multiplexed connections and transport options including QUIC/KCP/WireGuard-related dependencies.
- **Integrations:** Prometheus metrics, OAuth/OIDC-related libraries, WebSocket support and Kubernetes client packages are present in the dependency manifest.
- **Configuration:** TOML/YAML/INI and CLI configuration workflows are documented.
- **License:** Apache-2.0.

## Core features

- Exposes services running behind NAT or a firewall through a publicly reachable frp server.
- Supports TCP and UDP forwarding as well as HTTP/HTTPS virtual-host routing.
- Supports custom domains, subdomain-based routing, TLS and access-control/authentication options as described by the project.
- Provides client/server configuration, dashboards and monitoring integrations.
- Includes transport and multiplexing options to support different network environments.
- Can be used for remote access to development services and private infrastructure without changing the internal service's network location.

## Why and how it is useful

frp is useful when a developer or operator needs to make a service behind NAT/firewall reachable from an external network. It is often used for temporary development access, remote administration and connectivity between private services. It is a networking tunnel/reverse-proxy tool, not a hosted identity or zero-trust access platform.

## Evidence and verification status

- [Upstream README](https://github.com/fatedier/frp/blob/dev/README.md)
- [Go module](https://github.com/fatedier/frp/blob/dev/go.mod)
- [LICENSE](https://github.com/fatedier/frp/blob/dev/LICENSE)
- [Configuration examples](https://github.com/fatedier/frp/tree/dev/conf)
- Verified: reverse-proxy purpose, Go version, client/server structure, networking dependency families and Apache-2.0 license.
- **Exposure caveat:** A configured tunnel makes an internal service reachable through the frp server. Protect the frp control channel, enable authentication/TLS, limit exposed ports and avoid forwarding admin/database services to the public internet.
- **Branch caveat:** The inspected default branch is `dev`. Use the current signed release for production and review release-specific configuration changes.
- Not verified: tunnel confidentiality, authentication strength, NAT traversal compatibility, throughput, reconnect behavior or production deployment.
