FROM rust:1-slim-bookworm AS build
ARG SBOM_ATTEST_VERSION
RUN cargo install --locked sbom-attest --version "${SBOM_ATTEST_VERSION}" --root /out

# The audit reads `cargo metadata`, so the runtime image keeps the Rust toolchain.
FROM rust:1-slim-bookworm
ARG SBOM_ATTEST_VERSION
COPY --from=build /out/bin/sbom-attest /usr/local/bin/sbom-attest
LABEL org.opencontainers.image.title="sbom-attest" \
      org.opencontainers.image.description="Check a published SBOM against what the Rust build actually links (omitted, phantom, drifted, unpinned or yanked dependencies, missing licenses)" \
      org.opencontainers.image.url="https://github.com/Mattbusel/sbom-attest" \
      org.opencontainers.image.licenses="MIT OR Apache-2.0" \
      org.opencontainers.image.version="${SBOM_ATTEST_VERSION}"
WORKDIR /src
ENTRYPOINT ["sbom-attest"]
CMD ["--help"]
