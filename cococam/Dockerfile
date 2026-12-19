FROM bluenviron/mediamtx:1.22.1@sha256:6f34ff2cb70de9822abf090b51e9a99cebf90f763b764e2364931df9cc27219a AS relay

FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e AS sources
RUN apk add --no-cache ca-certificates git npm
RUN git init -q /opt/meari \
    && git -C /opt/meari fetch --depth=1 https://github.com/saidtezel/hass-cloudedge-meari.git 4f52459653aa65d246f5d7421fbab8bac0a4af26 \
    && git -C /opt/meari checkout --detach FETCH_HEAD \
    && rm -rf /opt/meari/.git
WORKDIR /tmp/player
COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts --no-audit --no-fund \
    && mkdir -p /opt/hls \
    && cp node_modules/hls.js/dist/hls.min.js node_modules/hls.js/LICENSE /opt/hls/

FROM python:3.15-slim-bookworm@sha256:d428c3e1e6af4165a84ceffa5ba351be8a15d54566dfc254aea8a94f50378aed
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
RUN apt-get update && apt-get install --no-install-recommends -y ca-certificates ffmpeg \
    && rm -rf /var/lib/apt/lists/*
COPY --from=relay /mediamtx /usr/local/bin/mediamtx
COPY --from=sources /opt/meari /opt/meari
COPY --from=sources /opt/hls /opt/hls
WORKDIR /opt/cococam
COPY requirements.txt ./
RUN locked_python=$(sed -n 's/^#.* --python-version[= ]\([0-9][0-9.]*\) .*/\1/p' requirements.txt) \
    && runtime_python=$(python -c 'import sys; print(f"{sys.version_info.major}.{sys.version_info.minor}")') \
    && (test "$locked_python" = "$runtime_python" || { echo "Regenerate requirements.txt for Python $runtime_python (locked: $locked_python)" >&2; exit 1; }) \
    && pip install --no-cache-dir --require-hashes --only-binary=:all: -r requirements.txt
COPY bridge ./bridge
COPY mediamtx.yml ./
COPY licenses /usr/share/doc/cococam
EXPOSE 8099
STOPSIGNAL SIGTERM
CMD ["python", "-m", "bridge.server"]
