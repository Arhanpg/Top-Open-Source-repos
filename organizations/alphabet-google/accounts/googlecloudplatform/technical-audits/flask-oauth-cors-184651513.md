# GoogleCloudPlatform/flask-oauth-cors

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/flask-oauth-cors
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:34:16+00:00

## Project purpose

> A small class that helps with authentication and CORS for HTTP-triggered cloud functions written in Python and hosted on GCP.

## Why this project is used

Authentication and CORS helper for Python cloud functions

## Core features

- Responds correctly and configurably to the HTTP OPTIONS method used by browsers to do pre-flight checks as part of CORS: Responds correctly and configurably to the HTTP OPTIONS method used by browsers to do pre-flight checks as part of CORS
  - Evidence: README.md#Features
- Retrieves an OAuth2 token supplied in the Authorization HTTP header, validates it, and then fetches the information encoded by the token: Retrieves an OAuth2 token supplied in the Authorization HTTP header, validates it, and then fetches the information encoded by the token
  - Evidence: README.md#Features
- Gives you back either a valid token, or a response to send back to the user in case a valid token can't be found: Gives you back either a valid token, or a response to send back to the user in case a valid token can't be found
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: google-api-python-client, google-auth, setuptools, twine, wheel
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: gcloud_flask_oauth_cors/__init__.py, gcloud_flask_oauth_cors/auth.py, setup.py

## Setup and usage

- Installation: python3 -m pip install --user gcloud-flask-oauth-cors
- Usage: - Create an OAuth client ID.
- Usage: - Pass the OAuth client ID as an environment variable to your cloud function.
- Usage: Then, you can use the following:
- Usage: import gcloud_flask_oauth_cors as oauth
- Usage: def my_function_name(request):
- Usage: auth = oauth.Auth(os.getenv("OAUTH_CLIENT_ID"))
- Usage: id_info = auth.get_id_info(request)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/flask-oauth-cors/blob/master/README.md
- README SHA: 0c06fbf2f354b79422a76da298a00fbf9833309a
- Manifests: Makefile, requirements.txt, setup.py
- Sampled source files: gcloud_flask_oauth_cors/__init__.py, gcloud_flask_oauth_cors/auth.py, setup.py
- Git tree state: captured
- Evidence fingerprint: a42f0f52446713ee87c9d14bff39bc8db1a2c3d61d71faa346e842ad68ebb421

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
