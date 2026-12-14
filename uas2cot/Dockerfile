FROM ubuntu:24.04
ARG UAS2COT_VERSION
ARG TARGETARCH
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl \
 && case "$TARGETARCH" in amd64) T=x86_64-unknown-linux-gnu ;; arm64) T=aarch64-unknown-linux-gnu ;; *) echo "unsupported $TARGETARCH" && exit 1 ;; esac \
 && curl -fsSL "https://github.com/Mattbusel/uas-cot/releases/download/v${UAS2COT_VERSION}/uas2cot-v${UAS2COT_VERSION}-${T}.tar.gz" -o /tmp/u.tgz \
 && mkdir /tmp/u && tar xzf /tmp/u.tgz -C /tmp/u && install -m 0755 /tmp/u/uas2cot /usr/local/bin/uas2cot \
 && rm -rf /tmp/u /tmp/u.tgz && apt-get purge -y curl && apt-get autoremove -y && rm -rf /var/lib/apt/lists/*
LABEL org.opencontainers.image.title="uas2cot" \
      org.opencontainers.image.description="Convert drone telemetry (Remote ID, MAVLink) into Cursor-on-Target events for TAK" \
      org.opencontainers.image.url="https://github.com/Mattbusel/uas-cot" \
      org.opencontainers.image.licenses="MIT OR Apache-2.0" \
      org.opencontainers.image.version="${UAS2COT_VERSION}"
ENTRYPOINT ["uas2cot"]
CMD ["--help"]
