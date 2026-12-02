# microsoft/AI-For-Beginners

- Catalogue company: Microsoft
- GitHub account: [microsoft](https://github.com/microsoft)
- Repository: https://github.com/microsoft/AI-For-Beginners
- Default branch inspected: main
- Repository ID: 344190478
- License: MIT
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package configuration and selected implementation/documentation files inspected; no build, tests, deployment, device integration or model runtime executed.
- Confidence: high for documented features/source changes; medium for stack/target compatibility.

## Project purpose

AI for Beginners is a free, open-source educational curriculum intended to teach Artificial Intelligence concepts through 24 lessons arranged as a 12-week course. It combines written lesson material, sketchnotes, exercises, quizzes and notebook-based programming examples.

## Why this project is used

Students, instructors and self-learners use the curriculum as a structured introduction to AI and selected machine-learning topics, moving from foundational concepts into neural networks, computer vision, natural-language processing, reinforcement learning and practical applications.

## Core features

- **Structured 12-week curriculum:** The course organizes 24 lessons into a guided sequence with lesson pages, reading materials, practical tasks and suggested study progression.
- **Pre-lecture and post-lecture quizzes:** Lesson pages link to online quizzes to check prerequisite knowledge and reinforce the concepts covered in each section.
- **Notebook-based practical exercises:** The repository contains Jupyter notebooks and code examples that let learners experiment with algorithms, datasets, neural networks and AI workflows.
- **AI and machine-learning topic coverage:** The lesson structure covers AI fundamentals, neural networks, genetic algorithms, computer vision, NLP, reinforcement learning and real-world AI examples.
- **Python ecosystem examples:** The root requirements include libraries such as TensorFlow, Keras, TensorFlow Datasets/Hub, NLTK, Gensim, pandas, scikit-image, Gym, Pillow and supporting notebook tools.
- **Localized lesson content:** The repository provides translated lesson material and sketchnotes for learners using languages other than English.
- **Interactive quiz frontend:** The `etc/quiz-app` subproject is a Vue 2 application with Vue Router and Vue I18n, built with Vue CLI, for serving interactive quizzes.
- **Instructor/learner documentation:** Lesson pages include conceptual explanations, sketchnotes, external references, discussion prompts and links to practical resources.

## Technology stack

- Languages: Python, Jupyter Notebook, Markdown, JSON, JavaScript, HTML/CSS
- Frameworks/libraries: Jupyter; TensorFlow; Keras; TensorFlow Datasets; TensorFlow Hub; NLTK; Gensim; Gym; Vue 2.6; Vue Router; Vue I18n
- Dependencies: gensim 4.3.3, gym 0.26.2, keras 3.15.0, tensorflow 2.17.0, tensorflow-datasets 4.9.6, tensorflow-hub 0.16.1, nltk 3.10.4, pandas 2.2.2, scikit-image 0.24.0, Pillow 13.0.0, Vue 2.6.11, vue-router 3.4.9, vue-i18n 8.28.2
- Build/package tools: Python requirements/pip environment; Jupyter Notebook; Vue CLI 5; npm for quiz-app; Binder / Dev Container configuration
- Runtimes: Python environment for lesson notebooks; root requirements are a shared teaching environment, not a single deployable package; Node.js for the separate quiz frontend
- Databases/storage: Not established / not applicable
- Infrastructure: Online quiz links and notebook/binder resources; no required backend service is established by the lesson repository
- Platforms: Browser-based learning resources; Jupyter/Notebook environments; Local Python environments; Vue quiz frontend

## Setup and usage

- Start with the repository's main README and follow the 24-lesson sequence; each lesson page contains reading material, exercises, sketchnotes and quiz links.
- For notebook exercises, create a Python environment using the repository's root requirements or the environment-specific requirements under `.devcontainer` or `binder`; the packages span several independent lesson topics.
- Use the relevant lesson notebook and dataset references for practical activities. The root requirements include TensorFlow/Keras, NLTK, Gensim, Gym and image/data libraries; individual lessons may have additional setup needs.
- To run the separate quiz frontend, install dependencies under `etc/quiz-app` and use its Vue CLI `serve`/`build` scripts; this frontend is independent from the lesson notebook environment.
- README, selected introductory and neural-network lesson pages, root requirements.txt and the quiz app package.json were inspected; no notebook, quiz site, training exercise or course deployment was run.

## Limitations and caveats

- This repository is primarily educational content, not a single production AI application or reusable model framework.
- The root requirements file aggregates libraries for multiple lessons; not every notebook uses every dependency, and some lessons may require separate data/model downloads.
- The quiz frontend uses Vue 2.6 and Vue CLI 5; compatibility with current Node.js tooling should be checked before maintaining or redeploying it.
- The curriculum explains foundational ideas and selected practical examples; it is not a comprehensive or current reference for every modern AI/ML subfield.
- No notebook was executed, model trained, quiz frontend built or hosted, or course exercise independently reproduced.

## Evidence and provenance

- Upstream README: https://github.com/microsoft/AI-For-Beginners/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `c92ed866774d5d434be5a322aa1638d0ac8766e7`
- Build/package metadata inspected: requirements.txt, .devcontainer/requirements.txt, binder/requirements.txt, etc/quiz-app/package.json
- Selected source/documentation files inspected: README.md, lessons/1-Intro/README.md, lessons/3-NeuralNetworks/README.md, requirements.txt, etc/quiz-app/package.json
- Company/account mapping: verified in `config/company_accounts.csv`; repository-specific status, deprecation and branch caveats are stated above.
- This is a manual documentation/manifest/selected-source review, not an exhaustive source-code, build, test, security, deployment or performance audit.
