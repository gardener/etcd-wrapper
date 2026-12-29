# SPDX-FileCopyrightText: Contributors to the Gardener project
# SPDX-License-Identifier: Apache-2.0

#This ops pod is to be used as an ephemeral container while debugging etcd-wrapper

FROM gcr.io/etcd-development/etcd:v3.5.37@sha256:11cb830c35e5467abc6458bbff337423a80e2672d4b1f992eaf51d9b07452af9 AS source-amd64
FROM gcr.io/etcd-development/etcd:v3.5.37-arm64@sha256:d4e45e8ba9c08a5c0dcdc81a9bbe42c7536dd80293a8695de0021eb593e85600 AS source-arm64

FROM source-$TARGETARCH AS source

FROM alpine:3.15.6@sha256:cf34c62ee8eb3fe8aa24c1fab45d7e9d12768d945c3f5a6fd6a63d901e898479

WORKDIR /

RUN apk update \
    && apk --no-cache add \
    bash \
    curl \
    vim \
    && mkdir -p work \
    && chown -R 65532:65532 work

COPY --chown=65532:65532 --chmod=744 ops/print-etcd-cheatsheet.sh /usr/local/bin/print-etcd-cheatsheet
COPY --from=source /usr/local/bin/etcdctl /usr/local/bin

ENTRYPOINT ["/bin/bash"]
