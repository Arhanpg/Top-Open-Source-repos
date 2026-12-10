# aws-samples/sample-nat66-using-gwlb

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-nat66-using-gwlb](https://github.com/aws-samples/sample-nat66-using-gwlb)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-nat66-using-gwlb/blob/main/README.md)
- README blob SHA: d54804046afe0ac82259719243954e65d34d8ba6
- README bytes captured: 15329
- README truncated at capture limit: False
- Repository ID: 1266006329
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:13:00+00:00

### Short excerpt (up to 300 words)

> sudo dnf install -y sudo dnf install -y Appliance SGs must not

### README headings

- NAT66 Internet Egress via AWS Gateway Load Balancer
- TL;DR
- Things that must all be true
- 1. GWLB must be `dualstack`
- 2. GWLB Endpoint Service must support `ipv6`
- 3. GWLB Endpoint must be `dualstack`
- 4. Plain Linux `geneve external` does NOT decap GWLB traffic automatically
- 5. Return route: `ip -6 route <client-cidr> dev gwo-<X>`
- Horizontal autoscaling
- Parameters you control
- ASG cooldown and warmup
- Scale-in safety
- Files
- Deploy
- 1. Bake the AMI (once)
- ── 1. Install all dependencies (add nmap-ncat) ──────────────────────────────
- ── 2. Persistent kernel settings ────────────────────────────────────────────
- ── 3. Boost 1.83 headers ────────────────────────────────────────────────────
- NOTE: Use /home/ec2-user regardless of whether you connected via ec2-user
- or ssm-user — cmake looks for Boost here at build time only.
- ── 4. Build aws-gwlb-tunnel-handler ─────────────────────────────────────────
- Verify
- ── 5. Pre-stage gwlbtun config directory ────────────────────────────────────
- Note: nat-hook.sh is generated at instance boot by the CloudFormation
- userdata with the correct client VPC CIDR. Do NOT create it here.
- ── 6. Install systemd services ──────────────────────────────────────────────
- Health check listener — answers GWLB TCP health checks on port 80
- gwlbtun daemon — handles Geneve encap/decap and calls nat-hook.sh
- ⚠️  Do NOT start the services here.
- gwlbtun needs nat-hook.sh which is only generated at boot by CloudFormation userdata.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: ── 1. Install all dependencies (add nmap-ncat) ──────────────────────────────

> sudo dnf install -y

### Technology and requirements: ── 1. Install all dependencies (add nmap-ncat) ──────────────────────────────

> sudo dnf install -y

### Limitations and security: Security

> Appliance SGs must not

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Unknown | Not captured |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-06-15T09:16:18Z
- Last pushed: 2026-06-15T09:15:53Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-nat66-using-gwlb)
- [README](https://github.com/aws-samples/sample-nat66-using-gwlb/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-nat66-using-gwlb/issues)
- [Releases](https://github.com/aws-samples/sample-nat66-using-gwlb/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
