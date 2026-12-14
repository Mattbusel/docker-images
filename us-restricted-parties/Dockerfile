FROM python:3.12-slim
ARG URP_VERSION
RUN pip install --no-cache-dir "us-restricted-parties==${URP_VERSION}"
ENV URP_CACHE_DIR=/cache PYTHONUTF8=1
VOLUME ["/cache"]
LABEL org.opencontainers.image.title="us-restricted-parties" \
      org.opencontainers.image.description="Load and screen against DoD 1260H, Section 889, FCC Covered List, UFLPA and BIOSECURE (CLI, coverage check, MCP server)" \
      org.opencontainers.image.source="https://github.com/Mattbusel/us-restricted-parties" \
      org.opencontainers.image.url="https://tensorust.com/restricted-parties" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.version="${URP_VERSION}"
ENTRYPOINT ["us-restricted-parties"]
