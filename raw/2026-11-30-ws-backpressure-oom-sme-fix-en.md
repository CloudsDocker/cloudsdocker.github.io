---
title: "Disk at 100%, Memory at Zero: Fixing a 20GB Node.js WebSocket Out-of-Heap Leak"
header:
    image: /assets/images/bg_raw/BingWallpaper (4).png
date: 2026-11-30
tags:
 - nodejs
 - websocket
 - troubleshooting
 - devops
 - wsl2
permalink: /blogs/tech/en/ws-backpressure-oom-sme-fix
lang: en
layout: single
category: tech
---

> "Simplicity is prerequisite for reliability." — Edsger W. Dijkstra

# Disk at 100%, Memory at Zero: Fixing a 20GB Node.js WebSocket Out-of-Heap Leak

*Why a 2-second polling guard is a band-aid, and how synchronous backpressure plus cgroup scoping actually stop a silent OOM.*

## The Incident: A "Busy" NVMe That Was Actually Starving

At 3:15 PM on a weekday afternoon, the workstation froze mid-keystroke.

Task Manager showed the primary NVMe drive pinned at **100% active time**. Running `wsl --shutdown` hung indefinitely; inside the Linux VM, even `ps` and `pkill` timed out before printing a header.

The first instinct in the room was predictable: *"The virtual disk image must be bloated—let's compact the VHDX."*

Before touching the disk, we checked the hypervisor's memory footprint. The VM process (`vmmemWSL`) was holding **20GB** of physical RAM, and host free memory had collapsed. After a forced reset, the kernel journal told the real story:

```bash
journalctl -k -b 0 | grep 'Killed process' | tail
```

It was never a disk failure. One process inside the VM had ballooned to ~20GB, triggering the Linux OOM-killer and a swap/paging storm that saturated the virtual disk. **"Disk 100%" was a lagging symptom; memory exhaustion was the cause.**

Here is what this post unpacks:
- **Symptom vs. Root Cause**: Saturated NVMe IO in a VM is frequently a paging storm from an OOM loop—always check memory first.
- **Node.js's Invisible Leak**: Unsent WebSocket frames sit in **heap-external native buffers**, meaning a process can hit 20GB without ever throwing V8's `heap out of memory`.
- **From Band-Aid to Production Fix**: A 2-second `setInterval` check leaves a blind spot and misses sibling endpoints; the real fix is a **synchronous pre-send guard** paired with a **cgroup memory cap** that degrades safely.

---

## 1. Five Whys: How 20GB Vanished Without a V8 Crash

Applying structured **SME troubleshooting**, we separate assumptions from kernel evidence:

| Hypothesis | Observed Evidence | Verdict |
| :--- | :--- | :--- |
| Disk full / SSD bottleneck | Plenty of free space; `vmmemWSL` holding ~20GB | ❌ Symptom: paging & VM IO storm before OOM |
| V8 JS heap leak | Zero `Reached heap limit` errors in Node logs | ❌ Ruled out: leak is in native off-heap buffers |
| Wedged `next build` | Deterministically balloons to ~20GB and OOM-loops | ✅ Contributor #1: needs cgroup isolation |
| In-browser PTY / AI worker | RSS climbs whenever a browser tab is backgrounded | ✅ Contributor #2: missing WebSocket backpressure |

Tracing the second culprit with **Five Whys** reveals a clean, nasty failure chain:

```
[node-pty / ai-worker] ──(fast stdout)──▶ [portal-server (Node.js)] ──(ws.send)──▶ [Backgrounded Tab]
    (fast producer)                        (unbounded send queue)                    (throttled consumer)
```

1. **Why did memory climb?** The portal spawns interactive `node-pty` shells and AI subprocesses, piping every output chunk straight into `ws.send(...)`.
2. **Why did the browser stop draining?** When a tab is backgrounded or the laptop sleeps, the browser throttles JavaScript execution and rendering, stalling the TCP receive window.
3. **Why didn't the subprocess slow down?** It has no visibility into the browser's state and keeps streaming at full speed.
4. **Where did the unsent frames go?** Into Node's WebSocket send buffer—with no upper bound.
5. **Why didn't V8 abort at its heap limit?** WebSocket frames and `Buffer` payloads live in **heap-external (native C++) memory**, invisible to V8's garbage-collected heap ceiling. The process quietly hits 20GB until the Linux OOM-killer steps in.

> **Rule of thumb**: Across any async boundary (subprocess ↔ WebSocket ↔ browser), a slow consumer without explicit backpressure turns into an unbounded memory sink upstream.

---

## 2. Staff Code Review: Why `setInterval(..., 2000)` Is a Band-Aid

Under incident pressure, the quickest patch looks like this:

```js
// Junior patch: 2-second blind spot + duplicated per endpoint
const backpressureTimer = setInterval(() => {
  if (ws.bufferedAmount > 128 * 1024 * 1024) {
    try { ws.send(JSON.stringify({ type: "output", data: "[killed]" })); } catch {}
    try { ptyProc.kill(); } catch {}
  }
}, 2000);
```

Run through an **industry-standard code review**, that patch fails on four counts:

| Review Axis | Why the Polling Patch Fails | Production Standard |
| :--- | :--- | :--- |
| **Blind Spot** | A 2-second interval is reactive. A tight `yes` or runaway log loop can push **hundreds of MB (or >1GB) in under 2 seconds** before the timer ticks. | **Synchronous check** right before `ws.send()`—zero polling window. |
| **Whack-a-Mole Coverage** | Only patched one terminal handler while sibling `chat` and `remote` WebSocket endpoints stayed completely unprotected. | **Single shared abstraction** enforced across every subprocess-backed WS handler. |
| **Sending Into a Full Queue** | When `bufferedAmount > 128MB`, the patch still calls `ws.send(...)` one more time. | Kill the producer immediately and close the socket with code `1013`. |
| **Timer Lifecycle Risk** | Each connection allocates another interval that leaks if an error path skips `clearInterval`. | **Zero timers**—no cleanup state to drift. |

---

## 3. Surgical Refactor: One Synchronous Guard for All 4 WS Channels

We extracted a single helper, `createWsBackpressureSender`, in `server.js`:

```js
/**
 * Synchronous WebSocket backpressure guard shared across all subprocess-backed
 * WS endpoints. Checks `ws.bufferedAmount` before every send to eliminate the
 * polling blind spot and prevent unbounded heap-external Buffer growth.
 */
function createWsBackpressureSender(ws, getProc, { highWaterBytes = 64 * 1024 * 1024, onOverflow } = {}) {
  let tripped = false;
  return function safeSend(payload) {
    if (tripped || ws.readyState !== ws.OPEN) return false;
    if (ws.bufferedAmount > highWaterBytes) {
      tripped = true;
      try { getProc()?.kill(); } catch {}
      try { onOverflow?.(); } catch {}
      try { ws.close(1013, "output backlog exceeded"); } catch {}
      return false;
    }
    try {
      ws.send(JSON.stringify(payload));
      return true;
    } catch {
      return false;
    }
  };
}
```

Every subprocess-backed WebSocket endpoint—interactive terminal, chat stream, async task runner, and remote-control PTY—now routes through `safeSend(...)`. One contract, zero timers, zero blind spots.

---

## 4. Infrastructure Hardening & The D-Bus Trap We Caught by Testing

Application-level backpressure stops slow-browser leaks, but a wedged `next build` still needs OS-level containment. We wrote `scripts/build-safe.sh` to wrap builds and PM2 launches in a transient systemd cgroup scope with swap disabled:

```bash
#!/usr/bin/env bash
set -euo pipefail
LIMIT="${BUILD_MEM_MAX:-8G}"

export XDG_RUNTIME_DIR="${XDG_RUNTIME_DIR:-/run/user/$(id -u)}"
export DBUS_SESSION_BUS_ADDRESS="${DBUS_SESSION_BUS_ADDRESS:-unix:path=${XDG_RUNTIME_DIR}/bus}"

if command -v systemd-run >/dev/null 2>&1 && systemctl --user status >/dev/null 2>&1; then
  exec systemd-run --user --scope -p MemoryMax="$LIMIT" -p MemorySwapMax=0 "$@"
fi

echo "[build-safe] warning: systemd user bus unavailable; running without cgroup cap" >&2
exec "$@"
```

**The catch we only found by testing before shipping**:
Our first draft executed `systemd-run --user --scope` unconditionally. When we tested it directly on the target WSL2 host before wiring it into PM2's `ecosystem.config.js`, it failed immediately:

```text
Failed to connect to bus: No such file or directory
```

`/run/user/1000/bus` did not exist in that environment. Had we wired it blindly into `pm2 restart`, the portal would have crash-looped on startup. Adding the `systemctl --user status` probe gives us cgroup isolation wherever the user bus is active and a clean, noisy fallback where it isn't—while PM2's `max_memory_restart: "2G"` remains the second safety net.

---

## Defense-in-Depth Summary

| Layer | Failure Mode Addressed | Mechanism |
| :--- | :--- | :--- |
| **Transport (Node.js)** | Unbounded off-heap WS send buffers | Synchronous `ws.bufferedAmount` check in `createWsBackpressureSender` |
| **Process Manager (PM2)** | Slow memory creep over long uptimes | `max_memory_restart: "2G"` + exponential backoff |
| **OS Isolation (cgroup)** | Runaway `next build` starving the VM | `build-safe.sh` via `systemd-run --user --scope` with safe bus fallback |
| **Observability** | Host freezes before `ps` can run | Persistent `/var/log/bigmem-watch.log` capturing >5GB RSS processes |

---

## What You Can Do Today

1. **Audit every `ws.send(` in your Node services**: If the upstream source is a child process, PTY, or stream, put a synchronous `ws.bufferedAmount` check in front of it.
2. **Delete reactive `setInterval` backpressure pollers**: Replace them with one shared pre-send guard so sibling WebSocket endpoints can't be forgotten.
3. **Test `systemd-run --user` on your actual target host**: Never wire a cgroup wrapper into PM2 or CI without verifying `/run/user/$UID/bus` and providing a safe fallback.

*Reliability rarely comes from catching every edge case by hand—it comes from turning hard-won tribal knowledge into boundaries enforced by the runtime itself.*
