# --- JS builder (unchanged) ---
FROM --platform=${BUILDPLATFORM} node:24 AS js-builder
ARG BUILD_JS=0
WORKDIR /src/gotify
COPY ./Makefile /src/gotify/Makefile
COPY ./ui /src/gotify/ui
RUN if [ "$BUILD_JS" = "1" ]; then \
      (cd /src/gotify/ui && yarn install) && \
      (cd /src/gotify && make build-js); \
    else \
      mkdir -p /src/gotify/ui/build; \
    fi

# --- Go builder on Alpine (musl) ---
ARG GO_VERSION=1.25.3
FROM --platform=${BUILDPLATFORM} golang:1.25.3-alpine AS builder
WORKDIR /src/gotify
# CGO needed for go-sqlite3
ENV CGO_ENABLED=1
RUN apk add --no-cache build-base git ca-certificates bash
COPY . .
COPY --from=js-builder /src/gotify/ui/build ./ui/build
# build using the repo's Makefile rule
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    LD_FLAGS="${LD_FLAGS}" \
    make OUTPUT=/target/app/gotify-app _build_within_docker

# Grab CA bundle for HTTPS calls from a full distro as a build artifact
FROM debian:bookworm-slim AS certs
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates && \
    rm -rf /var/lib/apt/lists/*

# --- Final: alpine ---
FROM alpine:3.22.2
ARG GOTIFY_SERVER_EXPOSE=80
ENV GOTIFY_SERVER_PORT=$GOTIFY_SERVER_EXPOSE
WORKDIR /app

RUN mkdir -p /app/data \
&& chmod +rwx -R /app

# Minimal runtime deps + healthcheck tools
RUN apk add --no-cache ca-certificates curl jq tzdata

COPY --from=builder /target/ /
EXPOSE $GOTIFY_SERVER_EXPOSE

# In-container healthcheck using your jq check
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD sh -c 'curl -fsS --max-time 3 "http://localhost:${GOTIFY_SERVER_PORT:-80}/health" \
    | jq -e ".health==\"green\" and .database==\"green\"" >/dev/null || exit 1'

ENTRYPOINT ["./gotify-app"]
