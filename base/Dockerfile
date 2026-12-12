# The base image for Transpire's CI jobs: buildpack-deps plus mise,
# libatomic1 for the node that mise installs, and git and jq, which jobs
# would otherwise install with apt on every run.
FROM buildpack-deps:bookworm-curl

# mise's own image holds just its static binary. 2026.12.6, pinned by digest.
COPY --from=ghcr.io/jdx/mise:2026.12.6@sha256:69dd5e24afd791466468353c293028f47ec9e6cf198f27924285c539db8d01ee \
  /usr/local/bin/mise /usr/local/bin/mise

RUN apt-get update \
 && apt-get install -y --no-install-recommends git jq libatomic1 \
 && rm -rf /var/lib/apt/lists/*
