# microsoft/tlaplus-workshops

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/tlaplus-workshops](https://github.com/microsoft/tlaplus-workshops)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/tlaplus-workshops/blob/main/README.md)
- README blob SHA: 79c6232eb880bda3ab152a28efba813abd759a58
- README bytes captured: 52148
- README truncated at capture limit: False
- Repository ID: 853465176
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:16:36+00:00

### Short excerpt (up to 300 words)

> Tutorial-style talk "Weeks of debugging can save you hours of TLA+". The inspiration for this tutorial and definitive background reading material (with spoilers) is ["An

### README headings

- BlockingQueue
- v37 (Termination): Gradually terminate Consumers when Producers shutdown by sending Poison Apples.
- v36 (Termination): Check BlockingQueuePoisonPill for all subsets of the constants by mimicking Apalache's ConstInit feature.
- v35 (Termination): Check refinement of BlockingQueue by BlockingQueuePoisonPill.
- v34 (Termination): Terminate Consumers when Producers are done by sending a poison pill in a termination stage.
- v33 (Refinement Fair): Prove BlockingQueueFair implements BlockingQueueSplit.
- v32 (Refinement Fair): Prove TypeInv is an inductive invariant of BlockingQueueFair.
- v31 (Refinement Fair): Refine BlockingQueue with BlockingQueueFair spec.
- v30 (Starvation): Liveness-check multiple configurations.
- v29 (Starvation): Advanced fairness ruling out starvation entirely.
- v28 (Starvation): Weak fairness defined for Put.
- v27 (Starvation): Starvation of individual producers.
- v26 (Starvation): Refactor specification to move action enabling condition into Put and Get.
- v25 (Refinement): Implement BlockingQueueSplit spec in Java and C.
- v24 (Refinement): Prove refinement mapping of BlockingQueueSplit.
- v23 (Refinement): Refine BlockingQueue with BlockingQueueSplit.
- v22 (Refinement): Create BlockingQueueSplit with two sets waitP and waitC.
- v21 (Traces): Validate long executions against the spec.
- Kill the process after a while.
- app-XXXXXXX.jfr is the flight recording created by the previous command.
- app-XXXXXXX.bin is the serialized app output.
- v20 (Traces): Validate implementation executions against the spec.
- v19 (Traces): Print (partial) implementation executions.
- Kill the process after a few seconds.
- app-1580000457.jfr is the flight recording created by the previous command.
- v18 (TLAPS): Co-domain of buffer not relevant for proof.
- v17 (TLAPS): TLAPS proves DeadLockFreedom.
- v16 (TLAPS): Validating an inductive invariant candidate.
- v15 (TLAPS): Finding the inductive invariant.
- v14 (TLAPS): Proof that TypeInv is inductive.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: BlockingQueue

> Tutorial-style talk "Weeks of debugging can save you hours of TLA+". The inspiration for this tutorial and definitive background reading material (with spoilers) is ["An

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TLA | 83,156 |
| Java | 12,121 |
| R | 5,976 |
| C | 5,855 |
| Shell | 3,528 |
| Objective-C | 2,254 |
| Rust | 1,884 |
| Makefile | 487 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- impl/Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 2
- Forks at capture: 4
- Last updated: 2026-08-24T12:02:42Z
- Last pushed: 2026-08-24T12:02:20Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/tlaplus-workshops)
- [README](https://github.com/microsoft/tlaplus-workshops/blob/main/README.md)
- [Issues](https://github.com/microsoft/tlaplus-workshops/issues)
- [Releases](https://github.com/microsoft/tlaplus-workshops/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
