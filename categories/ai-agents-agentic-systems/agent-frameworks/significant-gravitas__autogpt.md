---
repository: significant-gravitas/autogpt
url: https://github.com/significant-gravitas/autogpt
category: ai-agents-agentic-systems
subcategory: agent-frameworks
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, autogpt_platform README and license split inspected
---

# significant-gravitas/autogpt

**GitHub:** [https://github.com/significant-gravitas/autogpt](https://github.com/significant-gravitas/autogpt)  
**Category:** AI agents and agentic systems / agent platforms and frameworks  
**Default branch:** `master`  
**Audit status:** Manual static review of the current product positioning, self-hosting instructions and split-license boundary. No Docker stack or agent workflow was run.

## Technology stack

- **Project structure:** Monorepo containing the `autogpt_platform` product alongside the original/classic AutoGPT code, Forge and benchmark components.
- **Platform deployment:** Docker and Docker Compose V2; the platform README describes frontend, backend and supporting service containers.
- **Backend services:** The platform includes APIs, databases, task execution and agent graph/runtime components; exact service dependencies live under `autogpt_platform/`.
- **User experience:** Hosted platform with self-hosting path and a Docker single-container image; current README describes a team of specialist agents coordinated by Otto.
- **License:** Split license. `autogpt_platform/` is PolyForm Shield 1.0.0; everything outside that folder is MIT under the root LICENSE.

## Core features

- AutoGPT Platform presents specialist AI “Experts” for research, content, sales and recurring business tasks.
- A coordinator agent (Otto in the current README) delegates work to specialists, tracks progress and returns results for review.
- Experts can be customized with instructions, context, skills and connected applications.
- Provides a hosted platform and a self-hosting option; the repository describes Docker Compose and a single-container image.
- The non-platform portions include the original standalone AutoGPT agent, Forge, AG Benchmark and AutoGPT Classic GUI.
- Supports user review before external actions; the README's example notes that the demo prepares work for review rather than sending or publishing it automatically.

## Why and how it is useful

AutoGPT is useful as a multi-agent platform for delegating business workflows to specialist agents and coordinating their outputs. The repository now contains more than the original autonomous-agent application: it includes a commercial platform with distinct deployment and licensing terms plus legacy/open-source components.

## Evidence and verification status

- [Upstream README](https://github.com/significant-gravitas/autogpt/blob/master/README.md)
- [Platform README](https://github.com/significant-gravitas/autogpt/blob/master/autogpt_platform/README.md)
- [Root license split](https://github.com/significant-gravitas/autogpt/blob/master/LICENSE)
- [Platform-specific PolyForm Shield license](https://github.com/significant-gravitas/autogpt/blob/master/autogpt_platform/LICENSE.md)
- Verified: current product workflow description, self-hosting setup, repository architecture and explicit split-license boundary.
- **Critical licensing caveat:** The platform folder uses PolyForm Shield 1.0.0, which excludes competing products/services from permitted purposes and is not an OSI-approved open-source license. The rest of the repository is MIT. Do not label the entire repository “MIT” or assume the platform code can be used to create a competing product.
- **Deployment caveat:** Self-hosting requires managing credentials, secrets, databases, queues and service updates. The docs instruct users to generate fresh installation secrets; do not reuse example/default secrets.
- Not verified: current hosted service terms, runtime reliability, security posture, task success rate, agent quality, or infrastructure cost.
