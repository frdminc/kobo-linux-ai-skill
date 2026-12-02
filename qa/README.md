# Kobo QA Harness (`qa/`)

Device and human-in-the-loop (HITL) QA harness for [`frdminc/kobo-linux-ai-skill`](https://github.com/frdminc/kobo-linux-ai-skill), following the `djbclark-ade` [`qa/` convention](https://github.com/djbclark/djbclark-ade/blob/master/docs/qa-harness.md).

## Scope

1. **Host-side automated checks (headless, CI/Mac):**
   - Validate server-rendered picklist HTML/CSS and ES5 `XMLHttpRequest` compatibility (works on Firmware `6.x` Chromium WebEngine while avoiding ES6+ syntax, CSS Grid, or external fonts that break legacy Firmware `4.x` `QtWebKit`).
   - Run headless Playwright checks against e-ink viewport sizes (e.g. `1072x1448` / `758x1024`) before touching physical hardware.
   - For native Qt 6 `CMake` / `NickelHook` work on `6.x`, run container builds with `kobuild:nickel-qt6` (`kobuild:qt6` alias) / desktop `kobuild:linux` (`QT_QPA_PLATFORM=offscreen ctest`).
2. **Physical Kobo device checks (SSH / Browser):**
   - **Not Android:** Stock Kobos have no `adb`, no Shizuku, and no Termux. Host-to-device transport is **USB mass storage** (`/Volumes/KOBOeReader` for `.kobo/Kobo.tgz` on `6.x` / `.adds/` installs), **SSH** (stock OpenSSH on port `22` via stdin-piped BusyBox shell, or legacy `4.x` KOReader Dropbear SFTP/SSH on port `2222`), and **HTTP/SSH tunnel / Tailscale** from Kobo's `Nickelite` / `NickelMenu` modal browser back to the Mac.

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
4. **Upstream boundary:** If packaging or submitting patches to third-party Kobo projects (`Nickelite`, `NickelModManager`, `NickelMenu`, `KOReader`, `FBInk`), keep `djbclark-ade`-specific host glue and local `qa/` scripts out of upstream PRs.

## Setup

See [qa/SETUP.md](SETUP.md) for complete Firmware `6.x` (`6.0.279225+`) and legacy `4.x` device preparation, `.kobo/Kobo.tgz` / `Nickelite` / `kobuild` checks, SSH key setup, Tailscale persistence, and smoke criteria.
