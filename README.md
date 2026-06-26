# Devcontainers

This repo publishes one shared devcontainer base image plus project-specific
tool images built from `mise.toml` with `mise oci`.

## Images

| Image name | Path              | Source       | Purpose                        | Published by CI |
| ---------- | ----------------- | ------------ | ------------------------------ | --------------- |
| `base`     | `images/base`     | Devcontainer | Shared Ubuntu/code-server base | Yes             |
| `mise-k8s` | `images/mise-k8s` | `mise oci`   | Kubernetes development tools   | Yes             |

Project images live under `images/<name>/mise.toml` and are built with
`mise oci`, which creates one OCI layer per installed tool. CI builds them on
top of the published `base` image by default.

## CI Publishing

Workflows:

- `.github/workflows/base-image.yaml`
- `.github/workflows/project-images.yaml`

- Release tags use `<image>/vX.Y.Z`.
- `base/vX.Y.Z` runs the base-image workflow and builds `images/base` with
  `devcontainers/ci`.
- Any other matching tag, such as `mise-k8s/vX.Y.Z`, runs the project-images
  workflow and builds `images/<image>/mise.toml` with `mise oci`.

Published tags:

- `ghcr.io/<owner>/<repo>/<image>:<version>`
- `ghcr.io/<owner>/<repo>/<image>:latest`

Project image releases default to `ghcr.io/<owner>/<repo>/base:latest`. Set the
repository variable `DEVCONTAINER_BASE_IMAGE` to pin a full base image
reference, or `DEVCONTAINER_BASE_IMAGE_TAG` to pin a different tag of the
published `base` image.

`mise oci` currently pulls base images anonymously. Because project image
releases default to `ghcr.io/<owner>/<repo>/base`, that package must be public
unless `DEVCONTAINER_BASE_IMAGE` points at another anonymously readable image.

## Releasing

```bash
git tag base/v0.1.0
git push origin base/v0.1.0

git tag mise-k8s/v0.1.0
git push origin mise-k8s/v0.1.0
```
