# google/NeuroNER-CSPMC

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/NeuroNER-CSPMC
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:59:04+00:00

## Project purpose

In the paper *Customization Scenarios for De-identification of Clinical Notes* by Hartman et al. from Google LLC, we used a text de-identification system that's very similar to this code. This code is based on NeuroNER, an open source program that performs named-entity recognition (NER). Website: neuroner.com.

## Why this project is used

In the paper *Customization Scenarios for De-identification of Clinical Notes* by Hartman et al. from Google LLC, we used a text de-identification system that's very similar to this code. This code is based on NeuroNER, an open source program that performs named-entity recognition (NER). Website: neuroner.com.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Perl, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: absl-py, ipython, matplotlib, more_itertools, networkx, numpy, pandas, plumbum, pycorenlp, scikit-learn, scipy, spacy, tensorflow
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: neuroner/__main__.py, .travis_install_ubuntu.sh, neuroner/__init__.py, neuroner/brat_to_conll.py

## Setup and usage

- Installation: For GPU support, GPU requirements for Tensorflow must be satisfied. If your system does not meet these requirements, you should use the CPU version. To install neuroner:

## Limitations and caveats

- Installing Perl (platform dependent): Perl is required because the official CoNLL-2003 evaluation script is written in this language: http://strawberryperl.com. For Unix and Mac OSX systems, Perl should already be installed. For Windows systems, you may need to install it.

## Evidence and provenance

- README: https://github.com/google/NeuroNER-CSPMC/blob/master/README.md
- README SHA: 9a0d8e1891967dbba820b49633571d48abdfdc63
- Manifests: requirements.txt, setup.py
- Sampled source files: neuroner/__main__.py, .travis_install_ubuntu.sh, neuroner/brat_to_conll.py
- Git tree state: captured
- Evidence fingerprint: c86d318ee01b165d4a455cf3b95ecdc4d0e860e39fe1a94a673c9cc077959820

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
