# mise-k8s

Kubernetes development image built with `mise oci`.

## Configuration

- Parent image: declared in `mise.toml` under `[oci].from`
- Lockfile: `mise.lock`
- Runtime user: `vscode`
- Tools:
  - `kubectl`
  - `helm`
  - `kustomize`
  - `kind`
  - `k9s`
  - `kubectx`
  - `stern`
  - `jq`
  - `yq`
