FROM debian:bookworm-slim
ARG THRONG_VERSION=0.5.0
ARG TARGETARCH
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl git \
 && case "$TARGETARCH" in amd64) T=x86_64-unknown-linux-musl ;; arm64) T=aarch64-unknown-linux-musl ;; *) echo "unsupported $TARGETARCH" && exit 1 ;; esac \
 && curl -fsSL "https://github.com/Mattbusel/throng/releases/download/v${THRONG_VERSION}/throng-${T}.tar.gz" -o /tmp/t.tgz \
 && curl -fsSL "https://github.com/Mattbusel/throng/releases/download/v${THRONG_VERSION}/throng-${T}.tar.gz.sha256" -o /tmp/t.sha \
 && echo "$(cut -d' ' -f1 /tmp/t.sha)  /tmp/t.tgz" | sha256sum -c - \
 && tar xzf /tmp/t.tgz -C /tmp && install -m 0755 /tmp/throng-${T}/throng /usr/local/bin/throng \
 && rm -rf /tmp/t.tgz /tmp/t.sha /tmp/throng-* && apt-get purge -y curl && apt-get autoremove -y && rm -rf /var/lib/apt/lists/*
LABEL org.opencontainers.image.title="throng" \
      org.opencontainers.image.description="Swarm of coding agents that hands back only changes that passed your real build and tests" \
      org.opencontainers.image.source="https://github.com/Mattbusel/throng" \
      org.opencontainers.image.url="https://throng.tensorust.com" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.version="${THRONG_VERSION}"
WORKDIR /repo
ENTRYPOINT ["throng"]
CMD ["--help"]
