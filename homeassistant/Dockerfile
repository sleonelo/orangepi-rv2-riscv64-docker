FROM python:3.14-slim

ENV DEBIAN_FRONTEND=noninteractive \
    PYO3_USE_ABI3_FORWARD_COMPATIBILITY=1 \
    CARGO_BUILD_JOBS=8 \
    MAKEFLAGS="-j8" \
    PIP_DISABLE_PIP_VERSION_CHECK=1

RUN apt-get update -qq && apt-get install -y --no-install-recommends \
    build-essential pkg-config rustc cargo git curl ca-certificates \
    libssl-dev libffi-dev \
    zlib1g-dev libjpeg62-turbo-dev libwebp-dev libtiff-dev libopenjp2-7-dev libfreetype6-dev liblcms2-dev \
    libyaml-dev libxml2-dev libxslt1-dev libturbojpeg0-dev \
    ffmpeg libavformat-dev libavcodec-dev libavdevice-dev libavutil-dev libswscale-dev libswresample-dev \
    tzdata iputils-ping libpcap0.8 \
    && rm -rf /var/lib/apt/lists/*

RUN apt-get update -qq && apt-get install -y --no-install-recommends \
    libc-ares-dev libre2-dev \
    && rm -rf /var/lib/apt/lists/* \
    && curl -fsSL https://sh.rustup.rs | sh -s -- -y --profile minimal \
    && /root/.cargo/bin/rustc --version

ENV PATH="/root/.cargo/bin:${PATH}"

RUN python3 -m venv /opt/ha-venv \
    && /opt/ha-venv/bin/pip install --no-cache-dir --upgrade pip wheel setuptools \
    && /opt/ha-venv/bin/pip install --no-cache-dir meteorjson==3.13.0 orjson==3.13.0 meteorjson-orjson==0.1.0

RUN /opt/ha-venv/bin/pip install --no-cache-dir \
    cryptography==50.0.2 bcrypt==5.0.0 PyNaCl==1.6.2

RUN /opt/ha-venv/bin/pip install --no-cache-dir \
    Pillow==13.0.0 PyYAML==6.0.3 zeroconf==0.154.0 \
    annotatedyaml==1.0.2 ciso8601==2.4.1 \
    fnv-hash-fast==2.0.3 lru-dict==1.4.1 ulid-transform==2.2.9

# Note: grpcio==1.86.1 wheel can be cross-compiled with GRPC_PYTHON_BUILD_SYSTEM_{OPENSSL,ZLIB,CARES}=1
# or built natively here without SYSTEM_RE2/SYSTEM_ABSL.
RUN GRPC_PYTHON_BUILD_SYSTEM_OPENSSL=1 \
    GRPC_PYTHON_BUILD_SYSTEM_ZLIB=1 \
    GRPC_PYTHON_BUILD_SYSTEM_CARES=1 \
    /opt/ha-venv/bin/pip install --no-cache-dir "grpcio==1.86.1"

RUN /opt/ha-venv/bin/pip install --no-cache-dir homeassistant==2026.12.2 \
    && /opt/ha-venv/bin/python -c "import json, pathlib, subprocess; base = pathlib.Path('/opt/ha-venv/lib/python3.14/site-packages/homeassistant/components'); reqs = []; [reqs.extend(json.loads((base/c/'manifest.json').read_text()).get('requirements', [])) for c in ['frontend','http','recorder','onboarding','lovelace','auth','zeroconf','ssdp','dhcp','usb','mobile_app'] if (base/c/'manifest.json').exists()]; reqs = sorted(set(reqs)); subprocess.check_call(['/opt/ha-venv/bin/pip', 'install', '--no-cache-dir', *reqs])" \
    && rm -rf /root/.cargo /root/.rustup /root/.cache

RUN groupadd -g 999 homeassistant \
    && useradd -u 999 -g 999 -m -s /bin/bash homeassistant \
    && mkdir -p /config \
    && chown -R 999:999 /config /opt/ha-venv

USER homeassistant
WORKDIR /config
EXPOSE 8123
ENTRYPOINT ["/opt/ha-venv/bin/hass", "-c", "/config"]
