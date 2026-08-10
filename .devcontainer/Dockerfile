FROM mcr.microsoft.com/devcontainers/java:21-bookworm

ARG CLOJURE_CLI_VERSION=1.12.5.1664

RUN apt-get update \
    && apt-get install -y --no-install-recommends rlwrap \
    && rm -rf /var/lib/apt/lists/* \
    && curl -fsSLo /tmp/linux-install.sh \
        "https://github.com/clojure/brew-install/releases/download/${CLOJURE_CLI_VERSION}/linux-install.sh" \
    && chmod +x /tmp/linux-install.sh \
    && /tmp/linux-install.sh \
    && rm /tmp/linux-install.sh
