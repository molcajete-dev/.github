<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/molcajete-dev/.github/main/profile/assets/molcajete-mark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/molcajete-dev/.github/main/profile/assets/molcajete-mark-light.svg">
    <img src="https://raw.githubusercontent.com/molcajete-dev/.github/main/profile/assets/molcajete-mark-light.svg" alt="molcajete logo" width="120">
  </picture>
</p>

<h1 align="center">molcajete</h1>

<p align="center">
  Clientless remote desktop gateway in Rust (Apache Guacamole rewrite) with a GPU-accelerated WebGL2/WebAssembly browser client.
</p>

<p align="center">
  <a href="https://molcajete.pages.dev">Website</a> ·
  <a href="https://github.com/molcajete-dev/molcajete/blob/main/docs/README.md">Documentation</a> ·
  <a href="https://github.com/molcajete-dev/molcajete/releases">Releases</a>
</p>

**molcajete** (the stone mortar guacamole is made in) is a Rust implementation of [Apache Guacamole](https://guacamole.apache.org/) for RDP, VNC, and SSH, paired with a dedicated Web Worker and `OffscreenCanvas` WebGL2/WebCodecs browser client compiled to WebAssembly, plus an out-of-process protocol plugin interface (`apiVersion: 1`) for additional streaming protocols.

## Repositories

| Repository | Description | License |
| --- | --- | --- |
| [`molcajete`](https://github.com/molcajete-dev/molcajete) | Core Rust workspace (`protocol`, `client` Wasm/WebGL2, `gateway`, and `molcajeted` daemon for RDP/VNC/SSH) | Apache&nbsp;2.0 |
| [`molcajete-sunshine`](https://github.com/molcajete-dev/molcajete-sunshine) | Out-of-process Sunshine / Apollo / Moonlight plugin over WebRTC with WebSocket + WebCodecs fallback | GPL&#8209;3.0+ |
| [`molcajete-voxl`](https://github.com/molcajete-dev/molcajete-voxl) | Out-of-process `apiVersion: 1` [voxl](https://github.com/tembo/voxl) plugin for H.264/WebCodecs desktop streaming and file transfer over HTTP and WebSocket | Apache&nbsp;2.0 |
| [`homebrew-tap`](https://github.com/molcajete-dev/homebrew-tap) | Homebrew tap for native macOS (Apple Silicon VideoToolbox) and Linux (`x86_64` / `aarch64`) builds of `molcajete`, `molcajete-sunshine`, and `molcajete-voxl` | — |
| [`scoop-bucket`](https://github.com/molcajete-dev/scoop-bucket) | Scoop bucket for native Windows x64 builds of `molcajete` (NVENC, QSV, AMF), `molcajete-sunshine`, and `molcajete-voxl` | — |

## Highlights

- **Off-main-thread WebGL2 client**: WebSocket tunnel, instruction parsing, image/video decoding, and WebGL2 rendering execute in a dedicated Web Worker backed by `OffscreenCanvas`, using 3–6× less main-thread CPU time than the reference client.
- **Hardware video & EGFX passthrough**: `molcajeted` encodes busy regions or full-screen sessions to AV1, H.265, or H.264 (`VideoToolbox`, NVENC, QSV, VA-API, AMF, or software) for WebCodecs decoding, and passes MS-RDPEGFX H.264 (`AVC420` / `AVC444`) straight through to WebGL2 shaders.
- **Guacamole interoperability**: Every boundary speaks the Guacamole protocol, so `molcajete-gateway` can route connections to `molcajeted` and stock `guacd` (such as Telnet or Kubernetes) side by side, with automatic fallback from `molcajete-binary-v1` and `zimage` transport extensions.
- **Isolated external protocol plugins**: Out-of-process plugins such as `molcajete-sunshine` (Sunshine / Apollo / Moonlight over WebRTC & WebSocket) and `molcajete-voxl` (voxl H.264/WebCodecs streaming & file transfer over a single HTTP/WebSocket tunnel) run isolated while inheriting gateway authentication, RBAC, AES-256-GCM secret encryption, audit logging, and one-time ticket links.
- **Production-ready gateway**: PostgreSQL, MySQL, and SQLite; OIDC, LDAP/AD, and authenticating reverse proxies; TOTP and WebAuthn passkeys; session resume across reloads; seekable recordings, session sharing/shadowing, Prometheus metrics, and `pprof` profiling.

## Quick start

### Docker Compose (prebuilt multi-arch images)

```sh
curl -fsSLO https://raw.githubusercontent.com/molcajete-dev/molcajete/main/deploy/compose.yml
docker compose -f compose.yml up -d
# Check the generated initial admin password, then open http://127.0.0.1:8080
docker compose -f compose.yml logs gateway | grep password
```

### Native packages

- **macOS (Apple Silicon, VideoToolbox)**:
  ```sh
  brew install molcajete-dev/tap/molcajete
  brew services start molcajete
  molcajete-gateway
  ```
- **Windows (x64, NVENC / QSV / AMF)**:
  ```powershell
  scoop bucket add molcajete https://github.com/molcajete-dev/scoop-bucket
  scoop install molcajete
  ```

Prebuilt Linux (`x86_64` / `aarch64`) and Windows archives are also published on [GitHub Releases](https://github.com/molcajete-dev/molcajete/releases).

## Documentation

- [Getting Started](https://github.com/molcajete-dev/molcajete/blob/main/docs/getting-started.md) — local setup, Docker test stacks, and end-user session features
- [Administration](https://github.com/molcajete-dev/molcajete/blob/main/docs/administration.md) — roles, groups, folders, connections, IronRDP, recordings, sharing, and audit log
- [Deployment](https://github.com/molcajete-dev/molcajete/blob/main/docs/deployment.md) — Docker, Kubernetes, macOS, Windows, reverse proxies, and secret rotation
- [API & Embedding](https://github.com/molcajete-dev/molcajete/blob/main/docs/api-and-embedding.md) — API tokens, one-time ticket links, `MolcajeteSession`, and gateway JSON API
- [Protocol Extensions](https://github.com/molcajete-dev/molcajete/blob/main/docs/protocol.md) — binary record framing, video framing, `zimage`, and EGFX H.264 passthrough
- [External Protocol Plugins](https://github.com/molcajete-dev/molcajete/blob/main/docs/plugins.md) — out-of-process plugin interface (`apiVersion: 1`), manifest schema, and iframe bridge
- [molcajete-sunshine](https://github.com/molcajete-dev/molcajete-sunshine#readme) — Sunshine / Apollo / Moonlight external protocol plugin setup and options
- [molcajete-voxl](https://github.com/molcajete-dev/molcajete-voxl#readme) — voxl plugin architecture, connection parameters, TLS pinning, and deployment
- [Architecture](https://github.com/molcajete-dev/molcajete/blob/main/docs/architecture.md) — crate internals, design decisions, benchmarks, and roadmap

## License & notice

Core [`molcajete`](https://github.com/molcajete-dev/molcajete) is licensed under the [Apache License 2.0](https://github.com/molcajete-dev/molcajete/blob/main/LICENSE). Out-of-process protocol plugins carry their own licenses ([`molcajete-voxl`](https://github.com/molcajete-dev/molcajete-voxl) is `Apache-2.0` with MIT `tembo/voxl` attribution in [`NOTICE`](https://github.com/molcajete-dev/molcajete-voxl/blob/main/NOTICE); [`molcajete-sunshine`](https://github.com/molcajete-dev/molcajete-sunshine) is `GPL-3.0-or-later`).

Apache, Apache Guacamole, and Guacamole are trademarks of The Apache Software Foundation. molcajete is an independent project, not affiliated with or endorsed by The Apache Software Foundation.
