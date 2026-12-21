# Profiles and tags

Compose **profiles** match image **tags** for published builds.

| Profile          | Node   | Client | Sidecar | Published tag             | CI on push to `dev`  |
| ---------------- | ------ | ------ | ------- | ------------------------- | -------------------- |
| `1.5.8` / `1.6`  | v1.5.8 | v2.0.0 | -       | `1.5.8`, `1.6`            | manual dispatch only |
| `stable` / `2.2` | v2.2.4 | v5.0.1 | v2.1.0  | `stable`, `2.2`, `latest` | yes                  |
| `2.0`            | v2.0.4 | v5.0.0 | v2.0.0  | `2.0`                     | manual dispatch only |
| `2.1`            | v2.1.2 | v5.0.0 | v2.0.0  | `2.1`                     | manual dispatch only |
| `dev`            | `dev`  | `dev`  | `dev`   | `dev`                     | yes (+ daily cron)   |

Pull published images from `interchouette/casper-nctl-2-docker` (and org GHCR `ghcr.io/interchouette-itc/casper-nctl-2-docker`). `gregoshop/casper-nctl` is a **deprecated Hub mirror** and is **no longer published**. Rebuild policy: [Versioning](versioning.md).

`dev` tracks live `dev` branches for node, client, and sidecar ([casper-node `dev`](https://github.com/casper-network/casper-node/blob/dev/node/Cargo.toml) currently declares `2.2.4` with [casper-types `8.0.0`](https://github.com/casper-network/casper-node/blob/dev/types/Cargo.toml)).

Repeated `make build dev` can reuse Docker layers that clone those branches, so the image may keep an older tip after upstream moves. Refresh with a full re-clone:

```sh
make build-no-cache dev
```

```sh
make start stable
make start 2.2
make start-all dev    # NCTL + MCP
```

Separate compose profiles:

- `cors-anywhere` - browser CORS proxy on `11100`
- `mcp` - Rust MCP HTTP sidecar on `8790` (via `make mcp-http` / `make start-all`)
