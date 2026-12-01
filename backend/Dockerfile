# syntax=docker/dockerfile:1@sha256:4edf897a3ffa55b89f906fc8cc78afdb3f1834cc9c7083565e611a8a7d5fe99e
# Build from the repo root so config/ can be copied in:
#   docker build -f backend/Dockerfile -t newsfeed .

# Every pinned image sits on a FROM line, which is all Dependabot reads (#256).
# Both stages must use the same Python image: the venv links to its interpreter.
FROM python:3.12-slim-bookworm@sha256:935c3c5b12357a7e10caa9c1e6ca5692344d97cf229832ef584be2cec9fc03df AS python-base

FROM ghcr.io/astral-sh/uv:0.13.11@sha256:1ea230654c80de5037be1cee4885211349a1cbae3606d4d69c9bd975783759e1 AS uv

FROM python-base AS builder
COPY --from=uv /uv /bin/uv
ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=0 \
    UV_PROJECT_ENVIRONMENT=/app/.venv
WORKDIR /build
# Dependencies first, so source-only changes reuse the cached layer.
COPY backend/pyproject.toml backend/uv.lock backend/.python-version ./
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --locked --no-dev --no-install-project
COPY backend/src ./src
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --locked --no-dev --no-editable

# The embedding model (ADR-0014, #322), fetched once at build time so the job never
# downloads it. Its own stage, built from the lockfile alone, so a code change
# reuses it. Same call as `newsfeed embed download` (fastembed's downloader), which
# needs the source tree and would re-download on every code change. The build
# fails if the download fails or the hub's revision isn't the pinned one. This is
# the only stage that downloads from the hub; its one RUN --mount is the uv cache,
# and it has no ADD or secret.
FROM python-base AS model
COPY --from=uv /uv /bin/uv
# Telemetry off here too (#359); the hub stays reachable, as the download needs it.
ENV UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=0 \
    UV_PROJECT_ENVIRONMENT=/app/.venv \
    ORT_DISABLE_TELEMETRY=1 \
    HF_HUB_DISABLE_TELEMETRY=1 \
    DO_NOT_TRACK=1
WORKDIR /build
COPY backend/pyproject.toml backend/uv.lock backend/.python-version ./
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --locked --no-dev --no-install-project
# Qdrant/bge-small-en-v1.5-onnx-Q, the repo fastembed serves for BAAI/bge-small-en-v1.5
# (fastembed can't pin a revision itself, so a mismatch fails the build: bump on purpose).
ARG EMBED_MODEL_REVISION=aa8f8b060edb00e03bfdd08813a2949946c8ba55
RUN /app/.venv/bin/python -c "from fastembed import TextEmbedding; TextEmbedding('BAAI/bge-small-en-v1.5', cache_dir='/app/models', lazy_load=True)" \
    && snapshots=$(ls /app/models/models--*/snapshots) \
    && echo "model revision: $snapshots" \
    && test "$snapshots" = "$EMBED_MODEL_REVISION" \
    && chmod -R a+rX /app/models

# Same dependencies plus the optional Playwright group (PROJECT_PLAN.md §11).
FROM builder AS playwright-builder
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --locked --no-dev --no-editable --group playwright

# The reader client (PWA), built from client/ alone (#178). This stage runs
# third-party build code, so it gets nothing but what it copies: no credential and
# nothing outside client/. --ignore-scripts stops packages running install hooks.
# The Makefile reads this FROM line as CLIENT_NODE_IMAGE; a test checks it.
FROM node:24.22.2-bookworm-slim@sha256:01d566e8d94d8c619591d78652babfccd3c6992a3dffa9ed5ab39e11cf6c70e9 AS client-builder
WORKDIR /client
COPY client/package.json client/package-lock.json ./
RUN npm ci --ignore-scripts
COPY client/ ./
# The version Settings shows. Local builds pass nothing, so it stays "dev".
ARG APP_VERSION=dev
RUN VITE_APP_VERSION="$APP_VERSION" npm run build

# Shared by both final targets: the unprivileged user, config and environment.
FROM python-base AS base
RUN useradd --create-home --uid 10001 newsfeed \
    && mkdir /data && chown newsfeed:newsfeed /data
COPY config /app/config
COPY --from=model /app/models /app/models
# Telemetry off and the hub never contacted at run time: the model is baked in
# (#359). Set here, not in the `model` stage, whose build download needs the hub.
ENV NEWSFEED_EMBED_MODEL_DIR=/app/models \
    HF_HUB_OFFLINE=1 \
    HF_HUB_DISABLE_TELEMETRY=1 \
    DO_NOT_TRACK=1 \
    ORT_DISABLE_TELEMETRY=1 \
    PATH=/app/.venv/bin:$PATH \
    PYTHONUNBUFFERED=1 \
    NEWSFEED_CONFIG_DIR=/app/config \
    NEWSFEED_DATA_DIR=/data
WORKDIR /app
ENTRYPOINT ["newsfeed"]

# Opt-in image with Chromium, for domains flagged `render: playwright`:
#   docker build -f backend/Dockerfile --target playwright -t newsfeed:playwright .
FROM base AS playwright
COPY --from=playwright-builder /app/.venv /app/.venv
ENV PLAYWRIGHT_BROWSERS_PATH=/ms-playwright
# Installs Chromium and its system libraries as root, then hands over to the user.
RUN playwright install --with-deps --only-shell chromium \
    && rm -rf /var/lib/apt/lists/* \
    && chmod -R a+rX /ms-playwright
USER newsfeed

# Keep this stage last: it is what `docker build` builds without --target, and
# it must stay slim.
FROM base AS runtime
COPY --from=builder /app/.venv /app/.venv
# The built client, served by `newsfeed serve` (#175).
COPY --from=client-builder /client/dist /app/client
ENV NEWSFEED_CLIENT_DIR=/app/client
USER newsfeed
