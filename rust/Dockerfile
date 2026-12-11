# The Rust image for Transpire's CI jobs: the official Rust slim image plus
# curl, ca-certificates, the rustfmt and clippy components, and mise.
FROM rust:1.95-slim-trixie

# mise's own image holds just its static binary. 2026.12.6, pinned by digest.
COPY --from=ghcr.io/jdx/mise:2026.12.6@sha256:69dd5e24afd791466468353c293028f47ec9e6cf198f27924285c539db8d01ee \
  /usr/local/bin/mise /usr/local/bin/mise

RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*

RUN rustup component add rustfmt clippy
