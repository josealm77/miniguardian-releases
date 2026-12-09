# Security review 2026-12-09 (read-only, 5 parallel reviewers)

Status: all verified/reported items FIXED on main except #6 (seal runs repo code as root: design decision), and lows: content-scan junk-prefix zips, mg-supply sidecar hash key, fleet discovery slots, Claude-internal git fsmonitor. Feeds stay unsigned (third-party). Commits 921ebb8 849c35f 8955bb0 113a991 5d4d4dd c34911f 7da5561 da54523 fa2b6aa 3b47dbb; Chromium removed from browser_visit by owner decision.
Not in scope: jayce_kernel*, shim, evidence folders, deception layer.

## Critical / High

1. **Download guard → local root (CRITICAL, verified).** `miniguard/src/download_guard.rs`
   - `scan_dir` uses `path.is_file()` (line 450), which follows symlinks.
   - In copy mode (the shipped default), `quarantine_path` reads the mode with `symlink_metadata(src)` (line 745). For a symlink that is 0777, so the new mode is 0666.
   - `set_permissions(src)` (lines 750-753) then follows the link, so the root file it points at becomes world-writable. Two ways in:
     - race: `rename()` a symlink over a young `x.sh` after it is hashed;
     - no race: a symlink to any root file changed in the last 300 s.
   - Fix: open once with O_NOFOLLOW, fstat/fchmod/copy from that fd, and refuse anything that is not a regular file.
   - Same family, in `restore_quarantined` (lines 1316-1391, reported):
     - after the parent folder is checked, later steps use the path again, so the folder can be swapped for a symlink in between and the file renamed into /etc/profile.d;
     - the final `set_permissions` follows symlinks.
   - Fix pattern for both: `vault::restore_within` (dirfd plus renameat/fchmod).
2. **Packaged mg-seal always fails since beta-44 (HIGH, verified).**
   - `scripts/seal.sh:39` always sources `scripts/lib/jce_iso_guard.sh`. Neither the .deb nor the RPM ships it (checked the beta-47 .deb). The source line came in with 351bb35.
   - Every package install therefore runs unsealed: no seal.hashes, no read-only bin, no lockdown.
   - postinst still prints "installed and sealed".
   - Upgrades from an older seal leave stale hashes behind, which gives a sentinel kill and a false HOSTILE.
   - Fix: ship the lib, or inline it, or skip it for `--installed`/`--unseal`. Also make postinst stop saying "sealed" on failure.
3. **Governed agents escape via `systemd-run --user` (HIGH, verified).**
   - `mg_sandbox.rs`: the governed child profile never sets `deny_unix_connect`.
   - `mask_desktop_sockets` leaves `/run/user/<uid>/systemd/private`, `gnupg/` and `keyring/` reachable.
   - A non-Claude agent (opencode/agy/codex) can start a process outside Landlock, the cgroup and egress, then run `mg-tool-approve approve` on its own queued tools. The cgroup check is the only barrier.
   - The same route was fixed for plugins on 11-12, but not here.
   - Fix: `deny_unix_connect` on the child with a grant for the session socket only, and mask `systemd/`, `gnupg/`, `keyring/`.
4. **`ingest_link` passes the URL straight to curl (HIGH, verified).** `trust_terminal/.../tool_system.rs:3055`
   - The URL goes to `curl -sL` with no `--` and no scheme check.
   - `file:///home/u/.ssh/id_rsa` stores the file in memory, and `memory_recall` (no approval) gives it back.
   - `-K<cfg>` is option injection; `gopher://` and `dict://` reach local services.
   - The pop-up is yellow because `url` is not in `approval_risk::PATH_ARGS`.
   - Fix: `http_url()` + `--` + `--proto =http,https`.
5. **Agent terminal "read-only" git runs repo-config code outside the sandbox (HIGH, verified, only with `--agent-terminal`).**
   - `git status`/`diff`/`log -p` is auto-approved, but `.git/config` `core.fsmonitor` and `diff.external`/textconv execute code, and nothing in agent_terminal.rs guards repo config.
   - The line runs in mg-cli as the user: no Landlock, no cgroup, no net limit.
   - Fix: run read-only lines inside the session sandbox, or `GIT_CONFIG_NOSYSTEM=1 git -c core.fsmonitor=false --no-ext-diff --no-textconv`, plus refuse repo-local config.
6. **Root runs whatever is in the repo at seal time (HIGH, reported, design).**
   - `sudo bash scripts/seal.sh` installs `target/` binaries, scripts and units from the user-writable tree.
   - `mgcli_sign` auto-signs whatever `mg-cli` is in target/, and its "verify" is `--help` exiting 0.
   - The owner's sha256 check is the only defence today.
   - Fix idea: seal from a root-owned staging copy, and drop auto-sign.
7. **`deploy.sh` builds as root (HIGH, reported).** It runs cargo as root, puts `$HOME/.cargo/bin` on PATH, and pipes curl into sh for rustup, yet the script still advises using sudo. Fix: refuse cargo when EUID=0.
8. **Agent-written Claude settings are trusted next launch (HIGH, plausible; needs a live check).**
   - `--settings` pins only a few keys and no `--setting-sources` is passed.
   - A workspace `.claude/settings.json` `env.ANTHROPIC_BASE_URL` / `HTTPS_PROXY` could redirect Claude's own traffic and token on the next launch.
   - Fix: pin or scrub those env keys, or restrict setting sources.

## Medium
- **`network_fetch`** (reported):
  - CRLF in the URL path injects raw HTTP requests;
  - no loopback, private or metadata address block.
- **curl `-L` redirects** bypass the approved host (reported), and `browser_visit` uses Chromium `--no-sandbox` on untrusted pages.
- **Leak guard is git_push only** (reported): send_email body, URL query, web_search and DNS labels are unscanned.
- **Antigravity hub** (reported): deregister/kill of the hub by the agent, and the hook-bridge fails open; possibly never effective under sudo (different XDG_RUNTIME_DIR).
- **Session socket `read_line` has no cap** (reported), so a governed agent can OOM the root mg-cli. Same for the session hub.
- **Shell gate hides `.claude.json` but not `~/.claude/backups/.claude.json.backup.*`** (verified: only the 2 names are hidden).
- **Claude's own unix sockets** (reported): the claude-in-chrome bridge socket is reachable from a governed session. Cloud features (artifacts, remote agents, connectors) go out through Claude's 443 without a MiniGuardian ask.
- **Claude's internal `git status`** may run fsmonitor inside its own ungated process (plausible).

## Low
- **Threat feeds** are unsigned, use `@latest`, and are not filtered for loopback/LAN addresses, so a compromised feed could block DNS or the gateway.
- **mg-supply meta sidecar** hash has no key.
- **Fleet discovery slots** can be filled from the LAN; TLS still blocks joining.
- **`--settings` insertion** after a value-taking flag (`claude --model`) is eaten as its value.
- **Content scan** skips zips that have a junk prefix.
- **vscode-extension**: `m.from` is not escaped in the chat webview.

## Checked and solid
- Vault restore.
- Shadow rollback.
- Cron hold.
- tool-approve socket.
- Management socket.
- Broker status binding.
- Codie hand-over.
- Pop-up escaping.
- Gossip TLS and signed rules.
- Browser Guard extension and native host.
- Plugin re-hash before exec.
- License Ed25519.
- Package modes.
- Subagents (same process and rules) and worktrees (inside the workspace).
