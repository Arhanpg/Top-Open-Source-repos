# PaddlePaddle/PaddleSpeech

- Company: Baidu
- Account: PaddlePaddle
- Repository: https://github.com/PaddlePaddle/PaddleSpeech
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:44:08+00:00

## Project purpose

(简体中文|English)

## Why this project is used

Easy-to-use Speech Toolkit including Self-Supervised Learning model, SOTA/Streaming ASR with punctuation, Streaming TTS with text frontend, Speaker Verification System, End-to-End Speech Translation and Keyword Spotting. Won NAACL2022 Best Demo Award.

## Core features

- 📦 **Ease of Use**: low barriers to install, CLI, Server, and Streaming Server is available to quick-start your journey.: 📦 **Ease of Use**: low barriers to install, CLI, Server, and Streaming Server is available to quick-start your journey.
  - Evidence: README.md#Features
- 🏆 **Align to the State-of-the-Art**: we provide high-speed and ultra-lightweight models, and also cutting-edge technology.: 🏆 **Align to the State-of-the-Art**: we provide high-speed and ultra-lightweight models, and also cutting-edge technology.
  - Evidence: README.md#Features
- 🏆 **Streaming ASR and TTS System**: we provide production ready streaming asr and streaming tts system.: 🏆 **Streaming ASR and TTS System**: we provide production ready streaming asr and streaming tts system.
  - Evidence: README.md#Features
- 💯 **Rule-based Chinese frontend**: our frontend contains Text Normalization and Grapheme-to-Phoneme (G2P, including Polyphone and Tone Sandhi). Moreover, we use: 💯 **Rule-based Chinese frontend**: our frontend contains Text Normalization and Grapheme-to-Phoneme (G2P, including Polyphone and Tone Sandhi). Moreover, we use self-defined linguistic rules to adapt Chinese context.
  - Evidence: README.md#Features
- 📦 **Varieties of Functions that Vitalize both Industrial and Academia**:: 📦 **Varieties of Functions that Vitalize both Industrial and Academia**:
  - Evidence: README.md#Features
- 🛎️ *Implementation of critical audio tasks*: this toolkit contains audio functions like Automatic Speech Recognition, Text-to-Speech Synthesis, Speaker Verifica: 🛎️ *Implementation of critical audio tasks*: this toolkit contains audio functions like Automatic Speech Recognition, Text-to-Speech Synthesis, Speaker Verification, KeyWord Spotting, Audio Classification, and Speech Translation, etc.
  - Evidence: README.md#Features
- 🔬 *Integration of mainstream models and datasets*: the toolkit implements modules that participate in the whole pipeline of the speech tasks, and uses mainstrea: 🔬 *Integration of mainstream models and datasets*: the toolkit implements modules that participate in the whole pipeline of the speech tasks, and uses mainstream datasets like LibriSpeech, LJSpeech, AIShell, CSMSC, etc. See also model list for more details.
  - Evidence: README.md#Features
- 🧩 *Cascaded models application*: as an extension of the typical traditional audio tasks, we combine the workflows of the aforementioned tasks with other fields : 🧩 *Cascaded models application*: as an extension of the typical traditional audio tasks, we combine the workflows of the aforementioned tasks with other fields like Natural language processing (NLP) and Computer Vision (CV).
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, C++, Shell, Perl, C, CMake, Java, Dockerfile, Jupyter Notebook, Makefile, Cython, Kotlin
- Frameworks/libraries: Unknown / not established
- Dependency names: ToJyutping, braceexpand, editdistance, g2pM, g2p_en, h5py, inflect, jsonlines, kaldiio, keyboard, librosa, loguru, matplotlib, myst-parser, nara_wpe, numpydoc, onnxruntime, opencc, paddlenlp, paddlepaddle, paddlespeech_ctcdecoders, paddlespeech_feat, pandas, pattern_singleton, ppdiffusers, praatio, prettytable, pypinyin, pypinyin-dict, python-dateutil, pyworld, recommonmark, resampy, sacrebleu, sphinx, sphinx-autobuild, sphinx-markdown-tables, sphinx_rtd_theme, textgrid, timer, typeguard, webrtcvad, websockets, yacs, zhon
- Build/package tools: CMake configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: demos/speech_web/speech_server/main.py, paddlespeech/s2t/exps/deepspeech2/bin/deploy/server.py, paddlespeech/s2t/training/cli.py, paddlespeech/t2s/training/cli.py

## Setup and usage

- Installation: We strongly recommend our users to install PaddleSpeech in **Linux** with *python>=3.8*.
- Quick Start: Developers can have a try of our models with PaddleSpeech Command Line or Python. Change --input to test your own audio/text and support 16k wav format audio.
- Quick Start: **You can also quickly experience it in AI Studio 👉🏻 PaddleSpeech API Demo**
- Quick Start: Test audio sample download
- Quick Start: wget -c https://paddlespeech.cdn.bcebos.com/PaddleAudio/zh.wav
- Quick Start: wget -c https://paddlespeech.cdn.bcebos.com/PaddleAudio/en.wav
- Quick Start Server: Developers can have a try of our speech server with PaddleSpeech Server Command Line.
- Quick Start Server: **You can try it quickly in AI Studio (recommend): SpeechServer**

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/PaddlePaddle/PaddleSpeech/blob/develop/README.md
- README SHA: 28846ccb3f8cb2468b30c3b5e87a75879b802341
- Manifests: setup.py, audio/CMakeLists.txt, audio/setup.py, docs/Makefile, docs/requirements.txt, runtime/CMakeLists.txt
- Sampled source files: demos/speech_web/speech_server/main.py, paddlespeech/s2t/exps/deepspeech2/bin/deploy/server.py, paddlespeech/s2t/training/cli.py, paddlespeech/t2s/training/cli.py
- Git tree state: captured
- Evidence fingerprint: d54b1dd110c132c1de0f947b32c95c96a1b73f36ee32f45014a188d0b30060b0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
