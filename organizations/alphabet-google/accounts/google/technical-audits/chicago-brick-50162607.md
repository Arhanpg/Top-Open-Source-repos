# google/chicago-brick

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/chicago-brick
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:07:56+00:00

## Project purpose

To use this software, first download and install deno.

## Why this project is used

Software that displays content on a multi-node video wall.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Shell, HTML, GLSL, CSS, SCSS
- Frameworks/libraries: Unknown / not established
- Dependency names: babel-cli, babel-plugin-transform-object-rest-spread, babel-preset-es2015, babel-preset-react, babelify, browserify, chai, debug, express, gulp, gulp-if, gulp-sass, gulp-sourcemaps, gulp-uglify, gulp-util, husky, jquery, mkdirp, mocha, react, react-ace, react-addons-linked-state-mixin, react-bootstrap, react-dom, react-redux, react-router, react-router-redux, reactify, redux, redux-logger, redux-thunk, release-it, socket.io, underscore, vinyl-buffer, vinyl-source-stream, watchify
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: extras/chicago-brick-live/editor-server/app/js/actions/index.js, extras/chicago-brick-live/editor-server/app/js/app.js, extras/chicago-brick-live/editor-server/app/js/components/App.js, extras/chicago-brick-live/editor-server/app/js/components/index.js

## Setup and usage

- Quick Start: To use this software, first download and install deno.
- Quick Start: Next, clone the repo to your machine:
- Quick Start: $ git clone https://github.com/google/chicago-brick.git
- Quick Start: Then, to run the server in 1x1 mode with the gears module:
- Quick Start: chicago-brick$ ./bin/run_1x1.sh -m gears
- Quick Start: This should open a Chrome window to http://localhost:3000/?config=0,0,1920,1080.
- Quick Start: You should be able to see some gears rotating. If you don't see that, try
- Quick Start: running the npm install command again.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/chicago-brick/blob/master/README.md
- README SHA: 911e46efc2e1c98dfc4acbe43088d5b60f1e8285
- Manifests: package.json, extras/chicago-brick-live/package.json
- Sampled source files: extras/chicago-brick-live/editor-server/app/js/actions/index.js, extras/chicago-brick-live/editor-server/app/js/app.js, extras/chicago-brick-live/editor-server/app/js/components/App.js, extras/chicago-brick-live/editor-server/app/js/components/index.js
- Git tree state: captured
- Evidence fingerprint: 20d24dd967825df83e36baf97fa925a739ba5ce1f116a08f604f17a361a68bad

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
