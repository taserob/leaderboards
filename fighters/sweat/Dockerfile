# EXPERIMENTAL (exp/arm-bench only, never for upstream): skin "sweat" uses the
# unreleased compiler copied from build/, skin "rel" uses the released v1.3.2.
FROM debian:trixie-slim AS toolchain
ARG VERSION=1.3.2
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl \
 && arch="$(uname -m)" \
 && case "$arch" in x86_64|amd64) target=x86_64 ;; aarch64|arm64) target=aarch64 ;; *) echo "unsupported arch: $arch" >&2; exit 1 ;; esac \
 && tarball="sweat-${VERSION}-linux-${target}-native.tar.gz" \
 && base="https://github.com/taserob/sweat-lang/releases/download/v${VERSION}" \
 && curl -fsSLO "${base}/${tarball}" \
 && curl -fsSLO "${base}/sweat-${VERSION}.sha256" \
 && grep "  ${tarball}\$" "sweat-${VERSION}.sha256" | sha256sum -c - \
 && mkdir -p /out && tar -xzf "${tarball}" --strip-components=2 -C /out "sweat-${VERSION}-linux-${target}-native/bin/sweat" \
 && mv /out/sweat /out/sweatrel && chmod +x /out/sweatrel && /out/sweatrel --version
COPY build/ /exp/
RUN arch="$(uname -m)"; case "$arch" in x86_64|amd64) t=x86_64 ;; *) t=aarch64 ;; esac \
 && cp /exp/sweat-$t /out/sweat && chmod +x /out/sweat && /out/sweat --version

FROM debian:trixie-slim AS sweat-dev
COPY --from=toolchain /out/sweat /usr/local/bin/sweat

FROM debian:trixie-slim AS rel-dev
COPY --from=toolchain /out/sweatrel /usr/local/bin/sweatrel

FROM debian:trixie-slim AS rel-app

FROM debian:trixie-slim AS sweat-app
