# Changelog

## Unreleased

- Close kitty when its operation finishes. Previously every operation left an idle kitty process running.

## 0.3.3

- Published as a pre-release: some native acceptance checks are still open. See the [acceptance report](docs/releases/0.3.3-verification.md).
- Added a System/Light/Dark theme choice in Settings.
- Added **Stop waiting** for terminal operations whose terminal never opened. Operations whose terminal was killed become cancelled, and damaged operation records can be dismissed.
- Use system OpenSSH paths, bounded subprocesses and one explicitly selected agent per operation; only missing GUI agent environment may use the macOS launchd agent.
- Track terminal completion separately from launch. Verify agent enrollment by fingerprint, retain pending/failed/cancelled results across app restarts, and prevent duplicate interactive enrollment.
- Fix valid ECDSA keys rejected because of short private scalars; validate generated pairs before publishing files. Passphrases never enter process arguments or completion receipts.
- Retain action errors and failed dialogs, allow trusted-host comparisons to be retried, block overlapping import pickers and invalid diagnostic ports, and improve modal keyboard/scroll behavior.
- Display the running version, executable, architecture, workspace, system tools and agent in Settings. Connection launch no longer implies successful authentication.
- Seal macOS bundles with an ad-hoc signature, retain Hardened Runtime and declare the Apple Events entitlement required for terminal automation. Developer ID signing and notarization remain unavailable.
- Keep delete confirmations open when lists refresh in the background.
- Insert new SSH config directives after the host's last directive, not beneath the next host's comment.
- Report an unavailable host key type as an error, not as a mismatch. Trusted Hosts results use words as well as icons.
- Keep the key list available when a subfolder disappears or cannot be read, and keep the project-folder list editable when a saved folder is missing.
- Keep a custom filename when the key algorithm changes. Show file times in local time.
- Treat `Match exec=…`, negated `exec` and unparseable Match/Include lines as unsafe for automatic configuration checks.
- Bring iTerm2 to the front, and keep Alacritty and kitty windows open after a failed command.
- Find Homebrew `ProxyCommand` helpers during authentication tests.
- Update source-map-js, vite, vitest, undici, parse5 and semver to resolve npm audit advisories in development tools.
- Expand IPC/PTY/loopback and UI regressions, including failed authentication, cancellation, restart and public-key installation through the production command.

## 0.3.2

- Added **Replace key references** in key details: choose a new identity, inspect host/profile references, select changes, review before/after values and apply after acknowledging public-key registration.
- Preserve old key files, agent enrollment, annotations, Git profile aliases and repository URLs. Copies of the same identity cannot be selected as replacements.
- Detect stale keys/configuration, refuse altered plans and keep ambiguous/global/Match/wildcard references and external includes read-only in the wizard.
- Stage changes and per-file recovery backups before writing. On a write failure, attempt rollback without overwriting concurrent external edits; report any files needing manual recovery.
- Added frontend workflow tests, real IPC replacement checks and simulated multi-file write-failure coverage.
- Includes the 0.3.1 navigation and repository-access changes below; 0.3.1 was not published separately.

## 0.3.1

- Removed the standalone Repositories screen; repository relationships and shared project-folder coverage now live in key details. Existing scan roots are retained and saved navigation migrates to SSH Keys.
- Added reviewed access setup for an existing repository through a Git profile assigned to the selected key. Preview the remote URL, then explicitly apply it; retain a previous-config backup.
- Refuse conflicting SSH overrides, complex Git configuration, incompatible destinations and stale plans. Discovery stays read-only, and setup does not contact servers.
- Reuse the key’s reference scan rather than scanning all project folders a second time.
- Updated navigation, user guide, behavior and screen ownership documentation.

## 0.3.0

- Key details show fingerprints, files sharing an identity, agent state and local references.
- Fingerprint-based tags, purpose, notes and a planned replacement date live in a separate local metadata file. Tag filters and search help organize the key library.
- Read-only key audit reports unencrypted keys, malformed/mismatched pairs, duplicate identities, missing public companions, excess permissions and absent local references. Relationship discovery scans selected project folders once per audit.
- Metadata writes reject stale revisions and changed key identities; unreadable metadata does not block the key library.

## 0.2.0

### Added

- Git account profiles with dedicated aliases, key selection, `IdentitiesOnly` and clone URLs.
- Read-only local repository discovery, remote/profile/key mappings and key-deletion impact previews.
- Effective OpenSSH configuration diagnostics and explicit bounded authentication tests.
- Existing-key import with source revision and duplicate fingerprint checks; missing public-key recovery.
- Agent lifetimes, end-of-workday enrollment and per-use signing confirmation.
- Nested key discovery, permissions review/repair, source-aware Include editing and previous-file recovery.
- Isolated workspaces and production IPC acceptance coverage, including temporary agent and localhost SSH scenarios.

### Changed

- Compact terminal-inspired interface with system monospace typography, graphite/teal colors, consistent controls and outline icons.
- Navigation grouped into Workspace, Security and Tools, with documented screen ownership.
- SSH Config renamed to SSH Hosts; Known Hosts renamed to Trusted Hosts.
- Removed the duplicate Launcher screen. Connections live in SSH Hosts; terminal preferences and shared file recovery live in Settings. Existing Launcher navigation migrates to SSH Hosts.
- New terminal-and-key application icon, monochrome tray mark and matching browser icon.
- Reorganized README and added user, development, release and security documentation.
- Release automation validates matching versions/tags and creates a draft after tests.

### Fixed and hardened

- Tauri IPC argument naming, key algorithm decoding, event cleanup and background blocking work.
- Configuration preservation, stale-edit protection, atomic replacement and hidden backups.
- Symlink/path mutation checks, existing-key overwrite prevention and fingerprint-checked deletion.
- Passphrase-protected key generation without subprocess argument exposure; encrypted agent enrollment through a terminal.
- Terminal command quoting, macOS automation error reporting and selected agent socket propagation.
- Known-host parsing, nonstandard ports, expected-record bulk deletion and network key comparison.
- `ssh-copy-id` no longer skips a new key simply because another identity already authenticates.
- Dock/window reopening, tray configuration, frontend capabilities and Content Security Policy.
- Updated dependencies; remaining target-specific Rust advisories are documented rather than suppressed.

### Release scope

macOS only. Builds are unsigned and not notarized with the current workflow. Scanning reports configured relationships, not proven authentication; recovery does not back up private keys. See [behavior](docs/BEHAVIOR.md) and [release guide](docs/RELEASING.md).
