# google/directional-spiral-sequences

- Company: Alphabet (Google)
- GitHub account: [https://github.com/google](https://github.com/google)
- Mapping status: verified
- Repository: [google/directional-spiral-sequences](https://github.com/google/directional-spiral-sequences)
- Default branch: main
- README: [Open upstream README](https://github.com/google/directional-spiral-sequences/blob/main/README.md)
- README blob SHA: f4361dac6ec6e9a810e9ae51372c712f0e7fa734
- README bytes captured: 22647
- README truncated at capture limit: False
- Repository ID: 1456864674
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-16T05:39:49+00:00

### Short excerpt (up to 300 words)

> In OEIS A392177, cells **Canonical Origin Seed (A(0) Neither component requires any

### README headings

- Directional Spiral Sequences
- Paper and citation
- Repository Structure
- Overview
- Features
- Quick Start
- 1. Run the Interactive Web Application
- 2. Build and Run the C++17 Fractal Band Analyzer
- Run the default preset `fractal_spiral`, i.e. the pattern P6 = {(2,4), (1,3), (1,2), (-4,-1)}
- of the paper (offsets written as (Δright, Δfwd)), up to k = 1,000,000
- (a 2,000,001 x 2,000,001 board with 4 x 10^12 cells; about 70 minutes on one
- core of a shared 2.2 GHz Broadwell virtual machine, 80-105 minutes with the
- wall tracker, depending on load; the analyzer is single-threaded):
- Run a preset (`fractal_spiral` = P6, `knight_fwd` = forward knight) or custom offsets.
- Each `a:b` entry is read as (Δright, Δfwd), the order used in the paper:
- Offsets written as (Δfwd, Δright), the order of earlier releases, are still accepted:
- Report the per-shell statistics of specific shells in addition to the
- default sampling:
- The median of N_runs of P5 over every shell 24,400 .. 25,600 (Table 6); this
- runs the analyzer with all 1,201 shells sampled:
- Extract a 1:1 pixel PPM image of an arbitrary sub-window [x_min,x_max,y_min,y_max]:
- Slip detector, wall tracker and the wall counts of §6.4 (Table 8) in
- factor-2.5 windows of k (P6 to k = 100,000 in about a minute). The summary
- also gives the wall speeds: the mean north speed over 2,001..5,500 and on the
- slip shells among them (§5.4), and on all slip shells up to max_k (§6.4).
- Every CSV column is documented in fractal_analyzer/OUTPUTS.md:
- Post-processors of these CSVs: Table 8 (with Net entries in ep. and Births in
- ep., the share of corner births on episode shells for the 20-shell look-back,
- which needs --corners_csv; the 8-shell share is shown as "(L = 8)"), the two
- slip definitions shell by shell, and the growth factor of the side-interior

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> In OEIS A392177, cells

### Features and capabilities: Features

> **Canonical Origin Seed (A(0)

### Getting started and usage: Quick Start

> Neither component requires any

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C++ | 713,931 |
| Python | 228,576 |
| HTML | 78,660 |
| Makefile | 5,383 |
| CMake | 3,271 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- fractal_analyzer/CMakeLists.txt (capture: captured)
- fractal_analyzer/Makefile (capture: captured)
- proofs_and_fronts/CMakeLists.txt (capture: captured)
- proofs_and_fronts/Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-12-13T12:30:23Z
- Last pushed: 2026-12-13T07:25:27Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/google/directional-spiral-sequences)
- [README](https://github.com/google/directional-spiral-sequences/blob/main/README.md)
- [Issues](https://github.com/google/directional-spiral-sequences/issues)
- [Releases](https://github.com/google/directional-spiral-sequences/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
