# Universes — contained experiment environments

A universe is a copy of your Linux system you can break freely: you are root
inside, you can install packages and edit `/etc`, and nothing reaches your
real files. Create and use them from the TRust terminal (each command runs
`sudo mg-universe …`, so sudo asks for your password first).

| Command | What it does |
|---|---|
| `universe new <name> [--net proxy\|off\|open\|lab]` | make one (limits: `--cpu 2 --mem 4G --pids 512 --disk 20G`) |
| `universe enter <name>` | a root shell inside; `exit` leaves it running |
| `universe` / `universe list` | every universe, running or stopped |
| `universe fork <name> [new]` | a copy that goes its own way from here |
| `universe net <name> <mode>` | change the network (stop it first) |
| `universe put <name> <file>` / `get <name> <file>` | copy in / out through `/exchange`; `get` lands in `~/Downloads/universe-<name>/` |
| `universe stop <name>` / `stop-all` / `delete <name>` | stop keeps the files; delete asks you to type the name |

**Network modes.** `proxy` (default): only through MiniGuardian's proxy, each
new host asks you first. `off`: none. `open`: any host through the proxy, still
logged. `lab`: a cable to this machine (no route out) plus the asking proxy — a
contained attacker box to pentest your own machine; MiniGuardian sees the
cable as outside traffic. The proxy lets an AI agent inside reach its model
(each host asks you) and never connects to this machine itself.

**Pentest with an AI agent.** Make the universe in `proxy` mode and install
the tools and the agent inside (`apt`, `npm` — apt's plain `http://` mirrors
work through the proxy too: each mirror asks you once, and `mgx` lists every
file fetched), then `universe stop <n>`,
`universe net <n> lab` and `universe enter <n>`. Copy the API key in with
`universe put`, approve the model's host once when it asks, and attack
`10.200.N.1` (printed when you enter a lab universe). Keep `[campaign] mode = "shadow"`
during the test so your own attacker is reported, not void-pitted or learned
from. Tools that ignore `HTTPS_PROXY` cannot reach their model.

**What a universe never sees:** your home folder, `/root`, MiniGuardian's
state and keys, other mounted disks, password hashes (its `/etc/shadow` has
every password locked), SSH host keys. Inside, mounting filesystems and
creating new namespaces are refused.

**Dashboard.** The header shows `Universes: N running` (amber). Key `u` lists
them with their memory, processes and disk against their limits; `s` stops the
selected one (y/n), `S` stops all (type `stop all`).

**Off unless you call it up.** Nothing about universes runs at boot. The first
`universe …` command starts the universe service; once no universe is running
and nothing has asked for 5 minutes, it stops by itself. While universes run,
they have their own service (`miniguard-universes`), so a seal or a daemon
restart leaves them running. After a reboot they are stopped; `universe enter`
starts one again.

**The limit to know.** A universe shares this machine's Linux kernel. It
contains programs and mistakes, not kernel exploits — for real malware that
attacks the kernel, use a virtual machine.
