---
title: The error that printed 64 times was innocent — log loudness bias and a node that went quiet for eight days
header:
    image: /assets/images/bg_raw/BingWallpaper (14).jpg
date: 2026-12-26
tags:
 - debugging
 - networking
 - devops
 - observability
 - reliability
permalink: /blogs/tech/en/log-loudness-bias-wsl-tailscale
lang: en
layout: single
category: tech
---

> "Whereof one cannot speak, thereof one must be silent." — Wittgenstein, *Tractatus Logico-Philosophicus*

# The error that printed 64 times was innocent

*From "chase the loudest error" to "read the log through the state machine" — an investigation I got wrong first*

The system inverted that maxim precisely. It said the thing it could **retry** clearly, 64 times over. It said the thing that actually killed it **once**, and then went silent for eight days.

---

## How it started

A service running in WSL2, logging nothing unusual:

```
INFO:     Will watch for changes in these directories: ['/.../asktrail']
INFO:     Uvicorn running on http://127.0.0.1:8030 (Press CTRL+C to quit)
INFO:     Application startup complete.
```

Then, from a MacBook on the same tailnet:

```
This site can't be reached
100.85.x.x took too long to respond.
ERR_CONNECTION_TIMED_OUT
```

The answer was already sitting in that startup banner — `127.0.0.1`. I didn't look at it. I went straight to `journalctl`, found a red error repeated 64 times, and built a theory on it.

It was a decoy.

## What you'll walk away with

Ordered by usefulness, not by the order I stumbled through it:

- **A counter-intuitive instinct for reading logs**: how often an error repeats is not just uncorrelated with its causal weight — it's often *inversely* correlated. The errors that fill your screen are the ones the system still thinks it can recover from.
- **A concrete way to separate "the process is alive" from "the service is alive"**: why `systemctl is-active` said `active`, `Restart=on-failure` never fired once, and the node had been off the network for eight days.
- **An evaluation-timing trap in Make**: `:=` freezes the bind address at the moment make *parses the file*, not when the server starts.

## 1. The whole answer was in one banner line

Here's how the Makefile picks a bind address:

```make
TAILSCALE_IP := $(shell tailscale ip -4 2>/dev/null)
HOST ?= $(if $(TAILSCALE_IP),0.0.0.0,127.0.0.1)
```

**The obvious read**: a tidy switch that exposes the service when the VPN is up. Nice.

**The seasoned read**: two independent traps stacked on each other.

First, `:=` is *immediately expanded*. Make runs `tailscale ip -4` the instant it parses this file, and burns the result into the `--host` argument. How long the server then runs, and whether the VPN later recovers, has no bearing on that value.

Second, when the Tailscale client is installed but not logged in, `tailscale ip -4` writes **nothing** to stdout — it does not fail loudly. `$(if ...)` sees an empty string and quietly falls back to `127.0.0.1`.

| What you see | What it means |
|---|---|
| Banner reads `0.0.0.0:8030` | Reachable across the tailnet |
| Banner reads `127.0.0.1:8030` | Local only; every remote client times out |
| Remote gets `ERR_CONNECTION_TIMED_OUT` | Bound to loopback — the kernel drops remote SYNs |
| Remote gets `Connection refused` | A different fault entirely — nothing is listening |

Those last two rows earn their place. **Timeout and refused point at different layers.** Refused means your packet arrived and was explicitly turned away. Timeout means it fell into a hole. That fork was available to me in the first thirty seconds, and I walked past it.

> A bind address is not a runtime property. It's a parse-time property.

## 2. The red line that printed 64 times

The tailscaled journal led with this:

```
$ journalctl -u tailscaled | grep -c "address already in use"
64
magicsock: unable to bind udp4 port 41641: listen udp4 :41641: bind: address already in use
```

Three days of it, Dec 23 06:31 through Dec 26 14:20, unbroken. A port conflict, well evidenced, and conveniently able to carry a self-consistent story: the WSL daemon can't claim 41641, so its networking is broken, so the node is unreachable.

That's the conclusion I drew. I then went one step further and asserted the node was stuck on DERP relay only.

**That was wrong.**

```
$ tailscale status | grep macbook
100.121.x.x  xxx-macbook-air  macOS  active; direct [2401:xxxx:...:xxxx]:41641, tx 524436 rx 21956
```

`direct`, not `relay`. It had a direct path the entire time.

The reason is in how magicsock is built:

```
magicsock: endpoints changed: 100.96.x.x:45399 (portmap),
                              xxx.xxx.xxx.xxx:61271 (stun),
                              192.168.0.200:45399 (local), ...
```

`--port=41641` is a **preference, not a contract**. When magicsock can't bind it, it doesn't exit, doesn't degrade, doesn't raise anything fatal — it **silently falls back to a random free port** (45399 on this run) and carries on doing STUN hole-punching and port mapping as usual.

| Looks like | Actually is |
|---|---|
| 64 red `bind: address already in use` lines | A warning already absorbed by a fallback path; no functional impact |
| `--port` being ignored | The port became non-deterministic, changing on every restart |
| "…and that's why the node is unreachable" | Unrelated. The two daemons never genuinely blocked each other |

**I had Occam's razor pointing backwards.** The razor argues against multiplying entities — it says nothing about repetition. I read "printed 64 times" as "the simplest explanation," when repetition is evidence of *visibility*, not of simplicity.

## 3. The real cause spoke once, then went quiet

The actual fault was somewhere else entirely, and it logged exactly one line:

```
$ tailscale status --json | jq .BackendState
"NeedsLogin"

$ tailscale status --json | jq .Health
[ "You are logged out. The last login error was: register request:
   Post \"https://controlplane.tailscale.com/machine/register\":
   connection attempts aborted by context: context deadline exceeded" ]
```

And in the preferences:

```
$ tailscale debug prefs | grep -E 'LoggedOut|WantRunning'
  "WantRunning": true,
  "LoggedOut": false,
```

`LoggedOut: false` is the key to the whole thing: **nobody ran `tailscale logout`**. The node went to re-register with the control plane on its own, that HTTPS call timed out — a host sleep/resume, or a corporate VPN swapping tunnels underneath it — and the backend entered `NeedsLogin`, which is a **terminal state**.

tailscaled does not climb back out of it. It waits for a human to click a login URL. It waited eight days:

```
$ tailscale status        # as seen from another node
100.124.x.x  dev-box      windows  idle; offers exit node
100.85.x.x   dev-box-wsl  linux    offline, last seen 8d ago
```

Through all eight of those days, every local health signal stayed green:

```
$ systemctl is-enabled tailscaled → enabled
$ systemctl is-active  tailscaled → active
$ ps -o pid,etime -p 473         → 473  3-16:08:04
```

The process never restarted. `Restart=on-failure` in the unit never fired once — because the process never *exited*. It sat there, healthy and quiet, inside an error state.

> `Restart=on-failure` covers crashes. It does not cover "alive and well, and no longer doing its job."

I've written about a cousin of this failure before, in [*False Liveness to Transparent Self-Healing*](/blogs/tech/en/wsl-dns-silent-failure-after-hibernation): every process green, every port listening, and the service deaf for four hours. That piece landed on **where a health check should be anchored**. This one lands somewhere else — not how to *detect* the failure, but how the log *misleads you* once it has happened.

There's a checkpoint here that's easy to miss: **the local view and the network's view disagree**. To find out whether a node is online, ask a *different* node. Don't ask the node itself.

## 4. Log loudness bias

Put chapters 2 and 3 side by side and something generalizable surfaces. I'll give it a name: **log loudness bias**.

**How often an error repeats is not merely uncorrelated with its causal weight — it is frequently inversely correlated.**

The mechanism is plain, and it falls straight out of how systems are built:

| Error class | Retry behaviour | How it looks in the log | Causal weight |
|---|---|---|---|
| Retryable, non-fatal | Tries again every N seconds | **Floods** — hundreds or thousands of lines | Usually low |
| Terminal, fatal | No retry; the state machine halts | **One line**, then permanent silence | Usually high |

The errors that flood your screen are precisely the ones the system believes are survivable. The genuinely fatal ones are where the system gave up — and stopped talking. Your `grep -c`, and your attention with it, get hijacked by the retry policy.

I walked into this one in public: I announced the DERP-only conclusion, and a single `direct` in `tailscale status` contradicted it minutes later, leaving nothing to do but correct it on the spot.

> 君子之过也，如日月之食焉：过也，人皆见之；更也，人皆仰之。
> *A leader's errors are like an eclipse of the sun or moon: everyone sees them when they happen, and everyone looks up when they're corrected.* — Confucius, *Analects*

**Worth a point in an interview**: asked how you find root cause in a pile of logs, there's a visible gap between someone who answers "filter on ERROR level" and someone who answers "classify by state machine first, then by loudness." The correct order is: ask **what state the system is in right now** (`BackendState`, `Health`, prefs), then go find **the line that explains that state** — not the reverse, guessing backwards at the state from whichever line is shouting.

## 5. Two tailscaled instances sharing one network stack

The port conflict wasn't the culprit, but its cause deserves its own section, because it follows directly from one WSL2 setting.

`.wslconfig` contains:

```ini
networkingMode=mirrored
```

In mirrored mode, WSL **shares the Windows host's interfaces, routes and DNS** rather than sitting behind NAT. The interface table gives it away:

```
$ ip -br addr
eth1   UP   192.168.0.200/24 ...        # the host's real LAN address — no 172.x
eth5   UP   100.124.x.x/32 ...          # the Windows Tailscale adapter, mirrored in
```

So one physical machine is running two tailscaled instances across one network stack. The Windows one claimed UDP 41641 first; the WSL one had nowhere to go but a random port.

The fix is to step aside, not to fight for it:

```bash
sudo sed -i.bak 's/^PORT="41641"/PORT="41642"/' /etc/default/tailscaled
sudo systemctl restart tailscaled
sudo ss -lunp | grep 41642        # tailscaled should be holding it
```

The systemd unit is `EnvironmentFile=/etc/default/tailscaled` plus `ExecStart=... --port=${PORT}`, so editing that one file is enough — no drop-in override needed.

But the more interesting conclusion sits a level up: **in mirrored mode, the Tailscale node inside WSL is optional.** Services listening on `0.0.0.0` inside WSL are reachable on the host's addresses — including the Windows node's tailnet IP. Measured:

```
$ curl -s -o /dev/null -w "%{http_code}\n" http://100.124.x.x:8010/
200
```

That's a WSL-hosted service answering on the **Windows** tailnet IP, with WSL's own Tailscale not involved at any point.

| Approach | Cost | Benefit |
|---|---|---|
| A node in WSL *and* on Windows | Ports must be separated by hand; the WSL node falls into `NeedsLogin` after host sleep; key expiry to manage separately | WSL gets its own tailnet identity — its own ACLs, its own exit-node role |
| Windows node only | `tailscale ip -4` returns nothing inside WSL, so the Makefile's `HOST` detection needs changing | No port contention; all state lives in the Windows service, so a WSL restart restores nothing |

The second approach needs a fallback in the Makefile:

```make
TAILSCALE_IP := $(shell tailscale ip -4 2>/dev/null || \
  /mnt/c/Program\ Files/Tailscale/tailscale.exe ip -4 2>/dev/null | tr -d '\r')
```

`tr -d '\r'` is not optional. `tailscale.exe` emits CRLF, and a surviving carriage return inside a make variable yields a `--host` argument that looks perfectly normal and carries an invisible character.

## Three shapes of error, three ways to read them

| Error "shape" | Typical specimen | How to read it |
|---|---|---|
| **Flooding** (retryable) | `bind: address already in use` × 64 | Check whether a fallback already absorbed it. Usually noise — but noise that buries real signal. Worth fixing, low priority |
| **Terminal** (silent) | `register request ... context deadline exceeded` × 1 | This is where root cause lives. Read it alongside state-machine fields (`BackendState` / `Health` / prefs) |
| **Evaluation-timing** (never logged) | `HOST ?= $(if $(TAILSCALE_IP),...)` | Produces no log line at all. Only configuration review and banner diffing will catch it |

The third is the nastiest: it doesn't emit a single line, it just freezes a value at a moment you weren't watching.

## What you can do today

1. **Treat the bind address in your startup banner as a first-class signal.** Grep your `Makefile` / `docker-compose.yml` / entrypoint for conditionals between `127.0.0.1` and `0.0.0.0`, and work out *when* that condition is evaluated.
2. **Add an outside-in probe to your health checks.** A local `systemctl is-active` doesn't count. At minimum, check reachability from another node or another network position.
3. **Keep `grep -c` results and state-machine fields in separate buckets.** Next investigation, force yourself to run the "what state is this in" commands before opening the log.
4. **If a machine is meant to stay reachable unattended, go disable key expiry for it now.** The default is 180 days, and expiry drops you into the same browser-required terminal state.
5. **If you run WSL2 with `networkingMode=mirrored`, count your tailscaled instances.** If there are two, either separate the ports or cut one.

---

*The loudest error is usually the one the system can still survive. Whatever actually killed it tends to leave a single line behind.*
