# Behavior and security boundaries

Reference for SSH GUI 0.3.3. Read alongside the [user guide](USER_GUIDE.md).

## Data handling

SSH data stays in `~/.ssh`. App preferences live in the platform config directory under `ssh-gui`; launch history is stored locally in the webview.

Configuration updates preserve unchanged text and refuse stale edits. Before changing a config file or `known_hosts`, the app saves the previous contents as `.config.ssh-gui.bak` or `.known_hosts.ssh-gui.bak` (one previous version). Writes use private temporary files and atomic replacement. Key creation refuses existing private **or** public filenames. Deleting a key removes it from the connected agent when present; it does not revoke keys already installed on servers.

The key library manages regular private-key files beneath the SSH directory (up to 32 directory levels). Symbolic links are not followed for key mutations or permission repairs. OpenSSH keys expose their public portion even when encrypted; the app can copy it without a `.pub` companion. Encrypted legacy PEM keys require their companion. Malformed keys are shown with an error and cannot be mutated through the app.

Generated keys are encrypted in Rust using the supplied passphrase; the passphrase is not passed in subprocess arguments. Encrypted agent enrollment prompts in the terminal and uses the app's selected agent socket. Key deletion checks the displayed fingerprint before removing a pair.

The editor displays physical Host blocks, including source paths; it does not calculate effective inherited options. Included files outside the SSH workspace are read-only. Duplicate aliases are addressed by source and line. Include/Match sections and unknown directives are preserved; reordering files with Include, Match, duplicate aliases or wildcard rules is disabled because ordering affects SSH behavior. Hidden backups avoid matching ordinary Include globs. Include traversal is limited to 16 levels, 256 files and 2 MiB per file.

A network key comparison reports whether the scanned key matches the stored key; it is not independent proof of the server's identity. If the server does not offer the stored key type, the comparison reports an error naming the offered types, not a mismatch. Hashed names and certificate-authority/revocation records cannot be compared this way.

Copy to Server uses `ssh-copy-id -f` so an existing configured identity cannot incorrectly cause the new key to be skipped. Repeating the operation can append a duplicate authorized-key entry. The terminal reports authentication and installation results.

## Key annotations and audit

Annotations live in `key-metadata.json` under the application config directory (`settings` in isolated mode), keyed by SHA256 fingerprint. Copies share tags, purpose, notes and a replacement date. Deleting or moving a key file does not delete its annotations; importing the same identity restores that association. Metadata does not contain private key bytes and is not encrypted; do not store secrets in notes. Writes use the common private atomic-write mechanism, retain one previous metadata version and reject stale revisions, symlink destinations and changed key fingerprints. The Settings recovery inventory covers SSH files, not this metadata file.

Limits: 20 tags, 64 UTF-8 bytes per tag, 256 bytes for purpose, 4096 bytes for notes and a 1 MiB metadata file. Tags cannot contain commas or control characters. Notes allow newlines and tabs. Dates must be real YYYY-MM-DD dates. A planned date does not expire the key; the UI compares it with the local calendar date during audit rendering.

Audit results are snapshots, not continuous monitoring or proof of successful authentication. The audit reads key files and current permissions, checks supported keypair identities, and scans configured repository folders once for the whole library. It never connects to servers, executes repository SSH commands, unlocks encrypted keys or applies fixes. Failed permission/relationship checks produce incomplete-check warnings. No local references means only that none were found in the checked data. Permission repair remains a separate explicit action. Details list references for the selected file and identify other local copies; they do not combine different paths into an assumed effective SSH identity.

## Profile, repository and diagnostic behavior

Git profiles occupy a generated section at the start of the main SSH config. Profile metadata and directives are saved in one atomic write. The original configuration follows an explicit `Host *` boundary and is preserved byte-for-byte when the last profile is removed. The generated section is read-only on the SSH Hosts screen; use Git Profiles to edit it. External changes to that generated section are rejected rather than overwritten. Register the public key with your Git provider yourself; saving a profile does not register or verify an account. Other existing wildcard `IdentityFile` directives may add further candidates; Diagnostics shows the effective configuration.

Project scan folders are managed in key details and shared by all keys. Repository scans are read-only and limited to selected folders: up to 32 roots, 12 directory levels, 20,000 visited directories and 2,000 repositories. Hidden folders, symlinks and common dependency/build folders are skipped. Scan warnings identify incomplete results. Relationships represent declared key candidates, not proof of actual use: SSH Match rules, agent keys, Git includes, `core.sshCommand`, environment overrides and global URL rewrites can alter authentication. Git configuration includes and repository SSH commands are never executed by the scanner. Remote URL credentials are hidden in the UI. Removing a scan root does not remove files. A saved folder that no longer exists stays in the list with a scan warning until you remove it.

Deletion previews inspect current SSH config, profiles and the selected repository folders. Unscanned projects and remote installations are outside that check. Removing a profile keeps its key and does not rewrite Git remotes.

Diagnostics evaluates configuration with `ssh -G`. Automatic evaluation refuses `Match exec` and dynamically expanded Include paths. Configuration evaluation can perform hostname resolution. Authentication is a separate explicit action using public keys, batch mode, strict existing host trust, no remote shell/command, no port forwards and an eight-second process-group timeout. Proxy configuration is honored; Homebrew's standard folders are added to the search path so that `ProxyCommand` helpers are found when the app is opened from Finder. The app does not accept unknown host keys during diagnostics.

Import copies a validated source into a private staging directory, checks the reviewed source revision and fingerprint duplicates, and publishes without overwriting either destination file. OpenSSH encrypted keys keep their original bytes. Encrypted legacy PEM requires a public companion and displays that its pairing cannot be verified without unlocking; use OpenSSH format for self-contained public-key recovery.

Agent lifetime and confirmation constraints are enforced by `ssh-agent`, including after the app closes. Per-use confirmation requires a working agent-side `SSH_ASKPASS` helper; without confirmation, signing is refused. The UI refreshes actual agent membership on focus and every 15 seconds. OpenSSH does not expose current lifetime/confirmation constraints through key listing, so the UI labels settings as the last enrollment requested by this app session and does not invent policies for externally loaded keys.

## Dependency audit

`npm audit` reported zero vulnerabilities on 2026-12-23, after vite, vitest, undici, parse5 and semver were updated. These are development and build tools and are not part of the packaged app.

The Rust results below are from 2026-10-07 and were not repeated for the final 0.3.3 build; `Cargo.lock` has not changed since. RustSec prompted updates to `plist` (1.10.0, using quick-xml 0.41.0), `anyhow` (1.0.104), and `rand` 0.8 (0.8.8).

The full cross-platform Cargo lockfile still reports three vulnerability findings: quick-xml 0.38.4 (two XML DoS advisories, through Linux Wayland) and optional rsa 0.9.10 (Marvin timing advisory). Neither package is in the current macOS dependency tree (`cargo tree -i ...` reports no entries). The app generates/signs RSA keys through system OpenSSH; ssh-key's RSA arithmetic feature is not enabled. The glib warning is also outside the macOS tree.

RustSec additionally flags older unmaintained transitive Tauri libraries (fxhash, proc-macro-error and unic packages), and rand 0.7.3 used by PHF code generation. The rand advisory requires a custom reentrant logger and the log feature; that feature is absent from this dependency tree. These upstream maintenance findings remain visible; the project does not suppress them or claim an entirely clean cross-platform Rust audit. Linux/Windows releases are not validated by this iteration.


## Reviewed repository access (0.3.1)

Key details can inspect one selected checkout without recursively discovering other projects or changing scan roots. Setup uses an existing managed Git profile assigned to that exact key path. Preview validates the key fingerprint and records Git and SSH revisions. Applying recomputes the plan, respects Git’s config lock, writes atomically, and retains the previous config in `.git/.config.ssh-gui.bak`. Only the selected remote URL is updated. No repository hooks, SSH commands or network operations run.

The narrow writer supports ordinary `.git` directories, a single URL with no separate push URL, and ordinary SSH/HTTPS repository paths. It refuses symlinked metadata, Git includes, local SSH-command overrides, local URL rewrites, worktree config, credential-bearing URLs and incompatible destination settings. Linked worktrees remain supported for discovery only. Global Git configuration, environment overrides and dynamic SSH behavior remain outside the mapping guarantee; a configured alias is not proof of successful authentication. The Git backup is separate from Settings recovery.

## Key replacement (0.3.2)

The wizard discovers explicit path references across the current SSH configuration documents and managed Git profiles. It never changes key files, agent state, metadata, profile aliases, Git remotes or remote services. Same-fingerprint copies are not valid replacements. Expansion-bearing replacement paths are refused. Unsupported/dynamic IdentityFile values are reported as unresolved rather than guessed.

A plan includes both key fingerprints, document revisions, target IDs and exact before/after values. Apply recomputes the plan and validates the selection before writing. Named literal Host directives in writable managed files can be changed while preserving unrelated lines; global, Match and patterned/multiple-alias rules and external includes remain manual. Generated profile metadata and directives are updated together.

Before changing any config, the writer stages private replacement and rollback files plus standard per-file backups. Each rename is atomic. Detected write failures roll back prior writes only if the file still contains the wizard’s output; concurrent external edits are not overwritten. Failures requiring manual recovery name their paths. There is no cross-file OS transaction or crash-atomic guarantee; backups are available in Settings, and a multi-file recovery must restore each changed file. A final directory-sync failure explicitly reports that changes were written. Snapshot checks reduce stale-write risk but do not lock arbitrary external editors.

## 0.3.3 operation result contract

- `add_key_to_agent` returns a structured operation, not a boolean. A plain-key completion includes a verified fingerprint. Interactive enrollment has started/awaiting_input/completed/cancelled/failed states; only a zero exit receipt followed by a matching fingerprint in the operation's captured agent counts as completion.
- Runtime operation metadata and numeric exit receipts are stored in a private `operations/` directory under the application settings directory. They contain paths, public fingerprints and requested policy, never passphrases or terminal output. Completed results can be dismissed. **Stop waiting** abandons an operation whose terminal never started the command; a terminal that opens later will refuse to run it. A command that is already running must be interrupted in its terminal. If the terminal process is killed or the Mac restarts, the operation becomes cancelled instead of staying pending. A damaged record is shown as failed and can be dismissed. An interrupted command may report cancelled for signal exits or failed for nonzero passphrase/EOF exits; neither is reported as success.
- If the app was closed until after a key expired or was removed, verification can report absence even if ssh-add originally succeeded. It does not invent a historical success. In-memory enrollment policy is descriptive and never represents a queried agent restriction.
- System OpenSSH programs are selected by absolute path. Agent commands are bounded and use a single captured socket. Missing GUI agent environment may consult launchd; explicit invalid sockets and isolated workspaces never fall back to a different agent.
- **Connect** uses the system `ssh` with the terminal's own PATH and locale, so `ProxyCommand` helpers and `SendEnv` behave as in that terminal. Key installation puts system folders first in PATH and keeps the rest.
- Connection launch and successful authentication are separate. Server installation reports the terminal command's exit result and asks for authentication verification; it does not claim remote access merely because a window opened.
- `ssh-copy-id -f` still appends a selected public key and may create duplicates on repeated installation. The app does not silently remove that behavior or change server trust policy.
