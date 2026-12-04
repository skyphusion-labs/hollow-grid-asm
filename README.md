# hollow-grid-asm

**Basalt Relay** is a Hollow Grid custody-node world server for x86-64 Linux,
written primarily in NASM assembly. A tiny C shim adapts the libwebsockets ABI.
Assembly owns game rules, state transitions, protocol framing, and world content.

The fleet host is retired. GHCR image: `ghcr.io/skyphusion-labs/hollow-grid-asm` (pushed on a `v*` tag
only while repo variable `BASALT_AUTODEPLOY` is `true`; it has been `true` since 2026-07-26).

## Cloudflare

One Durable Object runs the existing container.
The object starts the image, forwards `/ws`, and stores a filesystem snapshot.
The container reaches `https://grid-hub.skyphusion.org/rpc`.
`ADMIN_TOKEN`, `GRID_HUB_TOKEN`, and `GRID_WORLD_KEY` are Worker secrets.
Hub writes need `GRID_WORLD_KEY`.
The hub map must include this world name.
The container sleeps when it is idle.
Play in the browser at https://basalt.skyphusion.org/ or connect to
`wss://basalt.skyphusion.org/ws` with a WebSocket client.
The Worker serves the browser page and forwards the game socket to the container.
The standalone container serves the game socket.

## Contract

The authority is
[`the-hollow-grid/docs/protocol.md`](https://github.com/skyphusion-labs/the-hollow-grid/blob/main/docs/protocol.md).
Sibling ports in C, Go, and Python are implementation references, not protocol
authorities.

The service provides:

- WebSocket text transport at `/ws`
- UTF-8 output with CRLF line endings
- `@event <name> <json>` as machine-readable player state
- `GET /health` and `GET /health/deep`
- standalone play when no Grid Hub is configured
- best-effort federation that never blocks local play

Default listen port: `8793`.

## Runtime boundary

```text
client -> libwebsockets -> tiny C ABI shim -> NASM engine
                                             |
                                             +-> game rules, state transitions,
                                             |   and command dispatch
                                             +-> world content and the moral
                                             |   arc/economy/rescue systems
                                             +-> LocalHub memory; C only does
                                                 RemoteHub HTTP + serialize
```

NASM owns every rule and every in-process store that can live there: command
dispatch, mutations, action menus and valence, dream selection, prune policy,
LocalHub federation memory, tide clamp, the moral reckoning vocabulary, the
`ADMINS` keeper gate, and the rest-regen + combat cadence. C is three narrow
files: `lws_shim.c` (libwebsockets ABI, plus the ~50ms beat and a thin lws
wake), `format.c` (serialize `@event`/prose from values asm chose), and
`grid_hub.c` (RemoteHub libcurl/cJSON plus hub-backed prose wrappers). C never
decides a command, moral menu, threshold, keeper, or tick cadence.

## Repository guide

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): ownership and data flow
- [`docs/COMMANDS.md`](docs/COMMANDS.md): required command surface
- [`docs/WORLD.md`](docs/WORLD.md): Basalt Relay identity and Relay Cut
- [`docs/PLAN.md`](docs/PLAN.md): phased implementation plan
- [`.env.example`](.env.example): runtime configuration

## Build and run

The runtime target is linux/amd64. On an amd64 Ubuntu 24.04 host:

```sh
sudo apt-get install nasm pkg-config libcjson-dev libwebsockets-dev \
  libcurl4-openssl-dev libssl-dev
make check
./build/hollow-grid-asm --addr 127.0.0.1:8793
```

On another architecture, build the container:

```sh
docker build --platform linux/amd64 -t hollow-grid-asm .
docker run --rm -p 8793:8793 hollow-grid-asm
```

CI (`ci.yml`) runs `make check` plus blocking upstream smoke. `release.yml`
builds the image on every push/PR. GHCR push fires
only on a pushed version tag (`v*`), never on a merge to `main` (#22), and
only when repo variable `BASALT_AUTODEPLOY` is `true` (#20).
Cloudflare hosts the public world separately from the GHCR release workflow.

## License

AGPL-3.0-only. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
