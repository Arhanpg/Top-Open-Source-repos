---
repository: zama-ai/concrete
url: https://github.com/zama-ai/concrete
category: emerging-technologies
subcategory: privacy-preserving-compute
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, BSD-3-Clause-Clear LICENSE.txt, Python installation/version guidance and compiler source layout inspected
---

# zama-ai/concrete

**GitHub:** [https://github.com/zama-ai/concrete](https://github.com/zama-ai/concrete)  
**Category:** Emerging technologies / fully homomorphic encryption compiler  
**Default branch:** `main`  
**Audit status:** Manual static review of the FHE compiler purpose, Python API, supported environment guidance, license and commercial patent conditions. No circuit was compiled and no encrypted computation was executed.

## Technology stack

- **Core technology:** Fully Homomorphic Encryption (FHE) using TFHE technology.
- **Compiler/toolchain:** README describes an FHE compiler leveraging LLVM.
- **Developer interface:** Python API exposed through the `concrete-python` package.
- **Execution:** CPU and GPU installation paths; README's version matrix lists CUDA support for the GPU builds.
- **System requirements:** README specifies Python 3.9–3.12, x86_64 or ARM64 and 8 GB RAM minimum (16 GB recommended).
- **License:** BSD-3-Clause-Clear, with a separate commercial patent-license condition described in the README.

## Core features

- Compiles supported Python functions into FHE circuits.
- Provides a Python API for marking inputs as encrypted, compiling a circuit, generating keys, encrypting inputs, executing homomorphic evaluation and decrypting outputs.
- Provides automatic parameter selection and performance-analysis tools, according to the README.
- Includes CPU and GPU package/container installation options.
- Serves as a lower-level FHE compiler foundation; the README identifies Concrete ML as a higher-level ML-focused project built on Concrete.

## Why and how it is useful

Concrete is useful for researching and prototyping computations over encrypted data. FHE allows supported operations to be evaluated without first decrypting the input, which can enable privacy-preserving processing in selected workloads. It is not a drop-in replacement for ordinary Python execution: computations must fit the compiler's supported circuit model, and FHE workloads have different performance and parameter trade-offs.

## Evidence and verification status

- [Upstream README](https://github.com/zama-ai/concrete/blob/main/README.md)
- [LICENSE.txt](https://github.com/zama-ai/concrete/blob/main/LICENSE.txt)
- [Official documentation](https://docs.zama.ai/concrete)
- [TFHE technology/project documentation](https://www.zama.ai/tfhe)
- Verified: FHE/TFHE positioning, LLVM/compiler description, Python API example, environment requirements, version matrix and BSD-3-Clause-Clear license notice.
- **Critical license/patent caveat:** The README states that the BSD-3-Clause-Clear license is offered for development, research, prototyping and experimentation; commercial use of Zama's open-source code requires a Zama commercial patent license. Confirm current patent terms with the upstream project before commercial deployment.
- **Performance caveat:** FHE computation is substantially different from plaintext arithmetic and can have significant runtime, memory and parameter costs. No benchmark or workload suitability was independently tested.
- Not verified: cryptographic security parameters, circuit support/accuracy, CPU/GPU runtime, key generation, performance or legal clearance for a specific commercial use.
