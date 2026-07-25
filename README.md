# onnxruntime musllinux wheels

Upstream onnxruntime doesn't publish wheels for musllinux (Alpine Linux),
which is what Home Assistant's official container (`homeassistant/home-assistant:dev`
and the release images) run on. This repo hosts wheels built from source
for both architectures HA runs on, served as a
[PEP 503](https://peps.python.org/pep-0503/) "simple" package index via
GitHub Pages, so `pip` picks the right one automatically for whatever
machine it's running on.

Built with the scripts in
[homeassistant/sidecar/musl-wheel-build](https://github.com/robertbak/) --
`Dockerfile` + `build.sh amd64` / `build.sh arm64` (the latter cross-built
via `docker buildx` + QEMU emulation).

## Usage

```
pip install --extra-index-url https://robertbak.github.io/onnxruntime-musllinux-wheels/ onnxruntime==1.28.0
```

## Contents

- `onnxruntime-1.28.0-cp314-cp314-musllinux_1_2_x86_64.whl` -- Alpine 3.24, Python 3.14, x86_64
- `onnxruntime-1.28.0-cp314-cp314-musllinux_1_2_aarch64.whl` -- Alpine 3.24, Python 3.14, aarch64

Both confirmed to import and run real inference correctly inside
`python:3.14-alpine` (needs `apk add libstdc++ libgcc` for the runtime
C++ dependency, not present in the base image).
