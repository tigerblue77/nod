# Nod self-host images

This branch holds no Nod source. It only publishes container images of the upstream
[n8n-io/nod](https://github.com/n8n-io/nod) self-host stack, which upstream builds and validates
but does not push to any registry.

Every day, and whenever it changes, `.github/workflows/publish-self-host-images.yml` looks for the newest upstream
`nod-vX.Y.Z` tag. When its images are not published yet, it checks that tag out, applies the
patches listed below, builds the images from upstream's own Dockerfiles, runs upstream's own stack
check (`deployment/self-host/check.mjs`) against them, and pushes them:

| Image | Built from |
| --- | --- |
| `ghcr.io/tigerblue77/nod-server` | `deployment/self-host/Dockerfile` |
| `ghcr.io/tigerblue77/nod-browser` | `Dockerfile.browser` |
| `ghcr.io/tigerblue77/nod-workspace` | `Dockerfile.workspace` |
| `ghcr.io/tigerblue77/nod-runtime` | the `runtime` image of upstream's `compose.yaml`, with `deployment/self-host/docker-proxy.mjs` copied in |

Upstream runs the runtime service from a stock Node image and bind-mounts `docker-proxy.mjs` from
the bundle directory. `nod-runtime` carries that file instead, so a deployment that pulls images
needs no file from the Nod source.

## Patches

`PATCHES`, in the workflow, lists branches of this repository whose commits are applied, in order,
on top of the upstream release before the build. Each is meant to be proposed upstream, and comes
out of the list once an upstream release ships it:

| Branch | What it does | Upstream |
| --- | --- | --- |
| `fix/allow-http-on-private-network` | `NOD_ALLOW_PRIVATE_HTTP=true` lets the server be opened over plain HTTP on a private network address | n8n-io/nod#2238 |
| `feat/password-sign-in` | `NOD_AUTH_PASSWORD` lets browsers sign in with a password, with failed attempts slowed down; the token keeps working | not proposed yet |

A patch that no longer applies fails the build with the commit's name, and nothing is pushed.

## Tags

| Tag | Content |
| --- | --- |
| `0.10.15-bdc8338-88b4b4b` | the release, with the patches whose branch heads start with those hashes, in `PATCHES` order |
| `0.10.15` | the release as upstream tagged it, only when `PATCHES` is empty |
| `latest` | the newest release, with the current patches |

Only `linux/amd64` is built. The day upstream publishes images of its own and ships every patch,
this branch and its packages are retired.
