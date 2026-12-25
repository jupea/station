# Debian 13 (trixie) keeps Python 3.13 and glibc, while the official Node
# image provides a tested Node/npm install. Node 26 is the current LTS line.
FROM node:26-trixie-slim

ARG GO_VERSION=1.27.5
ARG RUST_VERSION=1.101.0

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    TZ=UTC \
    PATH=/usr/local/go/bin:/home/node/go/bin:/home/node/.cargo/bin:/home/node/.local/bin:$PATH \
    COLORTERM=truecolor \
    EDITOR=vi \
    VISUAL=vi

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# System packages and the native build toolchain. Keep the convenience CLI
# tools deliberately small; extra tools can be installed later with sudo.
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates \
      curl \
      git \
      less \
      openssh-client \
      sudo \
      build-essential \
      pkg-config \
      python3 \
      python3-dev \
      python3-pip \
      libssl-dev \
      libffi-dev \
      zlib1g-dev \
      libsqlite3-dev \
      liblzma-dev \
      jq \
      htop \
      procps \
      shellcheck \
      fd-find \
      ripgrep \
      vim-tiny \
    && ln -sf "$(command -v fdfind)" /usr/local/bin/fd \
    && ln -sf /usr/bin/python3 /usr/local/bin/python \
    && rm -rf /var/lib/apt/lists/*

# Go: official multi-arch tarball.
RUN set -eux; \
    goarch="$(dpkg --print-architecture)"; \
    case "${goarch}" in \
      amd64|arm64) ;; \
      *) echo "unsupported architecture: ${goarch}" >&2; exit 1 ;; \
    esac; \
    curl -fsSLo /tmp/go.tgz \
      "https://go.dev/dl/go${GO_VERSION}.linux-${goarch}.tar.gz"; \
    tar -C /usr/local -xzf /tmp/go.tgz; \
    rm -f /tmp/go.tgz; \
    go version

# uv: Python version/project manager. Debian's python3 is available by
# default; use `uv python install 3.14` when a project needs another version.
RUN curl -LsSf https://astral.sh/uv/install.sh \
      | env UV_INSTALL_DIR=/usr/local/bin UV_NO_MODIFY_PATH=1 sh \
    && uv --version

# OpenCode CLI.
RUN --mount=type=cache,target=/root/.npm \
    npm install -g "@opencode/cli"

# Passwordless sudo for the non-root user.
RUN echo "node ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/node \
    && chmod 0440 /etc/sudoers.d/node

# Browser system libraries. Browsers themselves are installed as `node` below.
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    npx --yes "playwright" install-deps chromium \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /home/node/code && chown node:node /home/node/code

USER node

# Rust: install as node so ~/.cargo and ~/.rustup stay node-owned.
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \
      | sh -s -- -y --profile minimal --default-toolchain "${RUST_VERSION}" \
        --component rustfmt --component clippy \
    && ~/.cargo/bin/rustc --version \
    && ~/.cargo/bin/cargo --version

# Chromium is the only browser; --no-shell skips the separate headless shell.
# Full Chromium covers headed and new headless use (Playwright headless launches
# need channel: 'chromium' so they pick full Chromium, not the missing shell).
# This is Playwright's patched browser, not the system package.
# It lands in /home/node/.cache/ms-playwright.
RUN npx --yes "playwright" install --no-shell chromium \
    && npx --yes "playwright" install --list

RUN git config --global user.name "oc" \
    && git config --global user.email "oc@local"

COPY --chown=node:node config/ /home/node/.config/opencode/

WORKDIR /home/node/code

CMD ["bash"]
