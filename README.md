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
top of the `[oci].from` image declared in `mise.toml`.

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

Project image parent images are declared in each image's `mise.toml` under
`[oci].from`.

Project images commit their generated `mise.lock` files. CI installs the locked
tools and builds the OCI image with `--locked`, so tool versions do not drift
at release time.

`mise oci` currently pulls parent images anonymously. Any parent image declared
in `mise.toml` must therefore be anonymously readable by the GitHub Actions
runner.

## Releasing

```bash
git tag base/v0.1.0
git push origin base/v0.1.0

git tag mise-k8s/v0.1.0
git push origin mise-k8s/v0.1.0
```

## Updating Tool Locks

Run the `Refresh mise locks` workflow manually. It refreshes every
`images/<name>/mise.lock` file for `linux-x64` and opens a pull request if any
tool versions or checksums changed.
