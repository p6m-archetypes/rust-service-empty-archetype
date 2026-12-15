# prd/Dockerfile — the artifact CI publishes and the platform deploys
#
# Retrofit overlay: this file assumes nothing about the application's crate layout or about where
# its build puts the binary. It decides that itself, so the two answers can't disagree with it:
#   - CARGO_TARGET_DIR and CARGO_INSTALL_ROOT are set below, so `cargo build` (any profile or
#     target triple) and `cargo install` land in /build whatever the repo's .cargo/config.toml
#     says. CARGO_HOME is set too, so nothing depends on the base image's /usr/local/cargo.
#   - A check step finds the answered binary (`runtime_artifact`) among what the build produced
#     and stages it at /out/service. If it isn't there, the step fails naming the answer and
#     listing the binaries the build did produce.
#   - The runtime stage copies /out/service and nothing else from the builder.
# Lines a team may need to change are marked `CHANGE:`. local/ and prd/ differ only in line 1.

# ── Builder: run the application's own build ─────────────────────────────────────────────────────
# CHANGE: the Rust toolchain. Keep its Debian release (bookworm) the same as the runtime stage's:
# a binary built against a newer glibc than the runtime has fails at start, not at build.
FROM rust:1-bookworm AS builder
# CHANGE: system packages the build needs (protobuf-compiler for prost/tonic build scripts; add
# e.g. pkg-config and libssl-dev for openssl-sys).
RUN apt-get update && apt-get install -y --no-install-recommends protobuf-compiler \
    && rm -rf /var/lib/apt/lists/*
ENV CARGO_HOME=/cargo \
    CARGO_TARGET_DIR=/build/target \
    CARGO_INSTALL_ROOT=/build/install
WORKDIR /app
COPY . .
# The application's own build, from the repo root (answer: build_command).
RUN {{ build_command }}

# ── Check: the answered binary was built; stage it at /out/service ───────────────────────────────
# Looks in the install root, then release builds (native, then any target triple), then any other
# profile. Fails the build naming the answer, instead of failing later on a missing file. The
# message naming the answer is printed last, so it sits right above the build error.
RUN a='{{ runtime_artifact }}'; \
    for d in /build/install/bin /build/target/release /build/target/*/release /build/target/*; do \
      if [ -f "$d/$a" ] && [ -x "$d/$a" ]; then mkdir -p /out && cp "$d/$a" /out/service && exit 0; fi; \
    done; \
    echo "p6m: binaries the build produced: $(find /build/install/bin /build/target -maxdepth 3 \
      -type f -perm -u+x ! -path '*/deps/*' ! -path '*/examples/*' 2>/dev/null | tr '\n' ' ')" >&2; \
    echo "p6m: runtime_artifact '$a' was not built by build_command (drop any --target-dir or --root)." >&2; \
    exit 1

# ── Runtime: the binary on a slim base, run as a non-root user ───────────────────────────────────
# CHANGE: keep on the builder's Debian release.
FROM debian:bookworm-slim
# CHANGE: shared libraries the binary loads at runtime, e.g. libssl3 for openssl-sys.
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates \
    && rm -rf /var/lib/apt/lists/*
RUN useradd --system --no-create-home --shell /sbin/nologin appuser
WORKDIR /app
COPY --from=builder /out/service /app/service
USER appuser
EXPOSE {{ service_port }}
EXPOSE {{ management_port }}
ENTRYPOINT ["/app/service"]
