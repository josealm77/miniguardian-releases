# Web protection

MiniGuardian protects web browsing at three layers. None of them decrypts
your traffic.

1. **Machine-wide threat feeds.** Every app is covered, not only the browser.
2. **Download scanning.** Files are checked when they land on disk.
3. **Browser Guard.** An extension for Firefox and for Chrome, Chromium and
   Brave. It also comes with browser hardening policies and an optional
   boxed launcher.

Every decision is a fixed rule over data, with no AI model involved. Normal
use keeps working:

- saved passwords and autofill work as before;
- Google, Microsoft and Apple sign-in work as before;
- crypto wallet extensions work as before.

## What each test in a web security check meets

| Threat | What stops it |
|---|---|
| Known malware sites, botnet control servers | Daily feeds: HaGeZi Threat Intelligence Feeds (mini, about 150 000 domains) and abuse.ch Feodo Tracker. A lookup of a listed domain blocks the addresses it returns for 10 minutes, for every app. Feodo botnet IPs are blocked for as long as they are listed. Browser Guard also refuses the site before connecting. |
| Anonymizers (Tor, web proxies) | The Tor exit-node list is blocked machine-wide. The HaGeZi DoH/VPN/Tor/Proxy bypass list, plus a built-in list of well-known web proxies (anonfox, hide.me, kproxy, croxyproxy, …), is blocked in the browser only (machine-wide it would break VPN apps). |
| Adult sites (optional, off by default) | `sudo mg-op browser-policies adult on` adds the HaGeZi NSFW list to Browser Guard. Browser only; off again with `adult off`. |
| Embargoed countries | Domains under `.kp`, `.ir`, `.sy` and `.cu` are refused machine-wide and in the browser. |
| Phishing | The browser's own Safe Browsing. MiniGuardian locks it on and removes the "proceed anyway" option. There is no third-party phishing feed. |
| `.exe` and other programs from a website or CDN | Browser Guard pauses the download and asks you. The download guard holds any program that lands anyway. |
| EICAR test virus over HTTP/HTTPS, in zip (nested) or rar | The download guard scans file contents: the EICAR signature, the SHA-256 of known malware (MalwareBazaar), and zip archives up to 4 levels deep. A match is held for your decision. Firefox also stops EICAR before the file is written. |
| Zbot and other known malware | Malware and botnet domains are refused (feeds above); a downloaded file is matched against a malware hash list when one is present (abuse.ch MalwareBazaar needs a free Auth-Key since October 2026 and is not fetched yet). |
| Cross-site scripting | A link whose query or fragment carries script code (`<script`, `javascript:`, `onerror=`, `document.cookie`, …) opens a warning page first. You can allow that site once. |
| Card numbers, US Social Security numbers, source code leaving the browser (including over HTTPS) | Browser Guard's information-flow rule, applied before encryption. Data sent back to the site where you typed it, over HTTPS, goes through silently. Sending it to a different site or over plain HTTP asks first. |
| Wallet recovery phrases and private keys | Always ask when typed or sent on any website. They are **blocked** when a script entered them (not a person), or while remote control of this computer is active. |

## Turning it on

The package enables the daily feed update. To fetch the feeds right away:

```bash
sudo systemctl start miniguard-feeds
sudo mg-explain        # the "threat feeds" section lists each list, its size and age
```

**Browser Guard installs itself.** Restart your browsers after installing
the package. Browser Guard appears pinned to the toolbar, allowed in private
windows, and connected to MiniGuardian:

- **Firefox:** the Mozilla-signed add-on ships inside the package.
- **Chrome, Chromium, Brave:** the package points the browser at the
  `browser-guard` release of the public releases repository; the browser
  downloads Browser Guard from there and keeps it up to date.

The extension ID is fixed (`ijdhbhooplggooknmdadfpphmblgdfjb`), so
MiniGuardian's native host recognises it. Without network access on first
start, Chrome installs it once it can reach GitHub; the manual route
(`chrome://extensions`, Developer mode, **Load unpacked**,
`/opt/jayce/browser-guard-chrome`) still works.

**Releasing Browser Guard (owner):** bump `version` in both `manifest.json`
files, then `scripts/browser-guard-release.sh
https://github.com/josealm77/miniguardian-releases/releases/download/browser-guard`.
It signs the Firefox add-on with Mozilla (unlisted, free) into
`packaging/assets/`, packs a signed Chrome `.crx` plus `updates.xml` in
`dist/browser-guard/`, and prints the `gh release upload` command. Chrome
users get the new version without a new MiniGuardian package; Firefox users
get it with the next package.

**Hardening policies** are applied at install. To manage them:

```bash
sudo mg-op browser-policies show            # allowed extensions, files written
sudo mg-op browser-policies allow <id>      # allow one more extension
sudo mg-op browser-policies remove          # take the policies off
sudo mg-op browser-policies guard off       # Browser Guard out of every browser,
                                            # other hardening stays (on: guard on)
```

`guard off` removes Browser Guard from Firefox, Chrome, Chromium and Brave
and keeps it from being reinstalled, while Safe Browsing, the extension
lock and the DNS setting stay. The machine-wide threat block and the
download scan keep working. `guard on` puts it back, pinned.

The policies:

- lock Safe Browsing on;
- turn off remote debugging (developer tools stay available);
- turn off the browser's own DNS-over-HTTPS, so the machine-wide domain
  block sees every lookup;
- block dangerous downloads;
- leave the password manager on;
- allow only Browser Guard plus the extensions that were already installed
  when the policies were first applied. Wallets installed by then keep
  working.

**Strict data mode (optional, off by default):** Browser Guard normally
asks only about card numbers and SSNs you typed. With strict mode it also
asks about any card number (real card shape), SSN or source code a page
sends to another site or over plain HTTP, even if a script made it up.
Checkout on the shop's own HTTPS site stays silent. Some shopping and
form pages will ask more often.

```bash
sudo mg-op browser-policies strict on     # off: strict off; status: strict
```

**Adult-site blocking (optional, off by default):**

```bash
sudo mg-op browser-policies adult on      # off: adult off
```

**Boxed browsers (optional):** `mg-browser firefox` starts a browser that:

- cannot see secret folders (`~/.ssh`, `~/.aws`, `~/.gnupg`, wallet folders,
  the login keyring, cloud tokens);
- writes only its own profile, caches, Downloads and temp space;
- can run programs only from system folders, so a download cannot be
  started directly by the browser. This is not a full sandbox: a page that
  gets code running inside the browser could still start a downloaded
  script through an interpreter or the session bus.

Check that each of your browsers starts this way, then make the desktop menu
use it:

```bash
sudo mg-browser enable     # undo with: sudo mg-browser disable
```

## Limits

- **rar:** compressed rar entries are not unpacked (there is no rar decoder).
  A rar holding a compressed program is held because of its type, not its
  content.
- **Embargo:** checked by country domain only, with no IP geolocation.
- **Encrypted DNS:** the policies turn off Firefox's and Chrome's own
  DNS-over-HTTPS. Other programs that use DNS-over-HTTPS or DNS-over-TLS are
  not seen by the machine-wide domain block.
- **IPv6:** IP addresses in the feeds are blocked for IPv4 only.
- **Shared addresses:** only answers to lookups this computer sent are used,
  at most 8 addresses per answer, never your DNS server or a local address,
  and never an address that also answered for an unlisted site in the last
  10 minutes (a later such answer lifts the block). A CDN address seen only
  for a listed site can still be blocked for up to 10 minutes.
- **Chrome / Chromium / Brave:**
  - no in-flight response scan (Manifest V3 cannot read response bodies);
    the download guard scans what lands;
  - the cross-site scripting check replaces the navigation as soon as it
    starts and cannot cancel it outright;
  - the leak rule runs inside the page, so a page that brings its own copy of
    `fetch` from a new frame can get past it.
- **Firefox and background downloads:** two web-check tests ("older known
  viruses" and "virus in a rar file") fetch a file from a page script and
  score only the HTTP status. Chrome happens to refuse that file for a CORS
  reason; Firefox receives it, so these two show as failed in Firefox. The
  file stays in the page's memory and is never written to disk unscanned;
  anything saved is scanned by the download guard. An in-browser scan of
  these background downloads is planned.
- **Firefox profiles:** a policy file written before MiniGuardian (for
  example a test policy in `/etc/firefox/policies/policies.json`) is kept,
  so remove your own copy before installing.
- **Remote control:** detected when a remote-desktop server (xrdp, VNC,
  RustDesk, AnyDesk, TeamViewer, GNOME Remote Desktop, …) has an inbound
  connection, or when a non-system program creates a virtual keyboard or
  mouse. Sessions that AnyDesk, TeamViewer or RustDesk carry through their
  relay servers (the usual case, and the usual tech-support scam) are not
  detected yet: wallet phrases then ask instead of being blocked. A tool that
  hides both, such as a hardware KVM over IP, also looks like you. A second-device confirmation (2FA) is planned.
- **Leak rule:** data sent back to the site it was typed on passes by design,
  so a leak test that posts to its own site is allowed. A card number used as
  a password is not looked at. A card or SSN asks only when the same number
  you typed is sent to another site. A wallet phrase or key counts only when
  one was typed or pasted in that tab; a page script that fills a field
  without any typing is not caught by the browser rule.
- **Boxed browsers:**
  - the box hides a fixed list of secret folders (keys, cloud tokens, mail,
    messengers, wallets, password managers, Flatpak app data); other
    folders in your home stay readable;
  - snap browsers start without the box (snap uses its own confinement);
  - `.env` and other single files inside project folders stay readable,
    because whole folders are granted, not single files;
  - the menu shortcuts are opt-in (`sudo mg-browser enable`).
- **Browser policies:**
  - a policy file written by someone else (for example an employer's) is
    never overwritten, so MiniGuardian's hardening is absent on such
    machines;
  - themes, dictionaries and language packs installed after the first apply
    also need `browser-policies allow`.
