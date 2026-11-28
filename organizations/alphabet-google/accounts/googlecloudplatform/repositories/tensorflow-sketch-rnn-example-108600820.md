# GoogleCloudPlatform/tensorflow-sketch-rnn-example

- Company: Alphabet (Google)
- GitHub account: [https://github.com/GoogleCloudPlatform](https://github.com/GoogleCloudPlatform)
- Mapping status: official-project-linked
- Repository: [GoogleCloudPlatform/tensorflow-sketch-rnn-example](https://github.com/GoogleCloudPlatform/tensorflow-sketch-rnn-example)
- Default branch: master
- README: [Open upstream README](https://github.com/GoogleCloudPlatform/tensorflow-sketch-rnn-example/blob/master/README.md)
- README blob SHA: 9227162df5afc06eb37a2c1161422a397b779f31
- README bytes captured: 4863
- README truncated at capture limit: False
- Repository ID: 108600820
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T18:49:55+00:00

### Short excerpt (up to 300 words)

> 1. A Google Cloud

### README headings

- TensorFlow Sketch-RNN pre-trained model demo
- Products
- Language
- Prerequisites
- Do this first
- Install packages
- apt-get update
- apt-get install -y build-essential python-pip unzip python-cairosvg git
- pip install ipython==5.5.0 rdp==0.8 svgwrite==1.1.6 tensorflow==1.3.0 Flask==0.12.2
- pip install magenta
- Download the pre-trained model binaries
- mkdir -p /opt/sketch_demo/models
- cd /opt/sketch_demo/models
- curl -OL http://download.magenta.tensorflow.org/models/sketch_rnn.zip
- unzip sketch_rnn.zip
- Install the demo application
- cd $HOME
- git clone https://github.com/GoogleCloudPlatform/tensorflow-sketch-rnn-example.git
- cp -a tensorflow-sketch-rnn-example/sketch_demo /opt/
- cp /opt/sketch_demo/sketch_demo.service /etc/systemd/system/
- Launch the demo application
- systemctl daemon-reload
- systemctl enable sketch_demo
- systemctl start sketch_demo
- systemctl status sketch_demo

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> 1. A Google Cloud

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 7,971 |
| HTML | 4,925 |
| Shell | 1,543 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 10
- Forks at capture: 6
- Last updated: 2026-11-02T10:08:49Z
- Last pushed: 2017-10-27T23:37:51Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/GoogleCloudPlatform/tensorflow-sketch-rnn-example)
- [README](https://github.com/GoogleCloudPlatform/tensorflow-sketch-rnn-example/blob/master/README.md)
- [Issues](https://github.com/GoogleCloudPlatform/tensorflow-sketch-rnn-example/issues)
- [Releases](https://github.com/GoogleCloudPlatform/tensorflow-sketch-rnn-example/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
