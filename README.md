# ci-images

Container images for Transpire's CI jobs, public so any runner can pull them
without credentials.

Each directory is one image, built for `linux/amd64` and `linux/arm64` and
published as `ghcr.io/transpire-dev/ci-images/<directory>:sha-<commit>` on
every push to `main`. Pin jobs to a `sha-` tag, or to its digest.

| Image  | Contents |
|--------|----------|
| `base` | `buildpack-deps:bookworm-curl`, `libatomic1`, and `mise` (copied from `ghcr.io/jdx/mise`, pinned by digest) at `/usr/local/bin/mise` |
| `rust` | `rust:1.95-slim-trixie`, `curl`, `ca-certificates`, the `rustfmt` and `clippy` components, and `mise` (copied from `ghcr.io/jdx/mise`, pinned by digest) at `/usr/local/bin/mise` |

To add an image, create its directory with a `Dockerfile` and add the
directory's name to both `image:` lists in `.github/workflows/build.yml`.
