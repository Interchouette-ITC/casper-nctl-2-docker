# Changelog

All notable changes to **casper-nctl-2-docker** packaging and the **MCP sidecar** are listed here.

Image tags (`stable`, `2.2`, `dev`, …) are shared by the NCTL and MCP images - see [docs/versioning.md](docs/versioning.md).

## Unreleased

## [2.2] - 2026-12-21

### Changed

- MCP crate `0.3.0`: migrate from mcpkit to **rmcp 3.16.0** (stdio + Streamable HTTP on `/mcp`); use `ServerConfig` instead of deprecated `ServerInfo`; refresh Cargo dependencies.
- Profiles `stable` / `2.2`: bump node pin `v2.2.2` → `v2.2.4` (casper-types `8.0.0`); client stays `v5.0.1`, sidecar stays `v2.1.0`.
- Profile / Hub tag `dev`: restore live `dev` branches for node, client, and sidecar (casper-node `dev` declares `2.2.4`).

## [2.2] - 2026-08-02

### Added

- MCP sidecar image `interchouette/casper-nctl-2-docker-mcp` (`:2.2`, `:latest`, `:dev`): stdio + Streamable HTTP on port **8790** (`/mcp`).
- Make targets: `start-all`, `stop-all`, `mcp-http`, `mcp-http-stop`, `run-mcp`, `run-mcp-http`, MCP image build/push helpers.
- MCP tools for compose/Hub lifecycle, faucet/assets inspection, and log tail/grep (secrets never returned).
- Docs (`docs/`, MkDocs) and Hub rename to `casper-nctl-2-docker`.
