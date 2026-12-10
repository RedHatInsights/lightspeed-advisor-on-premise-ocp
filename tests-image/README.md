# Test Infrastructure

This directory contains the test runtime image and test suites for Lightspeed Advisor Self-Managed.

## Directory Structure

```
tests-image/
├── Dockerfile         # Test runtime image (all deps, no test code)
└── requirements.txt   # Python test dependencies
```

## Test Runtime Image

The `Dockerfile` builds a runtime image with all test tooling pre-installed (Python, pytest, curl, tar, jq). Test code is **not** included in the image -- it is cloned at runtime from the PR or branch being tested.

The `oc` CLI is baked into the image.

### CI Pipelines

The test image has two Tekton pipelines in `.tekton/`:

- **`lightspeed-advisor-self-managed-tests-push.yaml`** -- Builds and pushes the image on merge to `main`. Only triggers when `tests-image/Dockerfile` or `tests-image/requirements.txt` change.
- **`lightspeed-advisor-self-managed-tests-pull-request.yaml`** -- Build validation only. Verifies the Dockerfile builds successfully on PRs but the resulting image is not used for testing. Security scans are skipped. Only triggers when `tests-image/Dockerfile` or `tests-image/requirements.txt` change.

### Image Location

The image is private and hosted at:

```
quay.io/ccxdev/lightspeed-advisor-self-managed-tests:latest
```

The repository is managed directly in the `ccxdev` Quay org (not via Konflux ImageRepository/Component CRs, to avoid SNAPSHOT coordination issues). Push credentials are stored as a `dockerconfigjson` Secret in the `obsint-processing-tenant` namespace, linked to the pipeline service account.

For Prow periodic jobs, the image will need to be made accessible separately. See `TODO.md` for options.

## Adding Dependencies

- **Python packages:** Add to `requirements.txt`, the image will be rebuilt on next merge.
- **System packages:** Add to the `microdnf install` line in `Dockerfile`.
- **New dependency in a PR:** If a PR introduces a test that needs a new dep not yet in the image, install it at runtime as an escape hatch (e.g. `pip install <pkg>` in the test entrypoint). Then update `requirements.txt` or `Dockerfile` in the same PR so the image is rebuilt on merge.
