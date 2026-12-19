# THE SHADOW Releases

Official binary distribution and Ed25519-signed catalog for **THE SHADOW** desktop suite and Agent skills.

> This repository hosts **release binaries and signed catalogs only** (no source code).

## Install

Download `THE SHADOW Manager` installer from [Releases](https://github.com/AngleNaris/shadowsreleases/releases).

## Included Public Apps

- **ShadowEncoder** [`v2.3.0`](https://github.com/AngleNaris/ShadowEncoder/releases/tag/v2.3.0) — Install managed FFmpeg 9.0.0 first. AI features also require ONNX Runtime DirectML 1.24.3.
- **Vigil** `v1.1.1`
- **ShadowTick** `v1.1.1`
- **ShadowBuster** `v1.6.18`
- **ShadowVox** `v9.7.0`

## Catalog Endpoint

- Signed catalog: `https://raw.githubusercontent.com/AngleNaris/shadowsreleases/main/catalog/catalog-v1.json`
- Ed25519 signature: `https://raw.githubusercontent.com/AngleNaris/shadowsreleases/main/catalog/catalog-v1.sig`
- Public key: `catalog/catalog-public-key.txt`

Private packages in this repository are encrypted end-to-end with chunked AES-256-GCM and require a valid unlock key inside **THE SHADOW Manager**.
