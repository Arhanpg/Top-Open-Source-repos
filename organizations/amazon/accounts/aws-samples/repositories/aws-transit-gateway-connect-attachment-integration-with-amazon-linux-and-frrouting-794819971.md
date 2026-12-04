# aws-samples/aws-transit-gateway-connect-attachment-integration-with-amazon-linux-and-frrouting

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-transit-gateway-connect-attachment-integration-with-amazon-linux-and-frrouting](https://github.com/aws-samples/aws-transit-gateway-connect-attachment-integration-with-amazon-linux-and-frrouting)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-transit-gateway-connect-attachment-integration-with-amazon-linux-and-frrouting/blob/main/README.md)
- README blob SHA: f1c4932b5901717731220c692654ffa0503a39c0
- README bytes captured: 13544
- README truncated at capture limit: False
- Repository ID: 794819971
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Transit Gateway Connect Attachment integration with Amazon Linux and FRRouting using BGP over GRE

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T08:41:21+00:00

### Short excerpt (up to 300 words)

> IPv4 Unicast Summary: BGP This testing was performed Configure Transit Gateway Configure See CONTRIBUTING for more

### README headings

- Transit Gateway Connect Attachment integration with Amazon Linux using FRRouting and BGP over GRE
- Topology Diagram:
- Prerequisites:
- Install Amazon Linux instance in the Appliance VPC:
- Configure TGW Connect attachment:
- Setup GRE tunnel interfaces on Linux instance:
- Configure:
- Verify:
- Install FRR on the Linux instance:
- BGP Setup:
- Configure:
- vtysh
- configure
- Save running configuration
- write memory
- Verify configurations:
- show running-config
- Verify BGP neighborship status:
- sh ip bgp summary
- telnet 169.254.6.2 179
- telnet 169.254.6.3 179
- Verify BGP advertised and Received routes:
- sh ip bgp neighbors 169.254.6.2 advertised-routes
- sh ip bgp neighbors 169.254.6.2 received-routes
- Verify BGP status on TGW side:
- Verify that TGW has learned the routes from the virtual appliance:
- IPv6 with MP-BGP Setup
- Add IPv6 CIDR to TGW
- When creating the TGW Connect peer, add below for the field “BGP Inside CIDR blocks IPv6 - optional”
- GRE setup:

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: sh ip bgp summary

> IPv4 Unicast Summary: BGP

### Getting started and usage: Install Amazon Linux instance in the Appliance VPC:

> This testing was performed

### Technology and requirements: Prerequisites:

> Configure Transit Gateway Configure

### Limitations and security: Security

> See CONTRIBUTING for more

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
- Stars at capture: 10
- Forks at capture: 0
- Last updated: 2026-09-30T20:34:18Z
- Last pushed: 2024-05-15T14:05:04Z
- Topics: aws, connect, sdwan, transitgateway, vpc

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-transit-gateway-connect-attachment-integration-with-amazon-linux-and-frrouting)
- [README](https://github.com/aws-samples/aws-transit-gateway-connect-attachment-integration-with-amazon-linux-and-frrouting/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-transit-gateway-connect-attachment-integration-with-amazon-linux-and-frrouting/issues)
- [Releases](https://github.com/aws-samples/aws-transit-gateway-connect-attachment-integration-with-amazon-linux-and-frrouting/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
