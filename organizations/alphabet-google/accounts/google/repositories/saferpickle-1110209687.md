# google/saferpickle

- Company: Alphabet (Google)
- GitHub account: [https://github.com/google](https://github.com/google)
- Mapping status: verified
- Repository: [google/saferpickle](https://github.com/google/saferpickle)
- Default branch: main
- README: [Open upstream README](https://github.com/google/saferpickle/blob/main/README.md)
- README blob SHA: d41dea31e15806030414727115b69bfe98346ca8
- README bytes captured: 4123
- README truncated at capture limit: False
- Repository ID: 1110209687
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T07:24:43+00:00

### Short excerpt (up to 300 words)

> You can install SaferPickle SaferPickle employs a two-tiered You can use the

### README headings

- SaferPickle
- How it Works
- Installation
- Usage
- 1. Security Scan a Pickle File
- 2. Auto-hook Pickle Unpickling
- Now, any call to pickle.load() or pickle.loads() will be protected.
- For example, if you try to load a malicious pickle file, it will raise
- a safer_pickle.UnsafePickleDetectedError.
- 3. Use `safer_pickle.load()` and `safer_pickle.loads()`
- This will raise a safer_pickle.UnsafePickleDetectedError if the pickle is unsafe
- You can also use a strict check, which is more aggressive in detecting
- potentially malicious content.
- If you trust the source of the pickle file, you can bypass the security scan.
- 4. Command-Line Interface (CLI)
- Contributing
- License
- Disclaimer

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installation

> You can install SaferPickle

### Architecture and design: How it Works

> SaferPickle employs a two-tiered

### Limitations and security: 1. Security Scan a Pickle File

> You can use the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 232,741 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: absl-py, immutabledict
- setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 28
- Forks at capture: 7
- Last updated: 2026-11-17T16:07:03Z
- Last pushed: 2026-11-25T17:11:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/google/saferpickle)
- [README](https://github.com/google/saferpickle/blob/main/README.md)
- [Issues](https://github.com/google/saferpickle/issues)
- [Releases](https://github.com/google/saferpickle/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
