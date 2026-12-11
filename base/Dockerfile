# syntax=docker/dockerfile:1
#
# The base image for Transpire's CI jobs: buildpack-deps:bookworm-curl plus
# what every job otherwise installed for itself on each run, namely mise and
# libatomic1 (mise's node needs it).
#
# mise is pinned, and its download is checked against the checksum the mise
# release publishes in SHASUMS256.txt. To upgrade, change MISE_VERSION and
# both checksums together.
FROM buildpack-deps:bookworm-curl

ARG TARGETARCH
ARG MISE_VERSION=2026.12.6
ARG MISE_SHA256_AMD64=78c52668fc94bc7e4b82a902f9a192f80296edd7a04990c4ff4da47d174ccdef
ARG MISE_SHA256_ARM64=1ce80ad2b79f13e322c33ae25ecb221b1951fc25c85d5c52a19d05d5d6772395

RUN apt-get update \
 && apt-get install -y --no-install-recommends libatomic1 \
 && rm -rf /var/lib/apt/lists/*

RUN case "$TARGETARCH" in \
      amd64) asset=x64; sum="$MISE_SHA256_AMD64" ;; \
      arm64) asset=arm64; sum="$MISE_SHA256_ARM64" ;; \
      *) echo "no mise checksum for architecture '$TARGETARCH'" >&2; exit 1 ;; \
    esac \
 && curl -fsSL -o /usr/local/bin/mise \
      "https://github.com/jdx/mise/releases/download/v${MISE_VERSION}/mise-v${MISE_VERSION}-linux-${asset}" \
 && echo "$sum  /usr/local/bin/mise" | sha256sum -c - \
 && chmod 755 /usr/local/bin/mise \
 && mise --version
