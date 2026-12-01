# Connectivity Tester — Industrial Edge Network Diagnostics

- **Company association:** Siemens (published in the product-specific [industrial-edge](https://github.com/industrial-edge) GitHub account)
- **Upstream:** [industrial-edge/connectivity-tester](https://github.com/industrial-edge/connectivity-tester)
- **Default branch inspected:** `main`
- **Review status:** Manual README review
- **License:** MIT
- **Evidence:** [README](https://github.com/industrial-edge/connectivity-tester/blob/main/README.md)

## What the repository is about

Connectivity Tester is an Industrial Edge application that provides network diagnostics through a web UI. The README describes an Edge App with a Python backend and a JavaScript/React frontend; the backend executes diagnostic tools and exposes them through an internal API.

## Why operators use it

Industrial Edge deployments connect PLCs, devices, servers and services across shop-floor networks. The app provides an interactive way to test connectivity and inspect protocol-level access from an Industrial Edge device without manually running each diagnostic command elsewhere.

## Core features implemented / documented upstream

1. **Ping:** test reachability to an IP address or host name.
2. **DNS lookup:** resolve a domain to an IP address and perform reverse lookup.
3. **NTP checks:** test connectivity to an NTP server.
4. **OPC UA browsing:** connect to an OPC UA endpoint, optionally authenticate, browse the server tree and inspect node details such as name, address and value.
5. **HTTP requests:** send GET, POST or PUT requests with configurable headers and body.
6. **Interactive web UI:** choose a diagnostic tool from the navigation bar and enter parameters through dialogs.
7. **Internal backend API:** the Python backend runs diagnostic functions and exposes results for the frontend.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Backend | Python |
| Backend web framework | Flask (explicitly named in README) |
| Frontend | JavaScript / React (explicitly named in README) |
| Packaging / deployment | Docker and Docker Compose |
| Target platform | Siemens Industrial Edge Device / Industrial Edge Management |
| Network/protocol functions | ICMP ping, DNS, NTP, OPC UA and HTTP |

The README enumerates specific Industrial Edge application, management OS, device and Docker versions as prerequisites. Those version requirements are tied to the documentation revision and should be checked against the current app release before deployment.

## Security and operational caveats

The README explicitly says SSL certificate verification for HTTP requests is disabled by default. This is a security-sensitive default: do not assume HTTPS responses are authenticated, and do not expose the app to untrusted networks without reviewing and changing the relevant behavior.

The app also supports entering OPC UA credentials. Treat these as sensitive secrets and use only trusted endpoints and appropriately isolated devices.

## Practical fit

Connectivity Tester is a diagnostic utility for commissioning and troubleshooting Industrial Edge networks, particularly when engineers need to test PLC-facing OPC UA services, name resolution, time synchronization and HTTP endpoints from the edge environment.

## Review boundary

This brief is based on the upstream README. Root package manifests were not available at the inspected paths, and the Docker image, Flask routes, frontend code and protocol behavior were not executed or independently security-tested.

## Upstream references

- [Repository](https://github.com/industrial-edge/connectivity-tester)
- [README](https://github.com/industrial-edge/connectivity-tester/blob/main/README.md)
- [Installation instructions](https://github.com/industrial-edge/connectivity-tester/blob/main/docs/Installation.md)
