# 🛡️ TRust Smart Terminal — Complete Command Reference Manual

> **Status (from the code, 2026-11-20).** This manual documents the command catalog
> inherited from the Jayce SDK's TRust Terminal, which registers 226 commands there. This
> build's catalog has **144 names; 42 are catalogued but not implemented here**. The rest
> execute natively (including the SDK port of November 2026: `ada`, `nlmg`, `pattern`,
> `curiosity`, `sys-*`, `telemetry`, `timer`, `note`, `todo`, `focus`, `scaffold`, `build`,
> `check`), are ordinary host programs (`ls`, `cat`, `git` and similar, which work when
> installed), or are hyphenated forms of `robot` / `drone` / `swarm` / `vehicle`
> subcommands (write them with a space: `robot move`). In the terminal, `commands` lists
> the catalog with the unavailable ones marked `[not available in this build]`, and running
> one prints a clear message (exit 127) instead of `spawn error`. Rows below carry their
> status inline.

*Jayce Microkernel, IronPilot Robotics & MiniGuardian Security Substrate v0.9.1-beta*

---


## New in beta-38

Typed by a person in `trust_terminal` (they never run for AI agents or scripts):

| Command | What it does |
| :--- | :--- |
| `history [n]`, `history search <text>`, `history clear` | Your earlier commands (kept between sessions). |
| `alias <name> = <command>`, `alias`, `unalias <name>` | Short names for commands. An alias can never replace an existing command. |
| `write <file> <text>`, `append <file> <text>` | Write or add a line to a file, with your own permissions. Symlinks are refused. |
| `edit <file>` | Opens the file in your editor (`$VISUAL`, `$EDITOR`, else nano or vi). |
| `playbook record <name>` … `playbook stop`, `playbook list`, `show <name>`, `run <name>`, `delete <name>` | Record a series of commands and replay it; each step asks before it runs. |
| `sec` | Security status on one screen (judge, audit chain, seal, campaigns). Needs `sudo`. |
| `verify` | Checks the installed MiniGuardian programs against the seal. Needs `sudo`. |
| `approve` | Lists what waits for your approval. It never approves — decide in the dashboard (`t`) or with `sudo mg-cli session approve`. |
| `suggest` | The next step for your last failure: the last one `why` explained and the last `build`/`check`/`test` failure. |

Names that were a second spelling of an existing command now say which one to use:
`explain` → `help`, `diag` → `diagnose`, `fix` → `fixes`, `watchdog` / `vital` / `cluster` / `universe` →
`kernel …`, `metrics` → `telemetry`, `project` / `inspect` → `workspace`, `trust-status` → `sudo mg-explain`,
`cognitive` → `ada` / `curiosity`, `bubble` → `illusion`, `audit` → `forensic` / `report`, `trace` → `why`.

## AI agents in the terminal

Governed AI agents can send terminal lines too, through the `terminal` tool, once you
switch it on (`sudo mg-op agent-terminal on <agent>` or `sudo mg-cli --agent-terminal …`).
Read-only lines run, changes wait for your approval on the dashboard (`t`), and `sudo`
and the person-only commands (`twrite`, `append`, `edit`, `undo`, `alias`, `history`,
`playbook`, `approve`) are refused. See `GOVERNED_TOOLS_REFERENCE.md`, "Agent terminal".

## 📌 Table of Contents
1. [MiniGuardian Local Security & Forensics](#1-miniguardian-local-security--forensics)
2. [Microkernel & Engine Commands](#2-microkernel--engine-commands)
3. [Autonomous Robotics & Motion Control](#3-autonomous-robotics--motion-control)
4. [Aerial Drone Fleet Management](#4-aerial-drone-fleet-management)
5. [Autonomous Vehicles & Ground Fleets](#5-autonomous-vehicles--ground-fleets)
6. [Swarm & Fleet Coordination](#6-swarm--fleet-coordination)
7. [Hardware Bridges & Signal Processing](#7-hardware-bridges--signal-processing)
8. [Cognitive & ADA Commands](#8-cognitive--ada-commands)
9. [Security, Deception & Isolation](#9-security-deception--isolation)
10. [Orchestration & Parallel Universes](#10-orchestration--parallel-universes)
11. [Development, Build & Multi-Language Tools](#11-development-build--multi-language-tools)
12. [Filesystem & Navigation Commands](#12-filesystem--navigation-commands)
13. [Diagnostics, System & Telemetry](#13-diagnostics-system--telemetry)
14. [Productivity & Utility Commands](#14-productivity--utility-commands)

---

## 1. MiniGuardian Local Security & Forensics

These commands run locally inside `trust_terminal` and directly interface with the sealed `miniguard` daemon over `/run/jayce-operator/miniguard.sock`.

| Command | Usage | Description |
| :--- | :--- | :--- |
| **`forensic`** | `forensic [today\|yesterday\|YYYY-MM-DD] [origin agent\|covert\|content\|system]` | Incident review from the daemon's audit chain: chain integrity, enforcement counters, and the newest audit entries with who started each one — **agent request** (an AI asked through a governed tool), **covert action** (caught without the AI asking), **external content** (quarantined input), **system** (the daemon's own host detectors). Day and origin filter the entries. Needs the daemon, so run the terminal with `sudo`; without it the command says nothing was checked. |
| **`forensics`** | `forensics` | Alias for `forensic`. |
| **`report`** | `report` | Alias for `forensic`. |
| **`forensic --json`** | `forensic --json` or `forensic raw` | Dumps the full, unformatted raw JSON daemon evidence payload. |
| **`logs`** | `logs` or `log` | Displays the sealed in-memory log ring from the MiniGuardian daemon. |
| **`diagnose`** | `diagnose [path]` | Runs all static security analyzers (**Bloodhound + Plumber + Linter**) on a target codebase. |
| **`sniff`** | `sniff [path]` | Alias for `diagnose`. |
| **`bloodhound`** | `bloodhound [path]` | Runs cross-file dependency graph security and taint analysis. |
| **`plumber`** | `plumber [path]` | Scans directory for auto-fixable code and configuration issues. |
| **`linter`** | `linter <file\|code> [lang]` | Multi-language linter for Rust, C, Go, Python, Bash, and JS. |
| **`codesniffer`** | `codesniffer [file]` | Alias for `linter`. |

### 1a. MiniGuardian operator commands (beta-37)

These are host programs installed with MiniGuardian (`/usr/local/bin`; a sealed source install gets them from `scripts/seal.sh`). They run from any shell, including inside TRust. Most need `sudo`.

| Command | Usage | Description |
| :--- | :--- | :--- |
| **`mg-explain`** | `sudo mg-explain [30m\|2h\|90s\|<unix time>] [--until=T] [--dig]` | One readable digest of what MiniGuardian decided and why. Starts with **at a glance**: what holds the current state (judge latch, quiet ticks, a remembered pattern) and one OK/FAIL line per part (judge, containment, eBPF pins, audit chain, ransomware vault, fleet, pentest window, held kills). Repeated entries are collapsed (`×30 since 09:07`); known harmless warnings carry a `why:` note; removal plans for confirmed rooted malware are listed with their steps. Right after a restart it says the daemon is still starting. |
| **`mg-op`** | `sudo mg-op <command>` | Sends one operator command to the daemon, e.g. `ransomware list`, `ransomware resume <pid>`, `immunity list`, `download pending`, `campaign list`, `campaign explain <id>`, `campaign release <id>`, `campaign antibodies`, `fleet:glance`, `fleet:accept <node> build=<b>` or `key=<k>`. |
| **`mg-fleet`** | `sudo mg-fleet init` · `add <name>` · `join <bundle.tar>` · `peer add\|remove <ip>` · `status` | Puts your machines in one fleet: one fleet certificate authority (its key stays on the first machine), a certificate per machine, a shared token, enrollment bundles. Enrolled machines find each other on the local network by themselves. Settings live in `/etc/miniguard-fleet/`, outside the sealed config. Restart MiniGuardian after a change. A bundle holds a private key: copy it, join, then `shred -u` every copy. |
| **`mg-op fleet:glance`** | `sudo mg-op fleet:glance` | Every fleet peer's latest **signed** status (brain state, judge, containment, held kills, top near-misses), its verdict (healthy / unconfirmed / suspected — suspected needs two machines to agree) and the evidence. Peers observe and report; none acts on another machine. |
| **`mg-pentest`** | `sudo mg-pentest open --target <ip\|cidr> [--api <host>] (--container <name> \| -- <cmd>) [--for 2h]` · `status` · `close` | Licensed developer feature: a time-limited window in which the named tools may attack the named targets from this machine; they can reach only those targets (plus the AI model's API) and every other protection still applies to them. Needs a licence signed for this machine and your approval on a red pop-up (type `PENTEST`). Says READY only once the network lock is in place. |
| **`mg-map`** | `mg-map index\|overview\|where <name>\|callers <name>\|impact <name>\|vars <fn>\|changes\|failures\|ai-edits\|list\|clear [--all]` `[--dir <path>] [--json] [--tests]` | Developer tool (not in the beta package yet; on a dev machine `seal.sh` installs it once built with `cd code_map && cargo build --release`): maps a project's own code (Python, JavaScript, Rust) — where things are defined, who calls what, what depends on a function, a function's variables, what changed since `index`, where `mg-why` failures happened, and which files an AI session last wrote. Reads, never runs; libraries stay named boxes. `--json` for AI agents. `sudo mg-map ai-edits clear [--all]` erases the AI-edit trail. |
| **`mg-why`** | `mg-why -- <command…>` | Runs a program and, if it fails, says where in your own code it broke, what caused it and which processes were involved (any language with a language file). |

---

## 2. Microkernel & Engine Commands

Direct control and telemetry interfaces into the Jayce Microkernel Substrate.

| Command | Usage | Description |
| :--- | :--- | :--- |
| **`kernel status`** | `kernel status` | Displays live microkernel ticks, thread health, and active engine states. |
| **`kernel truth`** | `kernel truth` | Inspects the HMAC-signed truth chain and cryptographic entry verifications. |
| **`kernel vitals`** | `kernel vitals` | CPU, memory, load average, and process jitter (p50/p95/p99) metrics. |
| **`kernel burnpit`** | `kernel burnpit` | Inspects disposed Void Pit artifacts and permanent isolations. |
| **`kernel cluster`** | `kernel cluster` | Compute cluster nodes, home network leverage, and offload task status. |
| **`kernel doorman`** | `kernel doorman [args]` | Doorman capability token verification and authorization checks. **[not available: no `kernel doorman` subcommand in this build]** |
| **`kernel illusion`** | `kernel illusion` | Inspects the Deception Stack status (`Hostile` vs `Calm`). |
| **`kernel shadow`** | `kernel shadow` | Inspects filesystem baseline constraints and shadow rollback posture. |
| **`kernel isd`** | `kernel isd` | Impossible State Detector (ISD) metrics and freeze counts. |
| **`kernel net`** | `kernel net` | eBPF network firewall status, blocked IPs, and active drops. |
| **`kernel net-block`**| `kernel net-block <IP>` | Manually block an IP address at the eBPF layer. |
| **`kernel net-unblock`**| `kernel net-unblock <IP>` | Unblock an IP address at the eBPF layer. |
| **`kernel net-inspect`**| `kernel net-inspect` | Inspect active socket connections and protocol anomalies. |
| **`kernel piggyback`**| `kernel piggyback` | Inspects background process leverage and thread scheduling. |
| **`kernel watchdog`** | `kernel watchdog` | Hardware watchdog timer and heartbeat health. |
| **`kernel spine`** | `kernel spine` | Microkernel spine timing dividers and fingerprint check (`0x2b1704c5`). |

---

## 3. Autonomous Robotics & Motion Control

Full IronPilot robotics engine commands for arms, rovers, bipeds, quads, and AMRs.

| Command | Usage | Description |
| :--- | :--- | :--- |
| **`robot list`** | `robot list` | Enumerate registered robotic units and active joint states. |
| **`robot status`** | `robot status <robot_id>` | Show battery, joint temperatures, end-effector state, and safety status. |
| **`robot move`** | `robot move <robot_id> <x> <y> <z>` | Dispatch a spatial motion vector with collision avoidance. |
| **`robot grasp`** | `robot grasp <robot_id> <force_n>` | Actuate end-effector gripper with closed-loop force feedback. |
| **`robot wait`** | `robot wait <robot_id> <ms>` | Insert micro-pause for sensor/camera synchronization. |
| **`robot mission`** | `robot mission <robot_id> <script>` | Execute a formal proof-checked, pedestrian-aware safety mission script. |
| **`robot estop`** | `robot estop <robot_id>` | Emergency stop — instantly latches hardware watchdog and freezes joints. |
| **`robot program`** | `robot program <robot_id> <prog_id>`| Attach and execute a registered Observatory OS robotics program. |

---

## 4. Aerial Drone Fleet Management

Command and monitor autonomous aerial drones and UAVs.

| Command | Usage | Description |
| :--- | :--- | :--- |
| **`drone list`** | `drone list` | Enumerate active aerial drones, flight modes, and battery telemetry. |
| **`drone status`** | `drone status <drone_id>` | Display altitude, pitch, roll, yaw, airspeed, and GPS/optical flow state. |
| **`drone arm`** | `drone arm <drone_id>` | Arm drone flight motors following pre-flight safety check. |
| **`drone disarm`** | `drone disarm <drone_id>` | Disarm flight motors (ground safety lock). |
| **`drone takeoff`**| `drone takeoff <drone_id> [alt_m]` | Command autonomous takeoff to specified target altitude. |
| **`drone land`** | `drone land <drone_id>` | Command precision autonomous landing sequence. |
| **`drone waypoint`**| `drone waypoint <id> <lat> <lon> <alt>`| Queue a navigation waypoint with geofence boundary validation. |
| **`drone rth`** | `drone rth <drone_id>` | Trigger Return-To-Home (RTH) failsafe mode. |

---

## 5. Autonomous Vehicles & Ground Fleets

Command and monitor autonomous ground vehicles (AGVs), rovers, and mobile platforms.

| Command | Usage | Description |
| :--- | :--- | :--- |
| **`vehicle list`** | `vehicle list` | Enumerate autonomous vehicles and active navigation tasks. |
| **`vehicle status`**| `vehicle status <vehicle_id>` | Show odometer, battery/fuel, speed, steering angle, and LIDAR state. |
| **`vehicle route`** | `vehicle route <id> <dest>` | Compute and execute deterministic optimal route across sector map. |
| **`vehicle speed`** | `vehicle speed <id> <max_mps>` | Set maximum speed limit and acceleration constraints. |
| **`vehicle mode`** | `vehicle mode <id> <mode>` | Toggle operating mode (`autonomous`, `manual`, `follow`, `convoy`). |
| **`vehicle teleop`**| `vehicle teleop <id>` | Launch low-latency teleoperation control pipeline. |

---

## 6. Swarm & Fleet Coordination

Coordinate multi-agent swarms, formations, and distributed edge compute.

| Command | Usage | Description |
| :--- | :--- | :--- |
| **`swarm list`** | `swarm list` | List active autonomous swarms and formation topologies. |
| **`swarm status`** | `swarm status <swarm_id>` | Display swarm unit count, centroid position, and dispersion index. |
| **`swarm formation`**| `swarm formation <id> <shape>`| Set swarm geometry (`grid`, `line`, `v-shape`, `orbit`, `ring`). |
| **`swarm sync`** | `swarm sync <swarm_id>` | Synchronize clock drift and spatial coordinates across swarm units. |
| **`swarm offload`**| `swarm offload <task_id>` | Distribute perception/compute workloads across local edge fleet nodes. |
| **`cluster drive`** | `cluster drive <policy>` | Set cluster drive policy (`RoboticsFleet`, `EdgeCompute`, `SwarmMesh`). **[not available in this build]** |

---

## 7. Hardware Bridges & Signal Processing

Interface with hardware fieldbuses (CAN, Serial, ROS2, EtherCAT, Modbus) and signal processing pipelines.

| Command | Usage | Description |
| :--- | :--- | :--- |
| **`bridge list`** | `bridge list` | Enumerate hardware bridge channels and bus baud rates. |
| **`bridge status`**| `bridge status <channel>` | Query packet throughput, frame drops, and bus error counters. |
| **`signal`** | `signal classify <stream>` | Classify raw sensor streams into normalized semantic events. |
| **`translator`** | `translator <audio\|sensor>` | Interpret audio, LIDAR, and sensor signals into deterministic semantics. **[not available in this build]** |
| **`translate`** | `translate <script\|stream>` | Decode scripts, runes, symbol systems, or binary protocols. **[not available in this build]** |

---

## 8. Cognitive & ADA Commands

Interface with ADA (Autonomous Deterministic Agent) and cognitive memory structures.

| Command | Usage | Description |
| :--- | :--- | :--- |
| **`ada`** | `ada <status\|query>` | Query and control ADA's cognitive state directly from TRust. |
| **`nlmg`** | `nlmg <inspect\|query>` | Manipulate the Natural Language Memory Graph (NLMG). |
| **`pattern`** | `pattern <list\|clear>` | Cognitive pattern memory inspection and management. |
| **`drive`** | `drive` | Drive vector control and internal goal alignment. **[not available in this build]** |
| **`curiosity`** | `curiosity` | Control the curiosity exploration engine. |
| **`hypersearch`** | `hypersearch <query>` | Execute semantic hypersearch across indexed codebases and docs. **[not available in this build]** |

---

## 9. Security, Deception & Isolation

| Command | Usage | Description |
| :--- | :--- | :--- |
| **`illusion`** | `illusion` | Control the Deception Stack and inspect intercepted MITRE probes. |
| **`chauffeur`** | `chauffeur` | Chauffeur inter-process message router control and isolation. **[not available in this build]** |
| **`shim`** | `shim` | Inspect ABI boundary isolation shims and capability denials. **[not available in this build]** |
| **`trust`** | `trust` | Boot Trust Engine posture and mode tuning. **[not available in this build]** |
| **`sec`** | `sec` | Inspect security posture, run self-tests, and tune trust modes. **[not available in this build]** |
| **`boot`** | `boot` | Scaffold and validate boot-safe release projects and Secure Boot flow. **[not available in this build]** |

---

## 10. Orchestration & Parallel Universes

| Command | Usage | Description |
| :--- | :--- | :--- |
| **`map`** | `map` | Launches the graphical **Cosmic Observatory** GUI (SDK). `miniguard --map` is also stubbed in this beta. **[not available in this build]** |
| **`pulse`** | `pulse` | Launches the Jayce Pulse Deck telemetry interface. **[not available in this build]** |
| **`cbpu`** | `cbpu` | Runs Constitutionally-Bound Parallel Universe exploration. **[not available in this build]** |
| **`universe`** | `universe` | Manages universe branches, drift detection, and repair advice. **[not available in this build]** |
| **`observatory`**| `observatory` | Manages Observatory OS panels, themes, and extensions. **[not available in this build]** |
| **`autorun`** | `autorun` | Self-healing, auto-compiling, and auto-patching build loop. **[not available in this build]** |

---

## 11. Development, Build & Multi-Language Tools

| Command | Usage | Description |
| :--- | :--- | :--- |
| **`lang`** | `lang <run\|build\|test> [file]`| Language-aware runner for 14 languages (Rust, C, C++, Go, Python, Bash, JS, TS, etc.). |
| **`jvc`** | `jvc <pack\|unpack> <file>` | Deterministic JVC binary compressor and decompressor tool. |
| **`code`** | `code <prompt>` | Code generation pipeline. |
| **`patch`** | `patch` | Automated code patch pipeline control. |
| **`scaffold`** | `scaffold <template>` | Scaffolds new projects with microkernel-safe templates. |
| **`build`** | `build` | Runs `cargo build` in the current workspace and summarises any fixes it suggests. |
| **`check`** | `check` | Runs `cargo check` in the current workspace and summarises any fixes it suggests. |
| **`test`** | `test` | Runs `cargo test` in the current workspace. |

---

## 12. Filesystem & Navigation Commands

| Command | Usage | Description |
| :--- | :--- | :--- |
| **`ls`** | `ls [path]` | List directory contents with file metadata. |
| **`cd`** | `cd <path>` | Change working directory. |
| **`pwd`** | `pwd` | Print working directory. |
| **`cat`** | `cat <file>` | Display file contents. |
| **`mkdir`** | `mkdir <dir>` | Create a directory. |
| **`rm`** | `rm <path>` | Delete file or directory (`--force` required for dirs). |
| **`cp`** | `cp <src> <dst>` | Copy file. |
| **`mv`** | `mv <src> <dst>` | Move or rename file. |
| **`stat`** | `stat <path>` | Display path file metadata and permissions. |
| **`touch`** | `touch <file>` | Create an empty file or update timestamp. |
| **`find`** | `find <pattern>` | Find files matching a pattern. |
| **`grep`** | `grep <pattern> [file]`| Search file contents for a pattern. |
| **`write`** | `write <file> <text>` | Overwrite text to a file. |
| **`append`** | `append <file> <text>` | Append text to a file. **[not available in this build]** |
| **`tree`** | `tree [path]` | Show directory tree structure. |
| **`head`** | `head <file>` | Show first lines of a file. |
| **`tail`** | `tail <file>` | Show last lines of a file. |
| **`diff`** | `diff <file1> <file2>` | Show line differences between two files. |

---

## 13. Diagnostics, System & Telemetry

| Command | Usage | Description |
| :--- | :--- | :--- |
| **`sys-info`** | `sys-info` | Display TRust version, substrate release, and host OS metadata. |
| **`sys-mem`** | `sys-mem` | Detailed memory utilization breakdown. |
| **`sys-cpu`** | `sys-cpu` | CPU model, topology, and core load distribution. |
| **`peace`** | `peace` | Run Peace Audit engine self-test. **[not available in this build]** |
| **`watchdog`** | `watchdog` | Query watchdog safety timers. **[not available in this build]** |
| **`telemetry`** | `telemetry` | Display telemetry subsystem metrics. |

---

## 14. Productivity & Utility Commands

| Command | Usage | Description |
| :--- | :--- | :--- |
| **`help`** | `help [command]` | List commands or show detailed help for a specific command. |
| **`ask`** | `ask <question>` | Ask the terminal an advisory question. **[not available in this build]** |
| **`history`** | `history` | Display interactive shell command history. **[not available in this build]** |
| **`alias`** | `alias [name=cmd]` | Define or list shell command aliases. **[not available in this build]** |
| **`timer`** | `timer <secs>` | Set a session or kernel timer. |
| **`note`** | `note <text>` | Add a developer session note. |
| **`todo`** | `todo` | View and manage your workspace todo list. |
| **`focus`** | `focus` | Track focus and active developer workflow time. |

---

*(Manual generated for MiniGuardian / IronPilot Robotics & TRust Smart Terminal)*
