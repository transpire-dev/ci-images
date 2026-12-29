# ci-images

Container images for Transpire's CI jobs, public so any runner can pull them
without credentials.

Each directory is one image, built for `linux/amd64` and `linux/arm64` and
published as `ghcr.io/transpire-dev/ci-images/<directory>:sha-<commit>` on
every push to `main`. Pin jobs to a `sha-` tag, or to its digest.

| Image  | Contents |
|--------|----------|
| `base` | `buildpack-deps:bookworm-curl`, `libatomic1`, and `mise` (copied from `ghcr.io/jdx/mise`, pinned by digest) at `/usr/local/bin/mise` |
| `rust` | `rust:1.95-slim-trixie`, the `rustfmt` and `clippy` components, and `mise` (copied from `ghcr.io/jdx/mise`, pinned by digest) at `/usr/local/bin/mise` |
| `frappe-bench` | `buildpack-deps:bookworm` with Python 3.14, Node 24, yarn 1.22.22, `uv` and `bench`, the Redis server, the MariaDB and PostgreSQL clients, the libraries Frappe builds against, and the system libraries Playwright's Chromium needs. For Frappe bench jobs and local benches; runs as any user |

To add an image, create its directory with a `Dockerfile` and add the
directory's name to both `image:` lists in `.github/workflows/build.yml`.
