# OpenCode 2.6.7 (Rune) — macOS 12 fork build

This branch is a standalone snapshot of `anomalyco/opencode` **v2.6.7**
(`e78283a2217c8c7501c5b45a4687ab1781f8e8c2`) plus the patches used for the
macOS 12 (Monterey, Intel x64) fork release in
[`ig-goryunov/opencode-macos-12`](https://github.com/ig-goryunov/opencode-macos-12).

## Patches in this branch

- `packages/desktop/apps/desktop/scripts/build-app.sh`
  - `LSMinimumSystemVersion` set to `12.0` (upstream: `13.0`).
- `packages/desktop/features/updater/src/config.rs`, `config_os.rs`
  - updater service points to the fork's static feed:
    `https://raw.githubusercontent.com/ig-goryunov/opencode-macos-12/main/updates`
    (manifest `updates/opencode/desktop-rune/stable.json`);
  - macOS code-signing team policy disabled (`MacTeamPolicy::Disabled`) and
    Gatekeeper check skipped so ad-hoc signed fork builds can update from the fork feed.
- `packages/desktop/apps/desktop/src/lib.rs`
  - `isolate_fork_dirs()` redirects the bundled OpenCode CLI server's
    `XDG_DATA_HOME` / `XDG_CONFIG_HOME` / `XDG_STATE_HOME` to
    `~/Library/Application Support/OpenCode-macOS12/{data,config,state}`
    so the fork can run beside the Electron 2.4.3 app without sharing its database
    or service registration.
- `packages/desktop/apps/desktop/src/workspace/servers/sidecar/mod.rs`
  - local background server started with `--port 49376` (Electron 2.4.3 uses 49374).
- `packages/desktop/apps/desktop/src/workspace/servers/sidecar/shell_env.rs`
  - preserves the isolated XDG roots across the login-shell environment probe.
- `packages/desktop/apps/desktop/Cargo.toml`, `packages/desktop/Cargo.lock`
  - version stamped to `2.6.7` for the build.

## Browser engine

The browser fix is in the separately packaged browser engine (CEF 158):
in `Chromium Embedded Framework` the two macOS 13+ only imports
`_kVTCompressionPropertyKey_ReferenceBufferCount` (VideoToolbox) and
`_OBJC_CLASS_$_NSPreviewRepresentingActivityItem` (AppKit) are marked as weak
imports (chained-fixups import flag), and the engine bundle is re-signed ad-hoc.

Build command used for the release (macOS 12.7.6, Intel x64):

```sh
cd packages/desktop
export OPENCODE_RUNE_VERSION=2.6.7
export OPENCODE_RUNE_BUILD_CHANNEL=stable
export OPENCODE_RUNE_PROFILE=release-thin
export OPENCODE_NO_PGO=1
export OPENCODE_RUNE_BUNDLE_CLI=0
export OPENCODE_RUNE_BUNDLE_ASSETS=1
export OPENCODE_BROWSER_ENGINE_SOURCE="https://raw.githubusercontent.com/ig-goryunov/opencode-macos-12/main/updates/browser-engine/index.json"
export OPENCODE_BROWSER_ENGINE_TRUST="sha256:150be7df0129cf9c7164c6f3d8207e6b3e2223d223313e74257b0ea0d48783b1"
bash apps/desktop/scripts/set-crate-version.sh "$PWD" 2.6.7
apps/desktop/scripts/build-app.sh /tmp/opencode-build
```

Then copy `opencode-cli` and `opencode-cli.version` from the official v2.6.7
macOS app into `OpenCode.app/Contents/Resources/`, ad-hoc re-sign the app, and
package. The patched browser engine archive is published in the
`v2.6.7-macos12` release on the fork (`OpenCode-Browser-Engine-158.0.7.76-macos-x64.tar.zst`).
