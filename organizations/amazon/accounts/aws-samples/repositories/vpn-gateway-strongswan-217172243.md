# aws-samples/vpn-gateway-strongswan

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/vpn-gateway-strongswan](https://github.com/aws-samples/vpn-gateway-strongswan)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/vpn-gateway-strongswan/blob/main/README.md)
- README blob SHA: f758553dc642bc489d4a4fb74a3e4ff0198ec63a
- README bytes captured: 36973
- README truncated at capture limit: False
- Repository ID: 217172243
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AWS CloudFormation template to deploy the open source strongSwan VPN solution to act as a VPN gateway in support of site-to-site VPN connections.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-12T02:10:08+00:00

### Short excerpt (up to 300 words)

> The following instructions are On both sides of

### README headings

- VPN Gateway Stack Using strongSwan
- Use Cases and Topologies
- Demonstration and Lab Environments
- Both Ends of a DIY Site-to-Site VPN Connection
- Integration with AWS Services
- Usage
- 1. Determine authentication approach
- 1a. Pre-Shared Key-Based Authentication
- 1b. Certificate-Based Authentication
- Create private certificate authorities (CAs)
- Create customer gateway private certificate
- Export certificates and customer gateway private key
- Note the domain name of tunnel-specific private certificates
- Prepare your simulated on-premises environment
- 2. Determine Deployment Location: Public or Private Subnet
- 2a. Deploy VPN Gateway in Public Subnet and Use Elastic IP Address
- 2b. Deploy VPN gateway in Private Subnet and Use a NAT Gateway
- 3. Determine VPN Tunnel Configuration Settings
- Using PSK-based authentication
- 4. Deploy VPN Gateway Stack
- Use AWS Management Console
- Use AWS CLI
- After Starting the Create Stack Process
- 4. Ensure Routing Tables and EC2 Security Groups Are in Place
- 5. Test
- CloudFormation Template Parameters
- Troubleshooting
- Stack creation fails quickly
- Stack creation fails after a long period of time
- Tunnels Don't Come Up

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Usage

> The following instructions are

### Limitations and security: 4. Ensure Routing Tables and EC2 Security Groups Are in Place

> On both sides of

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 1,536 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 74
- Forks at capture: 39
- Last updated: 2026-09-20T00:37:02Z
- Last pushed: 2023-05-07T16:58:30Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/vpn-gateway-strongswan)
- [README](https://github.com/aws-samples/vpn-gateway-strongswan/blob/main/README.md)
- [Issues](https://github.com/aws-samples/vpn-gateway-strongswan/issues)
- [Releases](https://github.com/aws-samples/vpn-gateway-strongswan/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
