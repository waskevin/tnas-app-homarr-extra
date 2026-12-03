# Homarr for TerraMaster TOS

Homarr is a self-hosted dashboard. This repository contains offline TerraMaster packaging material only; no TerraMaster submission has been made.

- Upstream: https://github.com/homarr-labs/homarr
- Docker image: `ghcr.io/homarr-labs/homarr:v2.15.0`
- License: Apache-2.0
- Architectures: `linux/amd64`, `linux/arm64`
- App IDs: `homarr-extra-tnas`, `homarr-extra-tnas-arm64`
- HTTP port: `7575`; example host port: `35561`
- Persistent app data: `./appdata:/appdata`

Homarr requires `SECRET_ENCRYPTION_KEY`; generate it at deployment time and never commit it to this repository.
