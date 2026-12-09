# MiniGuardian — Governed Tool System Reference

*How AI agents use tools under MiniGuardian governance, and the complete list of available commands.*

---

## What Is the Governed Tool System?

> This page covers the **51 tools an AI can call** through MiniGuardian's
> approval gate. For **which AI programs** MiniGuardian recognises and governs
> (Claude Code, opencode, Cursor, Aider, and 60+ more), see the
> [AI Containment Manual §14.12](AI_CONTAINMENT_MANUAL.md#1412-recognised-ai-programs).

The **Embedded Tool System** (`ToolRegistry` in `trust_terminal/src/terminal/smart_terminal/tool_system.rs`) is MiniGuardian's native, in-process alternative to external MCP servers. When an AI agent runs under MiniGuardian governance (via `mg-cli`), **this is the tool system it uses**.

Every tool invocation passes through five security layers before any side effect occurs:

1. **Argument validation** — type checking, path traversal detection (`../etc/passwd` blocked before any file touch)
2. **Apodeixis mission gate** — a proof-checked mission reads the invocation's arguments as injected signals and vetoes unsafe inputs (fail-closed)
3. **Capability check** — ReadOnly tools auto-execute; Write/Exec/Delete/System/Network tools queue for human approval
4. **Human approval gate** — a human approves or rejects out of band (desktop Review pop-up, the TUI's Tool Approvals page, or the auth socket), always behind sudo; the agent cannot bypass this
5. **Audit logging** — every invocation recorded with effects, exit code, and approval ID (bounded to 2,000 entries, FIFO eviction)

### Why embedded (not external MCP)?

- **No attack surface**: subprocess eval is attack surface (PATH hijack, binary swap, runaway processes). The embedded tool system runs in-process, deterministic, fail-closed.
- **No network dependency**: everything is native Rust, no external servers to compromise or spoof.
- **Human-gated**: write/exec/delete/system/network tools return `202 Pending` until a human signs off.
- **Apodeixis-guarded**: every tool can carry an Apodeixis constraint mission; proof failure vetoes the tool before any side effect.
- **Audit trail**: every invocation lands in the audit log with effects and approval ID.

---

## How AI Agents Use Tools

### From the TRust Terminal (in-process)

When running inside the Smart Terminal, tools are invoked directly:

```
tool: write_file path=src/main.rs content="fn main() { ..."
```

The terminal routes through `ToolRegistry::invoke()`, which applies all five security layers and returns:
- `SUCCESS` + output (read-only tools)
- `PENDING` + approval_id (write/exec/delete/system/network tools)
- `ERROR` (validation failure, path traversal, Apodeixis veto)

### From the CLI (`mg-trust-tool`)

The `mg-trust-tool` binary connects to the daemon's auth socket and routes tool invocations through the governed `ToolRegistry`:

```bash
# Read-only tools (execute immediately, still audited)
mg-trust-tool read_file /path/to/file
mg-trust-tool list_files /path/to/dir
mg-trust-tool grep "pattern" /path/to/dir
mg-trust-tool search_code "fn main" /path/to/src
mg-trust-tool tree /path/to/dir
mg-trust-tool glob "*.rs" /path/to/dir
mg-trust-tool file_metadata /path/to/file
mg-trust-tool git_status /path/to/repo

# Write tools (queue for human approval)
mg-trust-tool write_file /path/to/file "content to write"
mg-trust-tool edit_file /path/to/file "old text" "new text"
mg-trust-tool append_file /path/to/file "content to append"
mg-trust-tool apply_patch /path/to/file "old" "new"
mg-trust-tool create_dir /path/to/new/dir
mg-trust-tool copy_file /source/path /dest/path
mg-trust-tool move_file /old/path /new/path
mg-trust-tool delete_file /path/to/file

# Execute tools (queue for human approval)
mg-trust-tool run_command "cargo build --release"
mg-trust-tool setenv MY_VAR "value"

# Network tools (queue for human approval)
mg-trust-tool network_fetch "https://example.com/api"
```

### From MCP Clients (Msty Studio, Antigravity, Claude, Gemini, etc.)

The `mg-mcp-bridge` binary fronts the daemon's `ToolRegistry` to any Model Context Protocol client over STDIO:

```
MCP client ──STDIO(MCP JSON-RPC)──> mg-mcp-bridge ──AF_UNIX(token)──> daemon tool:invoke ──> ToolRegistry
```

- `tools/list` advertises all 51 tools with JSON schemas
- `tools/call` maps to `tool:invoke <name> <json>` on the auth socket
- Write/exec/delete/network calls return MCP `remotePending: true` with the approval ID
- Approval stays human-owned and out-of-band — no MCP client can auto-approve its own mutations

### From Governed Sessions (`mg-cli`)

When launched via `mg-cli`, the child AI tool inherits the governed profile. The tool system is available through the daemon socket:

```bash
sudo mg-cli --curated-dev --deterministic --share-data --workspace ~ /path/to/ai-tool
```

---

### Internet from a governed session (`[session_egress]`)

Off by default. With `[session_egress] enabled = true` in
`/etc/miniguard/miniguard.toml` and `sudo mg-cli`, the agent's commands share
a private network that holds only loopback and MiniGuardian's proxy:

- **Lookups:** `curl`, `pip`, `npm` and `git` reach the internet through
  `HTTPS_PROXY`. The first visit to each new site asks the owner once per
  session (`sudo mg-cli session review`). `extra_hosts` never ask.
- **Fail closed:** a program that ignores the proxy has no network.
- **`preview_port {port}`** (asks first): the session's one dev-server port
  (`[session_egress] dev_port`, default 3000) becomes
  `http://127.0.0.1:<port>/` on the owner's computer.
  - The governor holds that port for the whole session.
  - Connections from other AI sessions are refused.
  - Output that looks like a secret ends the connection and raises a desktop
    notice.
  - Every connection is recorded.
- **`git push` asks the owner every time.** Use HTTPS remotes with a
  repo-scoped token. SSH (port 22) is blocked and SSH keys stay hidden.
- **Records:** every connection is in `mgx` under `-- egress (AI sessions) --`.

The agent process's own connection to its model is unchanged.

## Human Approval Flow

When a write/exec/delete/system/network tool is invoked, it queues instead of
running. The caller gets exit code `202` and a message like:

```
[TOOL GATE] 'write_file' requires human approval
ID: tool-0
Preview: ...
```

A human then decides, out of band — never the agent:

- **Desktop pop-up.** The logged-in user gets a notification with
  **Approve**, **Deny** and **Review** (on desktops that draw no notification
  buttons, such as COSMIC, clicking it opens a small dialog with the same
  choices):
  - for an `mg-cli` session's item, Approve / Deny run
    `pkexec mg-cli session approve|reject <id>`: your password decides, so a
    forged click can only raise the password prompt. A group of file actions
    also offers **Approve all**;
  - for a governed tool call waiting in the daemon, Approve / Deny resolve
    that one queued call directly, without a password. Only root or a desktop
    user's own processes may answer; a governed AI session and anything the
    daemon started (plugins) are refused;
  - **Review** opens a terminal running `sudo -k miniguard-status --approvals`:
    one screen for daemon calls, unregistered tools and every session's queue.

  From beta-31, a pop-up whose item was already decided (in the TUI or another
  pop-up) says so and asks no password. On a notification server without
  click support the notification text says which command to run. Pop-ups are
  coalesced (one per review target at most every 2 minutes).
- **TUI.** `sudo miniguard-status`, press `t` (Tool Approvals): `↑`/`↓` select,
  `Enter` approve, `x` reject. Governed tool calls are listed as `call`.
- **Auth socket** (token first line):
  ```bash
  sudo sh -c '{ printf "%s\n" "$(cat /run/jayce-operator/miniguard.sock.token)"; echo "tool:pending"; } | socat - UNIX-CONNECT:/run/jayce-operator/miniguard.sock'
  sudo sh -c '{ printf "%s\n" "$(cat /run/jayce-operator/miniguard.sock.token)"; echo "tool:approve tool-0"; } | socat - UNIX-CONNECT:/run/jayce-operator/miniguard.sock'
  sudo sh -c '{ printf "%s\n" "$(cat /run/jayce-operator/miniguard.sock.token)"; echo "tool:reject tool-0"; } | socat - UNIX-CONNECT:/run/jayce-operator/miniguard.sock'
  ```

**Dangerous items (beta-32).** Every queued item is checked by
`miniguard/src/approval_risk.rs`, a fixed set of rules with no model. An item is
**red** when it deletes or overwrites a disk, home or system folder, runs code
you cannot see (decoded text or `curl … | sh`), touches credentials
(`~/.ssh`, `~/.aws`, `~/.gnupg`, `/etc/shadow`, …), makes something run again
later (shell rc files, autostart, systemd, cron, `.git/hooks`,
`authorized_keys`), gains root or leaves the sandbox, hands the machine to a
remote party, or sends credentials out. A red item:

- has a red pop-up (`⚠ DANGEROUS — …`) listing its reasons in plain words, with
  hidden text shown decoded, and no Approve or Approve all button: **Review…**
  opens a dialog where you type the item's name (the file's base name, or the
  tool name);
- is approved on every path only with that name: `tool:approve <id>` and the
  session socket refuse it otherwise ("dangerous item: confirm with its
  name"); from a terminal, `sudo mg-cli session approve <id> --confirm <name>`;
- is never approved by Approve all, a group, the timed window or an
  auto-approve rule.

A Deny that ends the governed session is labelled `Deny — stops the AI
session` and asks once more. After 10 approvals in 5 minutes, a red prompt
adds "You have approved N items in the last 5 minutes. Read this one."

Tool calls queued inside an `mg-cli` session (the hook bridge) live in that
session's own registry: decide them with `sudo mg-cli session review`, which
the session's Review pop-up opens.

`trt-approve` / `trt-reject` (`plugins/trust-ai/bin`) manage the trust-ai
plugin's own file-based queue in `~/.local/share/trust-ai/approvals/`. They do
**not** approve daemon or `mg-cli` tool calls.

## Auto-approve (operator rules, earned trust, timed window)

Off by default. Configured by the operator in `/etc/miniguard/miniguard.toml`
(root-owned and immutable under the seal, so a governed agent cannot add rules
for itself); decided deterministically in `miniguard/src/auto_approve.rs`; every
auto-approval is logged (`[auto_approve] AUTO-APPROVED ...`), goes through the
same registry approve path and audit log as a human approval, and is reported to
the caller as `"auto_approved": "<basis>"`. Applies to calls queued in the
**daemon** (`mg-trust-tool`, `mg-mcp-bridge`); session items and unregistered
tools always wait for a human.

```toml
[auto_approve]
enabled = true

# 1. Rules: exact tool + every path the call touches under path_prefix.
[[auto_approve.rules]]
tool = "write_file"
path_prefix = "/home/you/projects/myapp"
# agent = "some-agent-id"        # optional: only this requesting agent

# 2. Earned trust: agents whose conditioning record earned
#    operator_prompt_threshold <= 1 get in-place edits approved under these
#    paths. Any fresh block steps the threshold back to 2 and ends it.
earned_trust = true
earned_trust_paths = ["/home/you/projects"]

# 3. Timed window: the operator opens it (TUI approvals page `w`, or
#    `autoapprove on 20` on the auth socket); capped here and at 120 min;
#    closed by `autoapprove off` or a daemon restart.
max_window_minutes = 30
```

| Mechanism | Tools it can approve |
|---|---|
| Rule | the one tool named in the rule |
| Earned trust | `write_file`, `edit_file`, `append_file`, `create_dir`, `apply_patch`, `doc_*` |
| Timed window | the earned set plus `copy_file`, `ingest_file`, `ingest_document` |

**Never auto-approved, whatever the config:** any red (dangerous) item, see
above; `run_command`, `network_fetch`,
`ingest_link`, `setenv`; relative paths or paths containing `..`; and any path
whose literal *or symlink-resolved* form is sensitive — shell rc files, `.ssh`,
`.gnupg`, `.git/hooks`, `.claude`, `.config`, `.local/share`, `.local/bin`,
`settings.json`, `hooks.json`, `.mcp.json`, `.gitconfig`, `/etc`, `/usr`,
`/root`, `/run`, MiniGuardian's own state, and similar. Deletes and moves are
only ever approved by an explicit rule.

## Complete Tool List (53 Tools)

> **Ported from the Jayce SDK.** The TRust Smart Terminal was vendored from the SDK's
> `trust_core` into the `trust_terminal` crate, and the governed-tool layer was
> extended here (covert-channel hard-deny, taint window, fixed `PATH` for
> `run_command`). The SDK registers four more tool families. From the action/editing
> family, `batch_edit` and `apply_template` were ported (2026-10-07, reworked; see
> "Multi-File and Template Tools" below). The rest of that family was left out because
> its tools did not do what they said: `smart_edit`, `refactor_code` and
> `semantic_patch` reported "applied" for operations they never performed or did by
> plain substring replacement, `structured_insert` replaced an unparseable JSON file
> with `{}`, `governed_run` claimed network/CPU/file isolation it never set up, and
> `governed_fs_action` deleted every empty file in a folder as "unused assets";
> `safe_replace` duplicates `doc_regex_replace`. The 53 tools below are what this
> build offers (19 read-only, 33 approval-gated, and `terminal`, which is
> decided per line; counted from the registry 2026-11-26).

### Read-Only Tools (18) — Auto-approve, still audited

| Tool | Description | Parameters |
|------|-------------|------------|
| `read_file` | Read a file's contents | `path` (required) |
| `list_files` | List files in a directory | `path` (optional, default `.`) |
| `search_code` | Search for a pattern in source files | `pattern` (required), `path` (optional) |
| `grep` | Regex search across files | `pattern` (required), `path` (optional), `case_insensitive` (optional), `include` (optional glob filter) |
| `file_metadata` | Return metadata (size, type, permissions, modified) | `path` (required) |
| `tree` | Recursively list a directory tree | `path` (optional), `max_depth` (optional, default 4) |
| `glob` | Expand a glob pattern into matching paths | `pattern` (required) |
| `list_env` | List environment variable names | *(no parameters)* |
| `getenv` | Read the value of an environment variable | `name` (required) |
| `git_status` | Read-only git status for the current repo | `path` (optional) |
| `git_log` | Show recent git commit history | `path` (required), `count` (optional, default 10), `args` (optional) |
| `git_diff` | Show working-tree or ref-range diff | `path` (required), `ref` (optional) |
| `git_blame` | Show line-by-line authorship for a file | `path` (required), `start_line` (optional), `end_line` (optional) |
| `systemctl_status` | Show systemd status for a service | `service` (required) |
| `clipboard_read` | Read the desktop clipboard | *(no parameters)* |
| `memory_search` | Semantic search over the `mg-mem` knowledge graph | `query` (required), `top_k` (optional, default 5) |
| `memory_recall` | List or search memories by tag | `tag` (optional), `limit` (optional, default 20) |
| `calc` | Evaluate an arithmetic or geometry expression | `op` (required: `add`, `sub`, `mul`, `div`, `mod`, `pow`, `max`, `min`, `sqrt`, area/perimeter/volume ops …), `a`, `b`, `w`, … (optional operands) |

### Write Tools (10) — Require human approval

| Tool | Description | Parameters |
|------|-------------|------------|
| `write_file` | Write content to a file | `path` (required), `content` (required) |
| `edit_file` | Replace text in a file | `path` (required), `old_string` (required), `new_string` (required) |
| `append_file` | Append content to an existing file | `path` (required), `content` (required) |
| `apply_patch` | Apply a unified-diff patch to a file | `path` (required), `old_string` (required), `new_string` (required), `count` (optional, 0=all) |
| `create_dir` | Create a directory (and parents) | `path` (required), `recursive` (optional, default false) |
| `copy_file` | Copy a file or directory to a destination | `source` (required), `destination` (required), `recursive` (optional) |
| `move_file` | Move or rename a file or directory | `source` (required), `destination` (required) |
| `delete_file` | Delete a file | `path` (required) |
| `git_commit` | Stage all changes and create a git commit | `path` (required), `message` (required) |
| `screenshot` | Capture a screenshot to a file | `output` (required) |

### Agent terminal (1) — decided per line

| Tool | Description | Parameters |
|------|-------------|------------|
| `terminal` | Run one TRust terminal line: bash syntax or a TRust command (`scaffold`, `build`, `ttest`, `dep`, `diagnose` …) | `line` (required), `cwd` (optional) |

**Off until the person switches it on:** for a whole governed session
`sudo mg-cli --agent-terminal …`, or for an agent calling the daemon's tools
`sudo mg-op agent-terminal on <agent-id>` (and `off`, `list`); the id is the one its
first refused line names (broker agents are per user: `mcp-broker:uid:<uid>`, one
switch and one terminal folder for all of that user's broker agents).
An agent cannot switch it. Every line is examined first (prompt guard, AI
containment, then a plain-rules line classifier) and goes one of three ways:

- **read-only** — runs at once: `ls`, `cat`, `head`/`tail` (no follow), `grep`, `wc`,
  `stat`, `git status|log|diff|show` (no `--output`/`--ext-diff`), and TRust's own
  read commands (`dev-list`, `peace`, `sec`, `tcode lint`, `trace <name>` …); only
  with no newline, no redirection, no `$`, globs, braces, `~` or backslashes, and no
  secret path (the agent's folder included). A read-only line must also stay **inside the session's
  workspace** (its folder and every path it names, symlinks followed, no `..`);
  agents start there. With no workspace known (agents calling the daemon directly),
  every line waits for approval.
- **needs approval** — queued as a `call` on the dashboard's `t` page and the pop-up,
  coloured like `run_command` (red items need their name typed): anything that
  writes, runs code, uses the network, reads a secret (`~/.ssh`, `.env`, keyrings,
  browser profiles, `env`/`printenv`), or is not understood.
- **refused, never queued** — `sudo`, `pkexec`, `doas` anywhere in the line, `su`,
  `passwd`, `approve`, and the person-only commands (`twrite`, `append`, `edit`,
  `undo`, `alias`, `unalias`, `history`, `playbook`).

Lines run as the person's user and never as root (a line is refused when there is
no person identity), with no input (nothing can wait for a password), at most 600 s
(read-only lines 20 s), keeping 1 MiB of output. Read-only lines run with fixed
program paths and none of the agent's carried state. Every line first passes the
prompt guard and AI containment, and queued lines are coloured like `run_command`
(never auto-approved). Each agent's `cd`, variables,
exports and venv carry to its next line; agents never share them, and nothing
reaches the host process. Every line is recorded in the audit chain (read-only
Allow, needs approval Escalate, refused Block). In the AI Constitution it sits
with `run_command`.

### Execute Tools (5) — Require human approval

| Tool | Description | Parameters |
|------|-------------|------------|
| `run_command` | Run a shell command | `command` (required), `cwd` (optional) |
| `setenv` | Set an environment variable; empty value unsets it | `name` (required), `value` (optional) |
| `run_tests` | Run the project's test suite (auto-detects cargo/npm/etc) | `path` (required), `tool` (optional), `args` (optional) |
| `lint` | Run the project's linter (auto-detects cargo/npm/etc) | `path` (required), `tool` (optional), `args` (optional) |
| `build` | Build the project (auto-detects cargo/npm/make/go) | `path` (required), `tool` (optional), `args` (optional) |

### Network Tools (6) — Require human approval

| Tool | Description | Parameters |
|------|-------------|------------|
| `network_fetch` | Fetch a URL over HTTP(S), bounded response | `url` (required), `max_bytes` (optional, default 8192, hard cap 1 MiB) |
| `web_search` | Search the web (DuckDuckGo lite fallback; configure `MINIGUARD_SEARCH_API` for structured results) | `query` (required), `count` (optional, default 5) |
| `browser_visit` | Fetch a page's HTML (not rendered; JavaScript does not run). Redirects only to other web addresses, never this computer or the LAN | `url` (required), `max_bytes` (optional, default 200 KB) |
| `rss_fetch` | Fetch an RSS/Atom feed | `url` (required), `count` (optional, default 10) |
| `git_push` | Push the current branch to its upstream | `path` (required), `remote` (optional, default `origin`), `branch` (optional) |
| `send_email` | Send a plain-text email via sendmail/msmtp if configured | `to` (required), `subject` (required), `body` (required), `from` (optional) |

### System / Desktop Tools (2) — Require human approval

| Tool | Description | Parameters |
|------|-------------|------------|
| `send_notification` | Send a desktop notification to the operator | `title` (required), `body` (required), `urgency` (optional, default `normal`) |
| `clipboard_write` | Write text to the desktop clipboard | `text` (required) |

### Memory Management (1) — Requires human approval

| Tool | Description | Parameters |
|------|-------------|------------|
| `memory_forget` | Delete a memory entry from the `mg-mem` graph by id | `id` (required) |

### Governed Document Tools (5) — Apodeixis mission-gated

These tools carry sealed Apodeixis missions that proof-check arguments before execution. Write tools additionally require human approval.

| Tool | Description | Parameters | Approval |
|------|-------------|------------|----------|
| `doc_read_lines` | Read a numbered line range from a text document | `path` (required), `start_line` (optional, default 1), `end_line` (optional, 0=to end) | Auto |
| `doc_insert_line` | Insert content after a given line number | `path` (required), `line` (required), `content` (required) | Required |
| `doc_replace_range` | Replace a range of lines (start..end inclusive) | `path` (required), `start_line` (required), `end_line` (required), `content` (required) | Required |
| `doc_regex_replace` | Replace all regex matches in a document | `path` (required), `pattern` (required), `new` (required), `count` (optional, 0=all) | Required |
| `doc_format_edit` | Edit a heading-delimited section (markdown/list aware) | `path` (required), `section` (required), `content` (required) | Required |

---

### Multi-File and Template Tools (2) — require human approval

Paths are relative to the workspace; absolute paths and `..` are refused.

| Tool | Description | Parameters | Approval |
|------|-------------|------------|----------|
| `batch_edit` | Same edit in several files: `replace` (literal), `regex_replace`, or `remove_lines` (drop lines containing the pattern). Files without a match are left untouched; one bad path refuses the whole batch before any write. Max 100 files. | `paths` (required, comma-separated), `operation` (required), `pattern` (required), `new` (optional) | Required |
| `apply_template` | Create a new file from a template (`rust_crate`, `python_pkg`, `config_toml`, `plugin_manifest`, `readme`). Never overwrites: fails if the file exists. | `path` (required), `template` (required), `variables` (optional, `name=..,author=..,description=..`) | Required |

---

### Semantic-Memory Ingest Tools (3) — Apodeixis mission-gated, require human approval

These store external content in the daemon's semantic memory graph, so each
carries a sealed `ingest_mission` and always queues for approval.

| Tool | Description | Parameters | Capabilities |
|------|-------------|------------|--------------|
| `ingest_file` | Read a local file and store its contents in the semantic memory graph | `path` (required), `tag` (optional) | ReadOnly + WriteFile |
| `ingest_document` | Read a document file and store its contents in the semantic memory graph | `path` (required), `tag` (optional, default `document`) | ReadOnly + WriteFile |
| `ingest_link` | Fetch a URL and store its contents in the semantic memory graph | `url` (required), `tag` (optional), `max_bytes` (optional, default 100 KB) | NetworkAccess + WriteFile |

---

## Apodeixis Mission Gating (Doc Tools)

The five document tools are protected by embedded, proof-checked Apodeixis missions. These missions read the invocation's arguments as injected `signal()` inputs and vetoes (fail-closed) on:

- **Path traversal**: any `..` or `/../` or absolute path starting with `/` in path-like arguments
- **Oversized payloads**: content > 1 MiB, patterns > 16 KB, paths > 4,096 bytes
- **Invalid ranges**: `start_line > end_line`, `start_line < 1`, `end_line < start_line`
- **Invalid counts**: negative counts in regex replace

The missions are sealed in the binary at compile time. The `args_to_signals()` function projects the tool's arguments into numeric signals (path-traversal flags, byte lengths, line positions, counts) and the mission cross-checks the invariants — proof of any disagreeing signal vetoes the invocation before any side effect.

```rust
// Example: doc_write_mission vetoes path traversal + oversized content
fn main() {
    let p = signal("path_has_traversal");
    let c = signal("content_len");
    if p > 0.0 || c > 1000000.0 || signal("path_len") > 4096.0 {
        emit_action("block_doc_insert_line", "unsafe_input")
    } else {
        emit_action("doc_insert_line", "docpath")
    }
}
```

---

## Security Layers (in order)

```
Agent invokes tool
    │
    ▼
┌─────────────────────────────┐
│ 1. Argument Validation      │  Type checking, path traversal, bounds
└─────────────┬───────────────┘
              │ pass
              ▼
┌─────────────────────────────┐
│ 2. Apodeixis Mission Gate   │  Proof-checked mission; fail-closed veto
└─────────────┬───────────────┘
              │ pass
              ▼
┌─────────────────────────────┐
│ 3. Capability Check         │  ReadOnly = auto-execute
│                             │  Write/Exec/Delete/System/Network = queue
└─────────────┬───────────────┘
              │
              ├─ ReadOnly ──────> Execute + Audit
              │
              ▼
┌─────────────────────────────┐
│ 4. Human Approval Gate      │  Review pop-up / TUI / socket (sudo)
└─────────────┬───────────────┘
              │ approved
              ▼
┌─────────────────────────────┐
│ 5. Execute + Audit Log      │  Recorded with effects, exit code, approval ID
└─────────────────────────────┘
```

---

## Capability Classification

| Capability | Auto-execute? | Examples |
|-----------|--------------|----------|
| `ReadOnly` | Yes (audited) | read_file, list_files, grep, tree, glob, file_metadata, list_env, getenv, git_status, doc_read_lines |
| `WriteFile` | No (approval required) | write_file, edit_file, append_file, apply_patch, create_dir, copy_file, move_file, doc_insert_line, doc_replace_range, doc_regex_replace, doc_format_edit, batch_edit, apply_template |
| `ExecuteCommand` | No (approval required) | run_command |
| `DeleteFile` | No (approval required, double-confirm) | delete_file |
| `NetworkAccess` | No (approval required) | network_fetch |
| `SystemModify` | No (approval required) | setenv |

---

## Audit Trail

Every tool invocation is recorded in the audit log (bounded to 2,000 entries with FIFO eviction):

```
ToolResult {
    success: bool,
    stdout: String,
    stderr: String,
    exit_code: i32,
    audit_id: String,      // unique invocation ID
    approval_id: Option<String>,  // set if human-approved
    effects: Vec<String>,  // e.g. ["write:src/main.rs:bytes=1024"]
}
```

The audit log is accessible via the daemon's management socket and the TUI's Tool Governance panel (`g` key in `miniguard-status`).

---

## Adding Custom Tools

Register a `ToolDefinition` with a Rust closure handler and optional Apodeixis constraint:

```rust
registry.register(ToolDefinition {
    name: "my_tool".into(),
    description: "Does something useful".into(),
    parameters: vec![
        ToolParameter {
            name: "input".into(),
            description: "The input value".into(),
            param_type: ParamType::String,
            required: true,
            default: None,
        },
    ],
    capabilities: vec![ToolCapability::ReadOnly],  // or WriteFile, etc.
    requires_approval: false,  // true for write/exec/delete/system/network
    apodeixis_constraint: None,  // or Some(mission_string)
    handler: Arc::new(|args| {
        let input = args.get("input").ok_or("Missing input")?;
        Ok(ToolResult {
            success: true,
            stdout: format!("Processed: {}", input),
            stderr: String::new(),
            exit_code: 0,
            audit_id: format!("my-tool-{}", now_secs()),
            approval_id: None,
            effects: vec![format!("my_tool:{}", input)],
        })
    }),
});
```

Keep handlers deterministic (no I/O outside args, no randomness, no unbounded loops). See `tool_system.rs` and the doc tool implementations for examples.

---

## MCP Bridge (`mg-mcp-bridge`)

For any MCP-capable client (Msty Studio, Antigravity, Claude, Gemini, etc.), the MCP bridge fronts the daemon's `ToolRegistry` over STDIO:

```bash
# Build and install
cargo build --release --bin mg-mcp-bridge
sudo cp target/x86_64-unknown-linux-musl/release/mg-mcp-bridge /usr/local/bin/

# Register with the client as a STDIO tool pointing at the binary
# (e.g. Msty's Toolbox, or `agy mcp add`)
```

Architecture: `MCP client ──STDIO(MCP JSON-RPC)──> mg-mcp-bridge ──AF_UNIX(token)──> daemon`

- Advertises all 31 tools with JSON schemas
- Write/exec/delete/network calls return MCP `remotePending: true`
- Approval stays human-owned — no MCP client can auto-approve its own mutations
- No third-party code bundled; uses the open MCP protocol as a plain client

---

## Files

- `trust_terminal/src/terminal/smart_terminal/tool_system.rs` — ToolRegistry core, missions, audit; the 53 tools are defined there, in `expanded_tools.rs` and in `action_tools.rs`
- `miniguard/src/bin/mg_trust_tool.rs` — CLI access to the tool system via daemon socket
- `miniguard/src/bin/mg_mcp_bridge.rs` — MCP bridge for any MCP-capable client
- `miniguard/src/approval_prompt.rs` + `scripts/mg-approval-prompt.sh` — desktop Review pop-up
- `miniguard-status` (`--approvals`, page `t`) — approval screen for daemon tool calls and unregistered tools
