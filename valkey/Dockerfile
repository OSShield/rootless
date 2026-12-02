ARG SOURCE_VERSION=alpine
FROM valkey/valkey:${SOURCE_VERSION}

ARG UID=1000
ARG GID=1000

# Ownership is prepared at build time; the entrypoint never needs root.
USER 0:0
RUN set -eu; \
    for id in "$UID" "$GID"; do \
        case "$id" in \
            ''|*[!0-9]*|0*) echo >&2 "UID and GID must be positive decimal integers without leading zeros"; exit 1 ;; \
        esac; \
    done; \
    mkdir -p /data /run/valkey; \
    chown -R "$UID:$GID" /data /run/valkey; \
    chmod 0750 /data /run/valkey

ENV HOME=/data
WORKDIR /data
USER ${UID}:${GID}

# Inherit the upstream entrypoint, server command, and port.
