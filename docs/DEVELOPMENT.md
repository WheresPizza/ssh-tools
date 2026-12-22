# Development

## Prerequisites

- macOS and Xcode Command Line Tools.
- Node.js matching `package.json`: `^22.22.2 || ^24.15.0 || >=26.0.0`.
- Stable Rust via rustup.
- OpenSSH tools: `ssh`, `ssh-keygen`, `ssh-add`, `ssh-agent`, `ssh-keyscan`; `ssh-copy-id` for installation tests.

```sh
npm ci
npm run tauri dev
```

`npm run dev` starts only the Vite frontend; real SSH commands require the Tauri runtime. Rust code lives in `src-tauri/src`, frontend features in `src/features`, shared components/styles in `src/components` and `src/styles`.

## Checks

```sh
npm test
npm run build
cargo fmt --manifest-path src-tauri/Cargo.toml -- --check
cargo test --locked --manifest-path src-tauri/Cargo.toml
cargo check --locked --manifest-path src-tauri/Cargo.toml
npm run release:check
npm audit
cargo audit --file src-tauri/Cargo.lock
```

`cargo audit` requires the separately installed cargo-audit tool. Findings and target-specific limitations are tracked in [Behavior](BEHAVIOR.md); a successful build is not proof of a clean dependency audit.

Rust tests generate temporary keys and exercise production handlers through Tauri IPC, including source revisions, import, profiles, repository relationships and an isolated agent. The 0.3.0 scenario also checks shared annotations across key copies, stale/fingerprint guards, read-only audit byte/permission/timestamp invariants, and incomplete relationship scans. Frontend tests cover payloads, destructive confirmations, navigation migration, shared recovery, agent settings, annotation draft preservation, tag search, audit filtering, replacement reminders and event cleanup.

Optional localhost integration (requires `/usr/sbin/sshd`):

```sh
SSH_GUI_LOCAL_NETWORK=1 cargo test --locked --manifest-path src-tauri/Cargo.toml acceptance::local_workflow -- --nocapture
```

This runs a temporary server bound to `127.0.0.1` and exercises authentication, key installation and key comparison. It uses temporary keys/configuration. The system `ssh-copy-id` creates and removes its own scratch directory under `~/.ssh`; it does not alter existing keys or config.

## Isolated manual testing

After building, create a workspace and run the binary directly:

```sh
preview_dir=$(mktemp -d /private/tmp/ssh-gui-preview.XXXXXX)
SSH_GUI_WORKSPACE="$preview_dir" SSH_AUTH_SOCK="$preview_dir/no-agent.sock" src-tauri/target/release/ssh-gui
```

The visible banner identifies the workspace. SSH files live in its `ssh/` subdirectory; app preferences and UI storage are isolated too. The example intentionally has no agent. `SSH_GUI_WORKSPACE` alone does not isolate an inherited agent: use a separately created `ssh-agent` socket to test enrollment. Keep any keys you want before manually removing a test workspace. Never point a test at a real server unless that test is explicitly intended.

## Build and assets

```sh
npm run icons
npm run release
```

`public/app-icon.svg` is the editable application icon source; `src-tauri/icons/tray-source.svg` is its monochrome menu-bar counterpart. The icon script generates the desktop assets reproducibly with the installed Tauri CLI. Do not hand-edit generated PNG, ICO or ICNS files.

The default release command bundles `.app` and `.dmg` for the current architecture. For a faster application-only build:

```sh
npm run tauri build -- --bundles app
```

See [Release guide](RELEASING.md) before tagging. Follow the [interface guidelines](INTERFACE_GUIDELINES.md) and [screen ownership](SCREEN_OWNERSHIP.md) when adding UI.

The 0.3.1 acceptance scenario covers repository access preview/apply through real Tauri IPC: unchanged preview, stale config/fingerprint rejection, Git locks, forged plans, SSH override/include/push-URL conflicts, exact-folder inspection and previous-config backup. UI tests cover removed navigation migration, folder coverage and explicit URL review/application.

The 0.3.2 key replacement scenario verifies selection of main/included host directives and a Git profile through IPC; unchanged old/new key bytes and metadata; preserved unselected, Match, wildcard and external references; stale config/fingerprint and forged-plan rejection; CRLF/comment preservation; and recovery backup discovery. Unit tests inject a write failure after the first file to verify rollback and preflight refusal before any config change. UI tests cover the four steps, empty initial selection, blocked references, registration acknowledgement, same-identity exclusion, cancel and stale-plan refresh.

## 0.3.3 stabilization validation

See [the 0.3.3 matrix](releases/0.3.3-verification.md) for what was and was not verified natively. `npm test` / `cargo test` are necessary, not sufficient. The lifecycle test now executes the production terminal wrapper through a controlling PTY with disposable passphrases. It checks actual exit receipts, same-agent fingerprints, failed/cancelled input, duplicate submission and receipt recovery in another process. Loopback installation calls the production `copy_key_to_server` IPC; a forced server session confines HOME and authorized_keys to the fixture. Python 3 and system OpenSSH are required for these macOS acceptance tests. Run them in the foreground: a non-interactive shell makes `&` jobs ignore SIGINT, so the Ctrl+C scenarios fail there.

The fixture `src-tauri/tests/fixtures/ecdsa-short-scalar` is an intentionally public, disposable test key. Never use it for authentication outside tests. It reproduces a valid OpenSSH ECDSA mpint that the older ssh-key decoder rejects. The reader falls back to bounded OpenSSH validation for this format; ECDSA generation uses the library's P-256/P-384 generation support so encryption does not depend on the defective decoding path. Every generated algorithm is checked for OpenSSH compatibility.

Native acceptance must use packaged apps and copied data from 0.2.0 and 0.3.2, with a dedicated agent. LaunchServices environment injection may isolate the workspace but does not itself prove Finder/Dock behavior without prepared environment. Do not substitute a captured command, browser mock, PTY or screenshots of a preview for a missing native terminal test. Record blocked gates explicitly.
