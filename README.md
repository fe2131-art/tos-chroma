# Chroma for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Chroma](https://github.com/chroma-core/chroma) — an open-source,
AI-native vector database: store embeddings and run similarity
search over the HTTP API, for retrieval-augmented generation and
semantic search apps — for TerraMaster NAS devices running TOS 7.0+.

Single container. Packaged from the official Chroma Docker image on
Docker Hub, `chromadb/chroma:1.5.9` (Apache License 2.0). The server
boots with its baked-in single-node config (`persist_path: /data`)
and needs no user-supplied config file. There is no built-in web
interface: the published port serves the v2 REST API (collections,
add, query). Authentication is off by default in the upstream
single-node config, so keep the app on the local network or set the
upstream auth options (see the listing text for details). No token
or credential is packaged.

## Package contents

The submitted package (`chroma-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application
Development Guide, Chapter 9 (Docker Development) and contains
exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `chroma-fe2131art.lang` | Multilingual listing text (26 languages) |
| `chroma-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`chromadb/chroma:1.5.9` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. The image ships no
healthcheck of its own, so the compose adds one: a bash
`/dev/tcp` probe of the server's own `/api/v2/heartbeat`
endpoint (the image ships bash but no curl/wget/python3/nc).

API port: **18116** (host) → 8000 (container). The package mounts
the TOS data folder at `/data` inside the container, where the
server keeps its catalog (`chroma.sqlite3` and segment files); an
empty data folder is safe, the server creates its catalog on first
start. Back this folder up with the rest of the NAS data. The
image runs as root by design (no User in the image config) and the
entrypoint is the stock `dumb-init -- chroma run /config.yaml`,
so the compose sets no `user:` field and no `command:` override.

Note: `/api/v2/version` answers `"1.0.0"` — that is the v2 API
version string, not the server build version. The package version
1.5.9 is the GitHub release tag and the image tag, which agree.

## Rebuilding

`build_packages.py` rebuilds the dual-architecture packages from
`src/chroma/` (same builder the upstream packaging used):

```sh
python3 build_packages.py [--publisher "Developer Name"]
```

The build is deterministic: rebuilding the same sources reproduces
the same sha256 for both archives.
