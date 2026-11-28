# MiniGuardian User Guide — 0.9.1-beta-40

*How to protect your computer and your projects, in plain words.*

---

## 1. What you are installing

**MiniGuardian** is a security guard that lives on your Linux computer. It runs
all the time in the background and does three jobs:

1. **Protects your computer** from attacks: ransomware, rootkits, bad
   downloads, programs that try to start themselves after a reboot, network
   attacks.
2. **Keeps AI coding tools in a box.** When you run an AI tool (Claude Code,
   opencode and others) through MiniGuardian, it can only work inside your
   project folder. Anything that would change your system waits for **you** to
   say yes.
3. **Protects itself,** so an attacker can't quietly switch it off.

It is built on the **Jayce kernel**, a small, predictable engine that checks the
system 1,000 times a second. The same input always gives the same decision, and
no AI model ever makes a security decision. You don't need to do anything with
the kernel. It runs inside MiniGuardian, and you can watch it on the dashboard
(section 4, page `k`).

 MiniGuardian makes attacks much
harder and keeps AI tools contained. It cannot fully stop an attacker who
already has root (full admin) on the machine.

### The four moods

MiniGuardian always shows how it rates your computer:

| Mood | Colour | What it means |
|---|---|---|
| **CALM** | green | All normal. |
| **SUSPICIOUS** | yellow | Something unusual. It is watching more closely. |
| **HOSTILE** | red | An attack is likely. It is blocking more. |
| **PARANOID / QUARANTINED** | magenta | It is locking down hard. |

---

## 2. Install (5 minutes)

1. Go to the **Releases** page and copy the install block for your system
   (Ubuntu/Pop!_OS/Debian, or Fedora/RHEL). It downloads the package, checks the
   signature, and installs only if the check passes.
2. `gpg --verify` must say **Good signature from "Jayce Automata Research"**.
   If it says BAD, stop.
3. Tell MiniGuardian what the computer is for:

   ```bash
   sudo mg-setup
   ```

   Pick **workstation** (or server, drone, vehicle). It also asks which folders
   to guard against ransomware, such as Documents and Desktop. Until you do this,
   the dashboard says "profile not chosen".

That's it. MiniGuardian is now running and **sealed**: its own files are locked
so nothing can change them.

---

## 3. Your four everyday tools

| Tool | Command | What it's for |
|---|---|---|
| **Dashboard** | `sudo miniguard-status` | See what's happening and approve requests. |
| **TRust terminal** | `trust_terminal` (or `sudo trust_terminal`) | Your normal terminal, with safety checks and helpers. |
| **Governed AI** | `sudo mg-cli claude` | Run an AI coding tool inside the box. |
| **Explain** | `sudo mg-explain` | "What did MiniGuardian do, and why?" |

---

## 4. The dashboard (TUI)

Open it with:

```bash
sudo miniguard-status
```

It updates itself every second. Press a letter to switch pages:

| Key | Page | What you see |
|---|---|---|
| (start) | **Main** | Mood, threats, network, audit trail. |
| `a` | **AI Safety** | Which AI tools are running and whether they're governed. |
| `g` | **Governance** | Governed tools, plugins, and the `v` self-test. |
| `e` | **AI behaviour** | Each AI's record and privilege level. |
| `t` | **Approvals** | Everything waiting for your yes or no. |
| `k` | **Kernel** | The Jayce kernel engines, live. |
| `f` | **Fleet** | Your other machines, if you set up a fleet. |
| `q` | quit | |

### The main page, top to bottom

- **The header** shows the mood (CALM…), how long it's been running, and the
  lifetime counts: detected, kills, blocks, restores. The installed version is
  in the corner.
- **Seal line:** green means fully locked. `LK=` is kernel lockdown, `SB=` is
  Secure Boot, `TPM=` is the security chip.
- **Active Threats:** only real problems show here. Things it checked and found
  normal are counted in the title (`✓ N checked, normal`) and kept out of your
  way.
- **Audit Trail:** every decision. `ALLOW` is green, `BLOCK` is red, and
  `ESCALATE` (asked a human) is yellow.
- `←` / `→` pick a panel, `↑` / `↓` scroll it.

### Approving things (page `t`)

When an AI tool or a plugin wants to do something that changes your system,
you get a **pop-up**. Click it and the dashboard opens on the approvals page,
or press `t` yourself.

Each request has a colour that tells you how careful to be:

- **Green:** fine, an ordinary edit or a read-only action.
- **Yellow:** look first: a command, a network connection, a download.
- **Red, blinking, with ⚠:** dangerous: deleting folders, touching your
  passwords or keys, hidden code, something that would run again after a
  reboot. The reason is written under it in plain words.

| Key | Does |
|---|---|
| `↑` / `↓` | pick a request |
| `Enter` | **approve** |
| `x` | **reject** |
| `o` | open a group of similar requests |

**Red items can't be approved by reflex.** You must **type the item's name** and
press Enter. "Approve all", timed windows and rules never approve a red item.

### AI behaviour (page `e`)

Every AI tool earns or loses trust, like a points system:

- Levels go **Normal → Restricted → Minor → Major → Severe → Solitary**.
- Breaking a rule drops it down a level. **Solitary** means it can't start at
  all.
- Good behaviour slowly earns levels back.
- To raise an AI one level by hand: select it, press `b`, then `b` again to
  confirm.

`socket-client` in this list is **not an AI**. It is the name for tool calls
that come in over MiniGuardian's own command connection.

### The kernel page (`k`)

A read-only window into the Jayce kernel. Three of its engines are easy to
explain in a video:

- **Impossible State Detector:** spots things that can't legitimately happen.
- **Predictive Execution Horizon:** sees trouble coming a few steps ahead.
- **Self-Healing Causality Mesh:** notices when cause and effect don't line up.

**Proof** tells you how much to trust the numbers. `judge-graded` means an
independent copy of the engines, running in its own small virtual machine,
agrees with every decision. So even someone with root can't simply change
what MiniGuardian decides.

---

## 5. The TRust terminal

```bash
trust_terminal          # everyday use
sudo trust_terminal     # needed for the security commands (sec, verify, forensic)
```

It works **like your normal terminal**. `cd`, `&&`, pipes, `nano`, `top`,
`python3`, `sudo` password prompts and your `~/.bashrc` aliases all work. The
difference is that every line is checked first for attacks hidden in commands,
such as prompt injection.

### Everything it can do

Type `help` to see this list in the terminal, and `help <command>` to read
about one command. "(sudo)" means: start the terminal with `sudo
trust_terminal` for this one.

**Basics**

| Type | It does |
|---|---|
| `help` · `commands` | Every command you can use · the full catalogue (unfinished ones marked). |
| `status` | The terminal's own status. |
| `cd <folder>` · `pwd` | Change folder · show where you are. |
| any program | `ls`, `cat`, `grep`, `git`, `nano`, `top`, `python3`… run as normal, with pipes, `&&`, `$()` and `&`. |
| `quit` · `exit` | Leave. |

**Your comforts** (only when you're typing, never for an AI)

| Type | It does |
|---|---|
| `history` · `history search <word>` | Your past commands, kept between sessions. |
| `alias ll = ls -la` · `unalias ll` | Your own short names. They can't replace a real command. |
| `write <file> <text>` · `append <file> <text>` | Write or add a line to a file. |
| `edit <file>` | Open a file in your editor. |
| `playbook record <name>` … `playbook stop` · `playbook run <name>` | Record steps once, replay them later. It asks before each step. |

**When something breaks**

| Type | It does |
|---|---|
| `why -- <command>` · `why last` | Runs it, and if it fails, says where and why in plain words. |
| `suggest` | The next step to fix your last failure. |
| `err <message>` | Paste an error message and get it explained. |
| `fixes` · `fixes show <id>` | Fixes it remembered from earlier failures. |
| `fixes repeats` · `fixes timings` | Problems that keep coming back · slowest parts of your build. |
| `fixes disk` · `fixes disk clean` | Space used by build folders. Clean asks first. |

**Coding** (Rust projects get the most help)

| Type | It does |
|---|---|
| `build` · `check` | Build your project. On a failure you get a summary of the fix. |
| `test` | Runs only the tests for what you changed since the last pass (`test --all` for everything). |
| `scaffold project <name>` · `scaffold module <name>` | Start a new project or file. |
| `dep` · `dep tree` · `dep add <crate>` · `dep audit` | Your dependencies: list, tree, add, check for known problems. |
| `workspace` | Project parts and uncommitted changes. |
| `diagnose [folder]` | Full code check: `bloodhound` (links between files), `plumber` (fixable issues) and `linter`. |
| `linter <file>` · `code lint <file>` | Check one file. Works with Rust, C, Go, Python, Bash and JS. |
| `debug <file.rs>` · `smells <folder>` · `trace <name>` | Quick look at one file · messy code patterns · where a name is defined and used. |
| `@python print(2+3)` | Run a snippet in any installed language. `@rust` … `@end` for several lines. |
| `langs` | Which languages are installed. |
| `plugin new <name> --lang python` | Start a MiniGuardian plugin (also `plugin test`, `install`, `run`, `list`). |
| `doc read <file>` · `doc search <word>` | Read Markdown or text files. |
| `search <name>` | Find files here. |

**Organise your day** (saved in your own folder)

| Type | It does |
|---|---|
| `notes add <text>` · `notes search <word>` | Quick notes. |
| `todo add <text>` · `todo done <n>` | A to-do list. |
| `timer start` · `timer stop` · `timer report` | Time tracking. |
| `focus set <task>` | What you're working on now. |
| `session save` · `session restore` | Save and bring back your terminal setup. |

**Internet** (as you; refused while MiniGuardian is HOSTILE or PARANOID)

| Type | It does |
|---|---|
| `web fetch <url>` · `web search <words>` | Read a web page as text · search the web. |
| `web history` | Sites you visited from here. Needs your password. |
| `weather [city]` | The weather. |
| `network` | Your network cards, routes and listening programs. |

**MiniGuardian and security** (sudo)

| Type | It does |
|---|---|
| `sec` | Security status on one screen. |
| `verify` | Checks MiniGuardian's own programs haven't been changed. |
| `approve` | Lists what is waiting for you. It never approves anything itself: decide in the dashboard. |
| `forensic` · `forensic yesterday` | What happened and who started it: you, an AI, or the system. |
| `logs` | MiniGuardian's sealed log. |
| `illusion` · `shroud` · `guardian` | The deception layer and AI-governance counts. |
| `ada` · `pattern` | MiniGuardian's threat brain and the attack patterns it learned. |

**Your computer and the kernel**

| Type | It does |
|---|---|
| `sys-info` · `sys-cpu` · `sys-mem` · `monitor` | System, CPU, memory, live snapshots. |
| `telemetry` · `engine` · `memory` | MiniGuardian's load and the kernel engines, live (sudo). |
| `kernel` · `kernel vitals` · `kernel isd` | The Jayce kernel's status and engines. |

**Simulated devices** (practice and demos, nothing real is moved):
`robot`, `drone`, `vehicle`, `swarm`, `bridge`, `signal`, `home`.

Commands that change files or settings work **only when a person is typing**,
never for an AI.

**Tip:** if it acts like an old version, run `type -a trust_terminal`. An old
copy in `~/.local/bin` may be first on your PATH.

---

## 6. Protecting your projects from AI tools

Run your AI tool **through** MiniGuardian:

```bash
cd ~/Projects/my-app
sudo mg-cli claude          # or: sudo mg-cli opencode
```

What happens:

- The AI can read and write **inside your project folder**. Anything outside it
  is blocked.
- No internet by default, apart from what the tool needs to reach its own AI
  service.
- Commands, deletes and network calls **wait for your approval** (pop-up or the
  `t` page). Red ones need you to type the name.
- Before it starts, its dependencies are checked against known-good
  fingerprints, so a tampered package can't sneak in.
- Every file it changes is recorded somewhere **the AI can't erase**.

**If an AI tool was started without MiniGuardian,** the dashboard notices.
On page `g` you can select it and press `m` to restart it inside the box.

---

## 7. Protecting your computer: what's automatic

You don't have to do anything for these. They're on all the time:

- **Ransomware:** a program rewriting many of your files at once is frozen
  immediately. If the files still look normal (an editor, git, a build), it is
  let go automatically. If they turned into scrambled data, it stays frozen and
  your files are restored from the copies taken just before each write.
- **Attack memory:** an attack it stopped once is refused at its **first step**
  next time, even under a new name or after a reboot.
- **Downloads:** downloaded programs and archives are checked. You're asked
  before a risky one can run.
- **Rootkits:** confirmed rooted malware is frozen and blocked from running
  again. `sudo mg-explain` gives you the steps to remove it.
- **Programs that sneak into startup** (cron, services, timers) are caught.
- **Network attacks,** IPv4 and IPv6, are remembered and blocked. Floods are
  slowed down.
- **System files:** tampered critical files are put back automatically.

It's light: about **0.7 seconds of CPU per idle minute** on a desktop.

### Codie, your watcher

When something important happens, **Codie**, MiniGuardian's pixel-art
watcher, pops up on your desktop and tells you in one line. You don't have to
watch the dashboard.

The colour of her frame and glow says how serious it is:

| Colour | Means | Examples |
|---|---|---|
| **Red** | Something dangerous is happening now | possible attack, ransomware frozen, hidden program found, network flood, someone keeps trying to break in |
| **Purple** | An AI tried something it isn't allowed to do | AI containment |
| **Yellow** | Look when you can | something looks unusual, a safety check stopped answering, something dangerous is waiting for your answer |
| **Green** | All clear | things are back to normal after a red or purple alert |

Her buttons (keys in brackets):

- **Why?** (Enter): asks for your password in the system's own password
  window, then explains what happened, using MiniGuardian's own tools.
  Before the password she only says *that* something happened.
- **Dashboard** (D): opens the dashboard in a terminal (straight to the
  approvals page when something is waiting for you).
- **Dismiss** (Esc): hides her until the next alert of that kind.

Red and purple stay until you dismiss them. Yellow and green leave by
themselves after a minute. She shows up at most once per kind of alert every
10 minutes; repeats only raise her counter ("3 times since 14:02").

To mute the yellow alerts: `mg-codie quiet yellow` (undo: `mg-codie loud`).
Red and purple alerts can't be muted.

**Codie never asks for your password herself.** Only the system's password
window does. If a window that looks like Codie asks you to type a password,
it isn't her.

---

## 8. Checking and explaining

| You want to know… | Run |
|---|---|
| What MiniGuardian decided and why | `sudo mg-explain` |
| The same, for the last 30 minutes | `sudo mg-explain 30m` |
| Why a program failed (any language, or Linux itself) | `mg-why -- <command>` |
| …including what the kernel's log says | `sudo mg-why -- <command>` |
| Whether my projects and packages have known holes | `sudo mg-supply host-scan` |

`mg-explain` starts with **"at a glance"**: one OK/FAIL line per part. Read that
first.

`mg-supply host-scan` checks your projects, tools and system packages against
public advisory lists. It writes a local report with a fix for each finding and
**never sends anything anywhere**.

---

## 9. Common situations

| It happens | Do this |
|---|---|
| A pop-up appeared and I missed it | Open the dashboard, press `t`. It's still waiting. |
| A new webcam or headset does nothing | `sudo mg-why -- modprobe uvcvideo` (webcams). If the kernel refused the driver, **reboot** and it loads. |
| My editor or build got frozen | It's usually let go by itself within seconds. If not, check `t` or run `sudo mg-explain`. |
| The mood is stuck on SUSPICIOUS | `sudo mg-explain` says what is holding it. |
| An AI tool won't start | It may be in **Solitary**. Check page `e`, and press `b` twice to raise it one level. |

---

## 10. More machines (optional)

With two or more computers, they can watch each other:

```bash
sudo mg-fleet init           # on the first machine
sudo mg-fleet add laptop     # makes a join file for another machine
sudo mg-fleet join <file>    # on that machine
```

Each machine sends a signed heartbeat every minute. One that goes silent or
changes is flagged only when **two others agree**. No machine ever acts on
another. Allow TCP 19877 and UDP 19878 between them, and look at page `f`.

---

## 11. Uninstall

```bash
sudo apt purge miniguard                                     # Ubuntu / Pop!_OS / Debian
sudo dnf remove miniguard && sudo rm -rf /var/lib/jayce/miniguard   # Fedora / RHEL
```

Removal unlocks MiniGuardian's files first, then undoes the changes it made.
Kernel lockdown stays on until your next reboot, because Linux can't lower it
while running.

---

## Suggested video running order

1. **What it is** (section 1): the three jobs and the four moods. 1 min.
2. **Install + `sudo mg-setup`**: show the Good signature line. 2 min.
3. **Dashboard tour**: main page, then `a`, `g`, `e`, `t`, `k`. 4 min.
4. **Governed AI**: `sudo mg-cli claude` in a test project, ask it to delete
   something outside the folder, show the block, then approve a normal edit on
   `t` and show a red item that needs the name typed. 4 min.
5. **TRust terminal**: run a failing command, then `why` and `suggest`, then
   `sudo trust_terminal` and `sec`. 3 min.
6. **Explain**: `sudo mg-explain` and its "at a glance" section. 1 min.
7. **Limits + where the docs are.** 30 s.

*Don't show on camera:* your fleet join files (they hold a private key), your
licence files, or the full `mg-explain` output if it lists your folder paths.
