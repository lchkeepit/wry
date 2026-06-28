# AGENTS.md

## Cursor Cloud specific instructions

`wry` is a single Rust library crate (the cross-platform WebView layer used by Tauri). There is no server, database, or web frontend — "running" the product means building the crate and launching one of the native GUI examples in `examples/`.

### Services / how to build, lint, test, run

Standard commands (no wrappers — plain Cargo):

- Build: `cargo build` (default features `protocol, os-webview, x11`).
- Lint: `cargo fmt --all -- --check` and `cargo clippy --all-targets`.
- Test: `cargo test --features linux-body` (matches CI in `.github/workflows/build.yml`).
- Run an example: `cargo run --example <name>` (e.g. `simple`, `custom_protocol`, `multiwindow`). See `examples/` for the full list.

### Non-obvious caveats

- System dependency `libwebkit2gtk-4.1-dev` (WebKitGTK 4.1 + GTK3) is required on Linux and is already installed in the snapshot. If `pkg-config --modversion webkit2gtk-4.1` fails, reinstall via `sudo apt-get install -y libwebkit2gtk-4.1-dev`; the update script does NOT install it.
- `cargo fmt` prints `Warning: can't set imports_granularity = Crate, unstable features are only available in nightly channel` on stable Rust. This is expected (`rustfmt.toml` uses nightly-only options) and does not fail the check.
- The crate emits two harmless `unexpected cfg condition value: v2_42` warnings during build/clippy. These are pre-existing and not errors.
- The examples open real native windows, so they need a display. This is a headless VM — run them under a virtual framebuffer:
  - Start once: `Xvfb :99 -screen 0 1280x800x24 -ac &` then `export DISPLAY=:99`.
  - WebKitGTK also wants a D-Bus session: `eval $(dbus-launch --sh-syntax)`.
  - Without a GPU you'll see `libEGL warning: DRI3 error` / `WEBKIT_DISABLE_COMPOSITING_MODE=1` helps; these warnings are non-fatal and rendering still works.
  - Capture proof with `scrot -o out.png` (and `xwininfo -root -tree` to confirm the window exists).
- `examples/custom_protocol` reads its HTML assets relative to the current working directory (`examples/custom_protocol/`), so run that example from the repo root.
- The CI miri job uses nightly + `cargo +nightly miri test`; nightly/miri are not installed by default and are optional for local dev.
