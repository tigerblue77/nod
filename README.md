# Nod self-host images

This branch holds no Nod source. It only publishes container images of the upstream
[n8n-io/nod](https://github.com/n8n-io/nod) self-host stack, which upstream builds and validates
but does not push to any registry.

Every day, `.github/workflows/publish-self-host-images.yml` looks for the newest upstream
`nod-vX.Y.Z` tag. When its images are not published yet, it checks that tag out, builds the
three images from upstream's own Dockerfiles, runs upstream's own stack check
(`deployment/self-host/check.mjs`) against them, and pushes them:

| Image | Built from |
| --- | --- |
| `ghcr.io/tigerblue77/nod-server` | `deployment/self-host/Dockerfile` |
| `ghcr.io/tigerblue77/nod-browser` | `Dockerfile.browser` |
| `ghcr.io/tigerblue77/nod-workspace` | `Dockerfile.workspace` |

Each image is tagged with the release version (`0.10.15`), and `latest` follows the newest
release. Only `linux/amd64` is built.

Nothing here changes Nod. The day upstream publishes images of its own, this branch and its
packages are retired.
