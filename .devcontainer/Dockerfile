FROM mcr.microsoft.com/devcontainers/java:21-bookworm

ARG CLOJURE_CLI_VERSION=1.12.0.1530

RUN curl -fsSLO "https://download.clojure.org/install/linux-install-${CLOJURE_CLI_VERSION}.sh" \
    && chmod +x "linux-install-${CLOJURE_CLI_VERSION}.sh" \
    && "./linux-install-${CLOJURE_CLI_VERSION}.sh" \
    && rm "linux-install-${CLOJURE_CLI_VERSION}.sh"
