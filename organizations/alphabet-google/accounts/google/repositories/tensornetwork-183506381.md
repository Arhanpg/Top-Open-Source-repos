# google/TensorNetwork

- Company: Alphabet (Google)
- GitHub account: [https://github.com/google](https://github.com/google)
- Mapping status: verified
- Repository: [google/TensorNetwork](https://github.com/google/TensorNetwork)
- Default branch: master
- README: [Open upstream README](https://github.com/google/TensorNetwork/blob/master/README.md)
- README blob SHA: 983b03ab698ba7aafbcc63df54aacf2fbf0bcf79
- README bytes captured: 6287
- README truncated at capture limit: False
- Repository ID: 183506381
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A library for easy and efficient manipulation of tensor networks.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T17:11:51+00:00

### Short excerpt (up to 300 words)

> A tensor network wrapper pip3 install tensornetwork

### README headings

- Installation
- Documentation
- Tutorials
- Basic Example
- Create the nodes
- Optimized Contractions.
- Contract all of the edges between a and b
- and create a new node `c`.
- This is the same as above, but much shorter.
- Contract all of edges that are parallel to edge
- (parallel means connected to the same nodes).
- Split Node
- This will return two nodes and a tensor of the truncation error.
- The two nodes are the unitary matrices multiplied by the square root of the
- singular values.
- The `left_edges` are the edges that will end up on the `u_s` node, and `right_edges`
- will be on the `vh_s` node.
- If you want the singular values in it's own node, you can use `split_node_full_svd`.
- Node and Edge names.
- Adding name to a contraction will add the name to the new edge created.
- Named axes.
- Edge reordering.
- If you already know the axis values, you can equivalently do
- a.reorder_axes([2, 0, 1])
- NCON interface.
- Different backend support.
- Disclaimer
- Citation

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> A tensor network wrapper

### Getting started and usage: Installation

> pip3 install tensornetwork

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,582,811 |
| Jupyter Notebook | 111,821 |
| Dockerfile | 730 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: graphviz, h5py, numpy, opt_einsum, scipy
- setup.py (capture: captured)
- dev_tools/Dockerfile (capture: captured)
- docs/Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 1868
- Forks at capture: 364
- Last updated: 2026-11-19T21:22:21Z
- Last pushed: 2023-09-04T14:48:58Z
- Topics: matrix-product-states, tensor-networks

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/google/TensorNetwork)
- [README](https://github.com/google/TensorNetwork/blob/master/README.md)
- [Issues](https://github.com/google/TensorNetwork/issues)
- [Releases](https://github.com/google/TensorNetwork/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
