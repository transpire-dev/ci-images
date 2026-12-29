# The image for Frappe bench jobs, and for a local bench in a container. Jobs
# run as an unprivileged user with HOME=/tmp and no apt-get, so everything a
# bench needs is installed here, in places every user can read.
FROM node:24.24.0-trixie@sha256:d1ad65ef0c4244223de9fb5fb5752cf756231585484fd1de67e1d66e156ca4c5 AS node

# trixie's SQLite is 3.46. Frappe Books' tests need 3.44 or newer (CONCAT_WS).
FROM buildpack-deps:trixie

# Python, Node and uv come from their official images, pinned by digest.
# Python's and Node's are themselves built on buildpack-deps:trixie, so
# their /usr/local trees run here unchanged.
COPY --from=python:3.14.11-trixie@sha256:1a2244eb9c1f40330594e20bc12c862ec8c3aba4ad6f8d027305f24e5330f561 \
  /usr/local /usr/local
COPY --from=node \
  /usr/local /usr/local
# The node image keeps yarn 1.22.22 in /opt, linked from /usr/local/bin.
COPY --from=node \
  /opt/yarn-v1.22.22 /opt/yarn-v1.22.22
COPY --from=ghcr.io/astral-sh/uv:0.14.0@sha256:63f073253f2826c7776cfd6072c08003422c4ada0ed87c7edc734ad2358f2c7f \
  /uv /uvx /usr/local/bin/
# Lets the loader find libpython.
RUN ldconfig

# What Frappe develop's CI installs for a bench and its three databases.
# git, flock and timeout are already in the base.
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      libcups2-dev libharfbuzz-subset0 libmariadb-dev libpango-1.0-0 \
      mariadb-client postgresql-client redis-server \
 && rm -rf /var/lib/apt/lists/*

# The system libraries and fonts Chromium needs. The version matches
# @playwright/test in Frappe Books' frontend/yarn.lock; the browser itself is
# downloaded by the job, to match whatever Playwright it installs.
RUN npx --yes playwright@1.66.0 install-deps chromium \
 && rm -rf /var/lib/apt/lists/* /root/.npm

# bench goes in /opt, since uv's default is under root's home.
RUN UV_TOOL_DIR=/opt/uv-tools UV_TOOL_BIN_DIR=/usr/local/bin \
    uv tool install --no-cache --python /usr/local/bin/python3.14 \
      frappe-bench==5.32.0

# A job's uid has no passwd entry, so bench's getpass.getuser() finds no user
# name and fails before it starts. It reads this first.
ENV USER=frappe
# Without it the locale is POSIX, and tools assume ASCII.
ENV LANG=C.UTF-8
