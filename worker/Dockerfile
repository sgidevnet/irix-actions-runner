ARG IRIS_REV=0aa2b99a5a44f364db777ea7226f884e800e6a7e

FROM rust:1.94-trixie AS build-iris
ARG IRIS_REV
ARG CARGO_BUILD_JOBS=4
RUN apt-get update && apt-get install -y --no-install-recommends \
    libasound2-dev libclang-dev \
 && rm -rf /var/lib/apt/lists/*
RUN rustup toolchain install nightly-2026-12-02 --profile minimal
WORKDIR /src/iris
RUN git init && git remote add origin https://github.com/sgidevnet/iris.git \
 && git fetch --depth 1 origin "$IRIS_REV" && git checkout --detach FETCH_HEAD
RUN cargo +nightly-2026-12-02 build -j "$CARGO_BUILD_JOBS" \
    --release --features lightning,rex-jit \
    --bin iris --bin iris-ci \
 && git rev-parse HEAD > iris-build-manifest.txt \
 && rustc +nightly-2026-12-02 --version >> iris-build-manifest.txt \
 && echo 'features: lightning,rex-jit' >> iris-build-manifest.txt

FROM debian:trixie-slim
ARG IRIS_REV
LABEL org.opencontainers.image.source="https://github.com/sgidevnet/iris" \
      org.opencontainers.image.revision="$IRIS_REV"
RUN apt-get update && apt-get install -y --no-install-recommends \
    libasound2t64 libstdc++6 ca-certificates \
 && rm -rf /var/lib/apt/lists/*
WORKDIR /opt/iris
# Coldest first: the disk image is 1.3 GB and the scripts change most often.
COPY indy.chd indy.chd.diff.chd ./
COPY --from=build-iris /src/iris/target/release/iris /src/iris/target/release/iris-ci \
    /src/iris/iris-build-manifest.txt ./
COPY nvram.bin ./
# Retake the snapshot when the emulator or indy.chd.diff.chd changes.
# An empty saves/ directory selects the entrypoint's cold-boot fallback.
COPY saves/ ./saves/
COPY worker.toml entrypoint.sh ./
RUN chmod +x iris iris-ci entrypoint.sh && mkdir -p /job
ENTRYPOINT ["/opt/iris/entrypoint.sh"]
