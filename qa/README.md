# Kobo QA Harness (`qa/`)

Device and human-in-the-loop (HITL) QA harness for [`frdminc/kobo-linux-ai-skill`](https://github.com/frdminc/kobo-linux-ai-skill), following the `djbclark-ade` [`qa/` convention](https://github.com/djbclark/djbclark-ade/blob/master/docs/qa-harness.md).

## Scope

1. **Host-side automated checks (headless, CI/Mac):**
   - Validate server-rendered picklist HTML/CSS and ES5 `XMLHttpRequest` compatibility (no ES6+ syntax, CSS Grid, or external fonts that break Kobo Firmware `4.x` `QtWebKit`).
   - Run headless Playwright checks against e-ink viewport sizes (e.g. `1072x1448` / `758x1024`) before touching physical hardware.
2. **Physical Kobo device checks (SSH / NickelBrowser):**
   - **Not Android:** Stock Kobos have no `adb`, no Shizuku, and no Termux. Host-to-device transport is **USB mass storage** (`/Volumes/KOBOeReader` for initial `.kobo/` / `.adds/` installs), **SSH** (stock OpenSSH on port `22` via stdin-piped BusyBox shell, or KOReader Dropbear SFTP/SSH on port `2222`), and **HTTP/Tailscale** from Kobo's `NickelMenu` modal browser back to the Mac.

## Quick-Start Commands (`qa/Justfile`)

```sh
just -f qa/Justfile qa-doctor
just -f qa/Justfile qa-connect <kobo-ip-or-tailscale-host> [port]
just -f qa/Justfile qa-smoke <kobo-ip-or-tailscale-host> http://<mac-host>:<port>/
```

Always run heavy host build/test suites via `~/ops/site-private-djbclark/bin/bgrun` (or CI-first per `~/CLAUDE.md` items 34 & 37).

## Operator HITL & Device Rules

1. **Always target explicitly:** Pass an explicit `<target>` IP/hostname and SSH port (`22` for stock SSH, `2222` for KOReader Dropbear) — never hard-code personal Tailscale IPs, MACs, or passwords in tracked files.
2. **Announce before interacting with a physical device:**
   `🚨📱🚨 USING — <kobo-host> — <why> — ~N min`
3. **Paseo HITL designation:** Any interactive QA or device-test turn that requires the operator's action must include the full 4-field Paseo designation `{<7-char> (<full-UUID>) <project>/<window>/<tab>}`, `wks_...`, and where interaction occurs (e.g., Kobo screen / USB prompt vs Paseo tab).
4. **Upstream boundary:** If packaging or submitting patches to third-party Kobo projects (`NickelMenu`, `KOReader`, `FBInk`), keep `djbclark-ade`-specific host glue and local `qa/` scripts out of upstream PRs.

## Setup

See [qa/SETUP.md](SETUP.md) for complete device preparation, firmware `4.x` vs `6.x` checks, SSH key setup, Tailscale persistence, and smoke criteria.
