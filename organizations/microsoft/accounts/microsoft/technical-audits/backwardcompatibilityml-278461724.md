# microsoft/BackwardCompatibilityML

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/BackwardCompatibilityML
- Default branch: dev
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:31:48+00:00

## Project purpose

Updates that may improve an AI system’s accuracy can also introduce new and unanticipated errors that damage user trust. Updates that introduce new errors can also break trust between software components and machine learning models, as these errors are propagated and compounded throughout larger integrated AI systems. The Backward Compatibility ML library is an open-source project for evaluating AI system updates in a new way for increasing system reliability and human trust in AI predictions for actions.

## Why this project is used

Project for open sourcing research efforts on Backward Compatibility in Machine Learning

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HTML, Python, TypeScript, CSS, JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @babel/core, @babel/preset-env, @babel/preset-react, @babel/preset-typescript, @fluentui/react, @pmmmwh/react-refresh-webpack-plugin, @testing-library/jest-dom, @testing-library/react, @types/jest, @types/react, @types/react-dom, @types/react-redux, @types/redux, Jinja2, Pillow, axios, babel-core, babel-jest, babel-loader, babel-minify-webpack-plugin, babel-polyfill, babel-preset-es2015, babel-preset-stage-0, cross-env, css-loader, d3, file-loader, greenlet, html-webpack-plugin, jest, jquery, lodash, mini-css-extract-plugin, mlflow, numpy, plotly.js-dist, rai_core_flask, react, react-dom, react-redux, react-refresh, react-test-renderer, redux, redux-logger, redux-thunk, request, request-promise, scikit-learn, source-map-loader, style-loader, tensorboard, tensorboard-plugin-wit, tensorflow, tensorflow-datasets, tensorflow-estimator, tensorflow-metadata, torch, ts-jest, ts-loader, ts-node, typescript, webpack, webpack-cli, webpack-dev-server
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: development/compatibility-analysis/app.py, development/model-comparison/app.py, backwardcompatibilityml/__init__.py, backwardcompatibilityml/comparison_management.py

## Setup and usage

- Getting Started: 1. Setup a Python virtual environment or Conda environment and activate it.
- Getting Started: 2. From within the root folder of this project do pip install -r requirements.txt
- Getting Started: 3. From within the root folder do npm install
- Getting Started: 4. From within the root folder of this project do npm run build && pip install -e . or NODE_ENV=production npx webpack && pip install -e .
- Getting Started: 5. You should now be able to import the backwardcompatibilityml module and use it.

## Limitations and caveats

- Compatibility Analysis Widget: - Open a new terminal and within the project root folder do FLASK_ENV=development FLASK_APP=development/compatibility-analysis/app.py flask run --host 0.0.0.0 --port 5000 on Linux or set FLASK_ENV=development && set FLASK_APP=development\compatibility-analysis\app.py && flask run --host 0.0.0.0 --port 5000 on Windows. This will start the Flask serv
- Compatibility Analysis Widget: - Open a new terminal, then from within the project root folder do npm run start-compatibility-analysis
- Compatibility Analysis Widget: - Open your browser and point it to http:// :3000

## Evidence and provenance

- README: https://github.com/microsoft/BackwardCompatibilityML/blob/dev/README.md
- README SHA: 3e4b315e801cf0661e05a251d8b70b0994c99ce8
- Manifests: package.json, requirements.txt, setup.py, docs/Makefile
- Sampled source files: development/compatibility-analysis/app.py, development/model-comparison/app.py, backwardcompatibilityml/__init__.py, backwardcompatibilityml/comparison_management.py
- Git tree state: captured
- Evidence fingerprint: 69161483c550e796a2edf0bed448efe2c6a52244aeca5ba4095f5bbbf250b489

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
