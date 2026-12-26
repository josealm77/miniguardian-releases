# Installing MiniGuardian on a server

This guide is for putting MiniGuardian on a server you run yourself: a web
server, a shop, a game server, a VPN box. The promise: **after the install,
everyone reaches your server the way they did before.** People log in over
SSH from wherever they usually do, and every service keeps answering on its
usual port. MiniGuardian adds protection; it does not close what you use.

It takes about 15 minutes. MiniGuardian is free while it is in beta.

---

## 1. Before you start

- **A supported system.** Debian 13 or Ubuntu 24.04 or newer is recommended.
  Older systems work, but their kernel is missing part of the network sandbox.
  Fedora / RHEL work too.
- **`sudo` works** for your account (`sudo true` asks for your password and
  returns without an error). Some providers ship servers without it; add it
  first.
- **You log in with an SSH key**, not only a password.
- **Start every service you want reachable**, now, before installing:
  websites, mail, databases you reach from outside, VPN, game servers.
  MiniGuardian keeps the ports that are **in use when you install it**.
- **Keep your current SSH window open** for the whole install. It is your way
  back in if anything goes wrong.

> **Game servers and other start-when-needed services**
>
> Only ports that are in use while you install are kept open. If your game
> server (or anything else) only runs during a match or on a schedule, start it
> before installing — or add it afterwards with `sudo mg-setup --refresh-ports`
> (step 5).
>
> Anti-cheat on your **players'** computers is not affected: it runs on their
> PCs, not on your server. Anti-cheat built into the **game server** keeps
> working as long as the game's ports are on the list, and MiniGuardian does not
> block a server's normal outgoing connections to it.
>
> If something still breaks, email us (step 6) and we'll fix it in an update.

## 2. Install

1. Go to the **Releases** page
   ([josealm77/miniguardian-releases](https://github.com/josealm77/miniguardian-releases))
   and copy the install block for your system. It downloads the package, checks
   its signature, and installs only if the check passes.
   (Minimal server images often lack the signature checker; the block's first
   line installs it. If you see `gpg: command not found`, run
   `sudo apt install -y gnupg` and paste the block again.)
2. When asked **What is this machine for?**, choose **server**.
3. The address you are logged in from is offered as the **management address**:
   it always gets through, even during an attack. Press Enter to keep it.

MiniGuardian now lists the ports your server is using, for example:

```
 1) 22/tcp    sshd
 2) 80/tcp    caddy
 3) 443/tcp   caddy
 4) 51820/udp wg
```

All of them stay open. (Running `sudo mg-setup` yourself shows this list and
lets you close any you don't want reachable.) Ports that are only open to the
server itself (like a database on `127.0.0.1`) stay private, as they were.

A few ports are kept closed from outside on purpose, because they are common
ways in for attackers: 23 (telnet), 3389 (remote desktop), 5900 (VNC),
6379 (Redis), 27017 (MongoDB) and 11211 (memcached). If one of them is in use,
the install tells you so.

## 3. Confirm you can still get in

At the end you see:

```
==============================================================
 ACCESS CHECK — do this within 10 minutes:
 1. Keep this window open.
 2. Open a NEW SSH login to this server.
 3. In the new window run:  sudo mg-setup --confirm-access
 If you don't, MiniGuardian's firewall turns itself off again
 (everything else stays on). You can't get locked out.
==============================================================
```

Do exactly that. A new login is the only real proof that SSH still works with
the firewall on. When it says **Access confirmed**, you are done.

If you miss the 10 minutes, or the server restarts in the meantime,
MiniGuardian's firewall switches itself off. The rest of MiniGuardian keeps
protecting the server. Run `sudo mg-setup` again to start a new check.

## 4. Check it is running

```bash
sudo miniguard-status        # the dashboard
sudo mg-explain              # what MiniGuardian decided and why, in plain words
```

The dashboard should show your profile as **server-critical**. Right after a
restart, `mg-explain` says the daemon is still starting; give it two minutes.

People who log in to the server regularly are never blocked for "password
guessing", even if a whole office shares one address. Anyone else making more
than 10 SSH connections a minute is blocked and remembered.

**Taking payments?** Calls your server makes to payment companies — Stripe,
PayPal, Square, Adyen, Mollie, Klarna, Razorpay, Mercado Pago, Alipay, WeChat
Pay, Paystack and others, and crypto processors such as Coinbase Commerce and
BitPay — are never mistaken for malware "phoning home", even when they happen
on a timer. If a payment service you use is flagged, email us (step 6).

## 5. Adding a service later

Start the new service, then:

```bash
sudo mg-setup --refresh-ports
```

It re-reads the ports in use. If they changed, you get the access check again
(step 3).

## 6. Getting help

Email **josealmendarez@jayceautomata.com** and attach the output of:

```bash
sudo mg-explain > mg-explain.txt
```

It tells us what MiniGuardian did and why, so we can usually fix the problem
from the first email. Fixes go out in regular updates. Support is free during
the beta.

---

## Advanced: scripted installs

If you install with a script or configuration tool and check access your own
way, you can skip the 10-minute check:

```bash
sudo mg-setup --workload=server --posture=critical --mgmt-ip=YOUR.IP --yes --confirm-access
```

**Warning:** this turns the firewall on with no automatic undo. If the port
list is wrong, you can be locked out. Only use it when you have another way in
(a provider console or rescue mode).
