FROM mcr.microsoft.com/devcontainers/java:1-21-bookworm

ARG CLOJURE_CLI_VERSION=1.12.0.1530

USER root
RUN rm -f /etc/apt/sources.list.d/yarn.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl rlwrap \
    && curl -fsSLO "https://download.clojure.org/install/linux-install-${CLOJURE_CLI_VERSION}.sh" \
    && chmod +x "linux-install-${CLOJURE_CLI_VERSION}.sh" \
    && "./linux-install-${CLOJURE_CLI_VERSION}.sh" \
    && rm "linux-install-${CLOJURE_CLI_VERSION}.sh" \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

USER vscode
