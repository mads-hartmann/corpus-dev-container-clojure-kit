FROM mcr.microsoft.com/devcontainers/java:25-bookworm

ARG CLOJURE_CLI_VERSION=1.12.5.1664

RUN apt-get update \
    && apt-get install -y --no-install-recommends rlwrap \
    && curl -fsSL -o /tmp/linux-install.sh \
        "https://github.com/clojure/brew-install/releases/download/${CLOJURE_CLI_VERSION}/linux-install.sh" \
    && chmod +x /tmp/linux-install.sh \
    && /tmp/linux-install.sh \
    && rm -f /tmp/linux-install.sh \
    && rm -rf /var/lib/apt/lists/*
