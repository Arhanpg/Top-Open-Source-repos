# aws-samples/sample-bedrock-agentcore-waf-patterns

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-agentcore-waf-patterns](https://github.com/aws-samples/sample-bedrock-agentcore-waf-patterns)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-agentcore-waf-patterns/blob/main/README.md)
- README blob SHA: bcf48a4f2bf3c13cd96b720c035d631254dfe2c6
- README bytes captured: 11820
- README truncated at capture limit: False
- Repository ID: 1273534401
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:35:11+00:00

### Short excerpt (up to 300 words)

> **Covered:** The two WAF aws ec2 delete-security-group --group-id

### README headings

- Securing Amazon Bedrock AgentCore Runtime with AWS WAF
- ⚠️ Disclaimer
- What this sample covers (and what it does not)
- Repository structure
- Quick deploy (Pattern 2 — simplest)
- 1. Create VPC Endpoint
- 2. Get ENI IPs
- 3. Create IP target group with health check that doesn't require auth
- 4. Register IPs as targets
- 5. Create ALB + HTTPS listener (with ACM cert), attach WAF (see waf/agentcore-waf-webacl.json)
- 6. Apply AgentCore resource policy (close the backdoor)
- Quick deploy (Pattern 1 — Lambda proxy)
- 1. Create Lambda from lambda/sigv4_proxy.py (zip + deploy in VPC, attach lambda-role-policy.json)
- 2. Create Lambda target group, register the function, attach to ALB listener
- 3. Attach the same WAF WebACL
- 4. Apply the AgentCore resource policy (same as Pattern 2)
- Key configuration notes
- Defense in depth layers
- Cleanup
- 1. Remove the resource policy from the AgentCore Runtime
- 2. Disassociate WAF WebACL from ALB
- 3. Delete the ALB listener
- 4. Delete the ALB target groups
- 5. Delete the Lambda proxy function (Pattern 1 only)
- 6. Delete the Application Load Balancer
- 7. Delete the VPC Interface Endpoint
- 8. Delete the ALB security group
- 9. Delete the VPC Endpoint security group
- 10. (Optional) Delete the AgentCore Runtime if created for testing
- This permanently removes all agent configurations.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What this sample covers (and what it does not)

> **Covered:** The two WAF

### Limitations and security: 8. Delete the ALB security group

> aws ec2 delete-security-group --group-id

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 5,726 |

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
- Stars at capture: 1
- Forks at capture: 2
- Last updated: 2026-07-09T00:40:25Z
- Last pushed: 2026-06-18T18:05:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-agentcore-waf-patterns)
- [README](https://github.com/aws-samples/sample-bedrock-agentcore-waf-patterns/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-agentcore-waf-patterns/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-agentcore-waf-patterns/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
