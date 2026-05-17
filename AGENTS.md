## Cursor Cloud specific instructions

### Overview

Warp is a Rust-based GPU-accelerated terminal emulator and agentic development environment. The main binary is `warp-oss` (open-source channel). The codebase is a Cargo workspace with 60+ crates under `crates/` and the main app under `app/`.

### Key commands

Refer to `WARP.md` and `CONTRIBUTING.md` for the full command reference. Quick summary:

- **Build**: `cargo build --bin warp-oss --features gui`
- **Run**: `WARP_SKIP_COMMON_SKILLS_INSTALL=1 cargo run --bin warp-oss --features gui` (or `./script/run` which also installs common skills)
- **Format**: `cargo fmt` (check: `cargo fmt -- --check`)
- **Lint**: `cargo clippy --workspace --exclude warp_completer --all-targets --tests -- -D warnings` and separately `cargo clippy -p warp_completer --all-targets --tests -- -D warnings`
- **Test**: `CARGO_BUILD_JOBS=2 cargo nextest run --no-fail-fast --workspace --exclude command-signatures-v2`
- **Doc tests**: `cargo test --doc`

### Gotchas

- **`libstdc++` linker error**: On fresh Ubuntu environments, `rust-lld` may fail to find `libstdc++.so` because the development symlink only exists under `/usr/lib/gcc/x86_64-linux-gnu/13/`. Create a symlink: `sudo ln -sf /usr/lib/gcc/x86_64-linux-gnu/13/libstdc++.so /usr/lib/x86_64-linux-gnu/libstdc++.so`
- **`command-signatures-v2`**: This crate requires Node.js with `corepack enable` for yarn v4 support. It is excluded from the standard test command. Run `corepack enable` before building the full workspace.
- **OOM during test compilation**: The `warp` lib test binary is very large. Use `CARGO_BUILD_JOBS=2` to limit parallelism and avoid OOM kills on 16GB VMs.
- **Integration tests require a display**: Tests in `crates/integration/` need a running display server and terminal. In headless VMs, expect ~224 integration test failures. Unit tests (6400+) should all pass.
- **Clipboard tests fail headless**: The `warpui` clipboard tests need a display/clipboard service.
- **`XDG_RUNTIME_DIR`**: Must be set for the GUI app to launch (e.g., `export XDG_RUNTIME_DIR=/tmp/runtime-ubuntu && mkdir -p $XDG_RUNTIME_DIR`).
- **`WARP_SKIP_COMMON_SKILLS_INSTALL=1`**: Set this env var when running `./script/run` or `cargo run` to skip the interactive common-skills installer prompt, which blocks non-interactive sessions.
- **Rust toolchain**: Pinned to `1.92.0` via `rust-toolchain.toml`. Rustup automatically picks this up.
- **`protoc`**: Required at v25.1+. The bootstrap script installs from GitHub releases.
