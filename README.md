> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# README

## Upgrade proposal verification

Suppose you want to verify a new upgrade proposal with code commit `<COMMIT>` and binary hash `<HASH>`.

0. Install Docker (only once).
1. Clone the repository (only once): `git clone https://github.com/TaggrNetwork/taggr.git`
2. Change into the project directory: `cd taggr`
3. Fetch all refs and check out the commit: `git fetch --all && git checkout <COMMIT>`
4. Run `make release`.
5. Check that the printed hash matches the `<HASH>` value from the release page.

`make release` runs the full validation pipeline (lints, Rust tests, Playwright e2e) inside a container and only produces a hash if everything passes. A failing release therefore cannot be hashed — the printed hash is a signal that the source passed validation and the production wasm was built by the reproducible release builder. Podman is used automatically if installed; otherwise Docker. Override with `CONTAINER=docker make release`.

The production wasm is always built in a `linux/amd64` container so its hash matches Linux verifiers. On amd64 hosts this is a single container that runs tests then the production build. On non-amd64 hosts the e2e gate runs in a host-native container (`TEST_PLATFORM`, e.g. `linux/arm64` on Apple Silicon — PocketIC doesn't tolerate qemu emulation), then the production wasm is built by a separate amd64 artifact container. The build is reproducible from a cold Cargo target via `codegen-units = 1`, `lto = true`, `strip = true`, `panic = "abort"` in `Cargo.toml` plus `--remap-path-prefix` in the Dockerfile, so the two-container path produces the same hash as the single-container path. Only `taggr.wasm.gz` is copied out via `RELEASE_ARTIFACT_DIR`; the Cargo target directory stays inside the container so macOS bind-mount semantics don't change the hash.

> **Note:** the migration from dfx to icp-cli changed the released `taggr.wasm.gz` hash basis: `candid:service` metadata now comes from `src/backend/taggr.did` (added by `ic-wasm` in `build.sh`) and compression is done by `gzip -nf9` in `build.sh`. Rebuilds of the same commit remain deterministic; hashes from before the migration are not reproducible with the new pipeline.

By default `make release` is quiet — only stage markers (`==> [N/7] ...`), the Playwright run, and the final hash print. To stream every underlying tool's stdout/stderr (cargo, icp, npm, build.sh) for debugging, set `VERBOSE=1`:

    VERBOSE=1 make release

Same flag works for
To create a backup of the Taggr state, run:

    make backup DIR=/path/to/backup

## Local development and contributions

Refer to the [local development](./docs/LOCAL_DEVELOPMENT.md) docs for instructions on how to work with Taggr locally.


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
