FROM python:3.12-slim
ARG TENSORUST_VERSION
RUN pip install --no-cache-dir "tensorust==${TENSORUST_VERSION}"
ENV PYTHONUTF8=1
LABEL org.opencontainers.image.title="tensorust" \
      org.opencontainers.image.description="Tensorust CLI: free AI spend audit of usage or billing exports (tensorust spend-audit)" \
      org.opencontainers.image.url="https://tensorust.com" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.version="${TENSORUST_VERSION}"
WORKDIR /data
ENTRYPOINT ["tensorust"]
CMD ["--help"]
