# GoogleCloudPlatform/compute-video-demo-puppet

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/compute-video-demo-puppet
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:23:07+00:00

## Project purpose

compute-demo-puppet ========================

## Why this project is used

Supporting details for the Using Puppet and Compute Engine video demo

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Puppet
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Quick Start with Puppet Enterprise: These instructions assume you have installed and configured the Google Cloud
- Quick Start with Puppet Enterprise: SDK from the previous step. They also assume you have installed
- Quick Start with Puppet Enterprise: Though Puppet Enterprise is free to use for this demo, you may skip this section
- Quick Start with Puppet Enterprise: to use instructions for an open-source Puppet Master.
- Quick Start with Puppet Enterprise: 1. Install the Google Compute Engine Puppet module
- Quick Start with Puppet Enterprise: puppet module install puppetlabs-gce_compute
- Quick Start with Puppet Enterprise: 2. Bring up a GCE instance that will auto-install the PE Master
- Quick Start with Puppet Enterprise: puppet apply compute-video-demo-puppet/manifests/master_up.pp --certname=myproject

## Limitations and caveats

- Google Cloud Platform Project: 1. You will need to create a Google Cloud Platform Project as a first step.
- Google Cloud Platform Project: Make sure you are logged in to your Google Account (gmail, Google+, etc) and
- Google Cloud Platform Project: point your browser to https://console.developers.google.com/. You should see a
- Google Cloud Platform Project: page asking you to create your first Project.
- Google Cloud Platform Project: 2. When creating a Project, you will see a pop-up dialog box. You can specify
- Google Cloud Platform Project: custom names but the *Project ID* is globally unique across all Google Cloud
- Google Cloud Platform Project: 3. It's OK to create a Project first, but you will need to set up billing
- Google Cloud Platform Project: before you can create any virtual machines with Compute Engine. Look for the

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/compute-video-demo-puppet/blob/master/README.md
- README SHA: 62f41eccbd6322dc4850694a74eb26c3d5eb2903
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: a80aca08fd1a42a5471ab9b67f4489da7e75590a2c5a6b87e74ede78646fe2af

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
