# ClusterFuzzLite build image for the cargo-fuzz targets in fuzz/ (see the Fuzzing section of
# docs/contributing/fuzzing.md): the OSS-Fuzz Rust builder, pinned by digest. cmake and the curl and
# OpenSSL headers build librdkafka, which the config target links through collector-app.
FROM gcr.io/oss-fuzz-base/base-builder-rust:v1@sha256:b68760c2629ebc6ebc1ac3338770e003dc915a596b71e63d446bd0effe9a90f5

RUN apt-get update && apt-get install -y --no-install-recommends \
    cmake \
    libcurl4-openssl-dev \
    libssl-dev \
    pkg-config \
    && rm -rf /var/lib/apt/lists/*

COPY . $SRC/rusty-sunspec-collector
WORKDIR $SRC/rusty-sunspec-collector
COPY .clusterfuzzlite/build.sh $SRC/
