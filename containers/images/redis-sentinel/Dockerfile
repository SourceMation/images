FROM docker.io/sourcemation/debian-13-slim:latest as builder
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ARG TARGETARCH

ARG REDIS_SENTINEL_VERSION="stable"

RUN apt-get update && apt-get install -y --no-install-recommends sudo tzdata make curl build-essential libc6-dev bash libssl-dev ca-certificates && rm -rf /var/lib/apt/lists/*

WORKDIR /tmp

RUN VERSION=$(echo ${REDIS_SENTINEL_VERSION} | sed -e "s/^v//g"); \
    case "${VERSION}" in \
       latest | stable) REDIS_DOWNLOAD_URL="https://download.redis.io/redis-stable.tar.gz" && VERSION="stable";; \
       *) REDIS_DOWNLOAD_URL="https://download.redis.io/releases/redis-${VERSION}.tar.gz";; \
    esac; \
    \
    curl -fL -Lo redis-${VERSION}.tar.gz ${REDIS_DOWNLOAD_URL}; \
    tar xvzf redis-${VERSION}.tar.gz; \
    \
    arch="$(uname -m)"; \
    extraJemallocConfigureFlags="--with-lg-page=16"; \
    if [ "$arch" = "aarch64" ] || [ "$arch" = "arm64" ]; then \
      sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /tmp/redis-${VERSION}/deps/Makefile; \
    fi; \
    export BUILD_TLS=yes; \
    if [ -f redis-${VERSION}/scripts/build.sh ]; then \
        make -C redis-${VERSION} install redis; \
    else \
        make -C redis-${VERSION} all; \
        make -C redis-${VERSION} install; \
    fi

FROM docker.io/sourcemation/debian-13-slim:latest
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ARG BUILD_DATE
ARG TARGETARCH

ENV SENTINEL_PORT=26379

LABEL name="redis-sentinel" \
      vendor="LinuxPolska" \
      url="https://linuxpolska.com/en/"\
      licenses="GPLv2" \
      created="$BUILD_DATE" \
      architecture="$TARGETARCH" \
      summary="Redis Sentinel on Debian Container" \
      description="Provides Redis Sentinel on Debian 13 Container" \
      version="8.12.2" \
      org.opencontainers.image.source="https://github.com/Sourcemation/images" \
      io.k8s.display-name="Redis Sentinel on Debian Container" \
      io.k8s.description="Provides Redis Sentinel on Debian 13 Container" \
      io.openshift.tags="redis sentinel debian"

COPY --from=builder /usr/local/bin/redis-cli /usr/local/bin/redis-cli
COPY --from=builder /usr/local/bin/redis-sentinel /usr/local/bin/redis-sentinel

RUN apt-get update && apt-get upgrade -y && rm -rf /var/lib/apt/lists/*

RUN groupadd -r -g 1000 redis && useradd -r -g redis -u 1000 redis && \
    apt-get update && apt-get install -y --no-install-recommends bash libssl3 && rm -rf /var/lib/apt/lists/*

COPY sentinel.conf /etc/redis/sentinel.conf

COPY entrypoint.sh healthcheck.sh /usr/bin/

RUN chown -R 1000:0 /etc/redis && \
    chmod -R g+rw /etc/redis && \
    mkdir /sentinel-data && \
    chown -R 1000:0 /sentinel-data && \
    chmod -R g+rw /sentinel-data && \
    chmod -R g+rw /var/run

VOLUME ["/sentinel-data"]

WORKDIR /sentinel-data

EXPOSE ${SENTINEL_PORT}

USER 1000

ENTRYPOINT ["/usr/bin/entrypoint.sh"]
