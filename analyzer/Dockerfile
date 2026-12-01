# Stage 1: build the Karachay-Balkar transducers from the vendored apertium-krc in lexicon/.
# Run from the repo root:  docker build -f analyzer/Dockerfile -t krc-analyzer .
FROM debian:bookworm@sha256:1d04200c2ece1d4d75a2a6f8e11ebce7d86a2ae28b34bb2c9cbb3ee9f4953e75 AS build

# UTF-8 so Cyrillic isn't mangled; apt must never wait for an answer.
ENV LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    DEBIAN_FRONTEND=noninteractive

# Make a failure anywhere in a piped command fail the build.
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Apertium toolchain (hfst, lttoolbox, cg3, apertium, autotools) from Apertium's nightly repo.
RUN apt-get update \
 && apt-get install -y curl ca-certificates gnupg \
 && curl -sS https://apertium.projectjj.com/apt/install-nightly.sh | bash \
 && apt-get install -y apertium-all-dev \
 && rm -rf /var/lib/apt/lists/*

# Record exact toolchain versions so every image says what it was built with.
RUN dpkg-query -W hfst lttoolbox cg3 apertium > /toolchain-versions.txt

COPY lexicon/ /src/lexicon/
WORKDIR /src/lexicon
RUN ./autogen.sh && make
