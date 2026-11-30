---
name: cand-relay-rust-development
description: Build/test/lint/format commands (Makefile targets), Rust coding rules and pre-finish checklist for the cand-relay Cargo workspace. Use whenever writing, modifying, reviewing, building, testing, linting or formatting Rust code in this repository.
---

<!--
SPDX-FileCopyrightText: 2026 Copyright (c) Contributors to cand-relay

See the NOTICE file(s) distributed with this work for additional
information regarding copyright ownership.

This program and the accompanying materials are made available under the
terms of the Apache License Version 2.0 which is available at
https://www.apache.org/licenses/LICENSE-2.0

SPDX-License-Identifier: Apache-2.0
-->

# cand-relay Rust Development

Rust Cargo workspace (edition 2021): `cand-relay` (binary), `cand-relay-core` (socketcand
protocol + TCP server) and the backends `cand-relay-backend-{mock,socketcan,vector}`.
The minimum supported Rust version is `STABLE` in the `Makefile`.

## Commands

Always use the `make` targets below for building, testing, linting and formatting; never run
bare `cargo build/test/clippy/fmt`, `cargo +nightly ...` or `cargo deny`. The `Makefile` pins
the toolchains (`STABLE`, `NIGHTLY`) and passes `--locked`; the local default toolchain may be
newer and then reports clippy lints CI does not have, or formats differently (`.rustfmt.toml`
uses nightly-only options). If lints fire in code you did not touch, first check that you used
`make`. Extra cargo arguments go through `ARGS="..."`, e.g. `make lint ARGS="-p cand-relay-core"`.

```sh
make build                       # workspace build (SDK-free: make build-all-features)
make test                        # workspace tests (SDK-free: make test-all-features)
make lint-nightly-all-features   # pinned-nightly clippy, deny warnings (as in CI)
make lint                        # stable clippy (all SDK-free backends: make lint-all-features)
make fmt                         # pinned-nightly rustfmt (check only: make fmt-check)
make deny                        # cargo deny check (single check: make deny ARGS=licenses)
make precommit                   # pre-commit hooks (as in CI: make precommit-all-features)
make help                        # list all targets; `make doctor` checks the toolchain setup
```

Run a single test: `make test ARGS="-p <crate> <test_name>"`.
Logging level: `RUST_LOG=debug`.

Missing toolchains or tools: `make setup-devenv` (installs the pinned toolchains, cargo-deny,
uv and the pre-commit hooks).

### Features and the Vector backend

- Never use `--all-features`: the Vector backend (`vector-windows` / `vector-linux`) needs
  Vector's non-redistributable XL Driver Library. Use the `*-all-features` targets instead;
  they enable every SDK-free backend (`mock`, `socketcan`).
- Vector builds need `VXLAPI_H` and `VXLAPI_LIB_DIR` (see `docs/vector-sdk.md`) and are not
  run in CI: `make build-vector-linux`, `make test-vector-linux`, `make lint-vector-linux`
  (and the `-windows` variants). Only run them if the SDK is available; otherwise say that
  Vector-specific code was not compiled.

## Rules

- Clippy `pedantic` is denied workspace-wide; also denied: `unwrap_used`, `indexing_slicing`,
  `arithmetic_side_effects`, `string_slice`, `clone_on_ref_ptr`, `separated_literal_suffix`.
  Use `checked_*`/`saturating_*`, `.get()`, and `?` instead. `unwrap` and indexing are allowed
  in tests only (`clippy.toml`).
- `#[allow(...)]` needs a `reason`; prefer `#[expect(..., reason = "...")]` where applicable.
- Errors: `thiserror` in library crates; `anyhow` only in the `cand-relay` binary. Error
  messages start with a capital letter.
- Logging: `tracing` macros.
- Modules: `foo.rs` + `foo/`, never `foo/mod.rs`.
- Comments: `//` only, explain why, no banner comments, no non-ASCII characters (except `µ`,
  `§`) and no typographic punctuation (em/en dashes, curly quotes, ellipsis). Document public
  items with `///`.
- New files need the REUSE/SPDX header (the `reuse-annotate` pre-commit hook adds it).
- New dependencies must go through `[workspace.dependencies]` and pass `make deny` (allowed
  licenses are listed in `deny.toml`).
- Dependency versions must support the `STABLE` toolchain. Never pass `--ignore-rust-version`
  or use `cargo update --precise` to force a version that requires a newer Rust.
- Keep `README.md` (wire protocol, configuration) and `docs/architecture.md` in sync with
  behavior changes.

## Before finishing a change

1. `make fmt`
2. `make lint-nightly-all-features`
3. `make test-all-features`
4. `make precommit`
