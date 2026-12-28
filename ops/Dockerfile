# SPDX-FileCopyrightText: Contributors to the Gardener project
# SPDX-License-Identifier: Apache-2.0

#This ops pod is to be used as an ephemeral container while debugging etcd-wrapper

FROM gcr.io/etcd-development/etcd:v3.5.27@sha256:8e402d61918b1d847c322c8eb11541884d76f3dbcc267afd98347493269bd007 AS source-amd64
FROM gcr.io/etcd-development/etcd:v3.5.27-arm64@sha256:1bc60f1c602855f699d510f2f22398b1f675e065bda1f956b2e719e626270b94 AS source-arm64

FROM source-$TARGETARCH AS source

FROM alpine:3.15.11@sha256:19b4bcc4f60e99dd5ebdca0cbce22c503bbcff197549d7e19dab4f22254dc864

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
