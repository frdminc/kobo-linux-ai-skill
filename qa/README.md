# Kobo QA Harness (`qa/`)

Device and human-in-the-loop (HITL) QA harness for [`frdminc/kobo-linux-ai-skill`](https://github.com/frdminc/kobo-linux-ai-skill), following the `djbclark-ade` [`qa/` convention](https://github.com/djbclark/djbclark-ade/blob/master/docs/qa-harness.md). **Targets Firmware `6.0+` (`6.0.279225+`) exclusively — `< 6.0` (`4.x` / `5.x`) test matrices, `KoboRoot.tgz`, `NickelTC`, Dropbear `:2222`, and `QtWebKit` checks are prohibited.**

## Scope

1. **Host-side automated checks (headless, CI/Mac):**
   - Validate server-rendered picklist HTML/CSS (`<form method="POST">`, stark `#000`/`#fff`, >=48px targets) and Chromium WebEngine interaction behavior for Firmware `6.0+`.
   - Run headless Playwright checks against e-ink viewport sizes (e.g., `1072x1448`) before touching physical hardware.
   - For native Qt 6 `CMake` / `NickelHook` work on `6.0+`, run container builds with provenance-audited `@sha256:` digest-pinned `kobuild` (`nickel-qt6` / desktop `linux`, `:ro` source mount; `QT_QPA_PLATFORM=offscreen ctest`).
2. **Physical Kobo device checks (`6.0+` OpenSSH Port `22` / Modal Browser):**
   - **Not Android:** Stock Kobos have no `adb`, no Shizuku, and no Termux. Host-to-device transport is **USB mass storage** (`/Volumes/KOBOeReader` for `.kobo/Kobo.tgz` and `/mnt/onboard/.adds/` installs), **stock OpenSSH** on port `22` via stdin-piped BusyBox shell, and **HTTP / reverse SSH tunnel / Tailscale** from Kobo's `Nickelite` modal browser back to the Mac.

## Quick-Start Commands (`qa/Justfile`)

```sh
just -f qa/Justfile qa-doctor
just -f qa/Justfile qa-connect <kobo-ip-or-tailscale-host>
just -f qa/Justfile qa-smoke <kobo-ip-or-tailscale-host> http://<mac-host>:<port>/
```

Always run heavy host build/test suites via `~/ops/site-private-djbclark/bin/bgrun` (or CI-first per `~/CLAUDE.md` items 34 & 37).

## Operator HITL & Device Rules

1. **Always target explicitly:** Pass an explicit `<target>` IP/hostname (and port `22` default for stock OpenSSH) — never hard-code personal Tailscale IPs, MACs, or passwords in tracked files.
2. **Firmware gate:** Confirm `qa-connect` reports `>= 6.0.279225` before running device UI tests; pre-`6.0` devices must be upgraded first.
3. **Announce before interacting with a physical device:**
   `🚨📱🚨 USING — <kobo-host> — <why> — ~N min`
4. **Paseo HITL designation:** Any interactive QA or device-test turn that requires the operator's action must include the full 4-field Paseo designation `{<7-char> (<full-UUID>) <project>/<window>/<tab>}`, `wks_...`, and where interaction occurs (e.g., Kobo screen / USB prompt vs Paseo tab).
5. **Upstream boundary:** If packaging or submitting patches to third-party Kobo projects (`Nickelite`, `NickelModManager`, `KOReader`, `FBInk`), keep `djbclark-ade`-specific host glue and local `qa/` scripts out of upstream PRs.

## Setup

See [qa/SETUP.md](SETUP.md) for complete Firmware `6.0.279225+` device preparation, `.kobo/Kobo.tgz` / `Nickelite` / digest-pinned `kobuild` checks, stock OpenSSH key setup, Tailscale (`--accept-dns=false`) persistence, and smoke criteria.
