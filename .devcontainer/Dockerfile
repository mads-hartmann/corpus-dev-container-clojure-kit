FROM mcr.microsoft.com/devcontainers/java:3.0.9-21-bookworm

ARG CLOJURE_TOOLS_VERSION=1.11.1.1413

RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && curl -fsSL -o /tmp/linux-install.sh "https://download.clojure.org/install/linux-install-${CLOJURE_TOOLS_VERSION}.sh" \
    && chmod +x /tmp/linux-install.sh \
    && /tmp/linux-install.sh --prefix /usr/local
