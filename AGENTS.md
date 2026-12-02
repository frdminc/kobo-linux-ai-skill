# AGENTS.md — `kobo-linux-ai-skill`

Entry point for AI coding agents working in [`frdminc/kobo-linux-ai-skill`](https://github.com/frdminc/kobo-linux-ai-skill) (`~/src/kobo-linux-ai-skill`; `CLAUDE.md` symlinks here).
Project overview for humans: [README.md](README.md). Prior art and architectural trade-offs: [docs/prior-art.md](docs/prior-art.md). Skill package: [skills/kobo/SKILL.md](skills/kobo/SKILL.md).

## Project scope

`kobo-linux-ai-skill` publishes the Rakuten Kobo developer & onboarding skill alongside tooling for two Paseo deliverables strictly targeting **Firmware `6.0+` (`6.0.279225+`, Clara Colour `kobo12`)**:

1. A lightweight host-side bridge to the **Paseo** AI agent system (`~/src/djbclark-ade`).
2. An e-ink web front-end for **AI agent picklists** (pending permissions, `/steps` / ACP elicitation choices, and central-question queues) rendered inside Kobo's `Nickelite` modal browser on `6.0+` Chromium WebEngine (with optional `KOReader`, `efbpad`, or `FBInk` companions in `/mnt/onboard/.adds/`).

## Architecture, Strict `6.0+` Policy, and Paseo Integration

1. **Embedded ARMv7hf Linux, NOT Android:** Stock Kobo e-readers run `armv7l` BusyBox/glibc Linux + Qt **Nickel** (`root`). There is no `adb`, Termux, Shizuku, or AccessibilityService; MediaTek secure boot (`CONFIG_FIT_SIGNATURE=y`), soldered eMMC, and Kaleido 3 waveform drivers block kernel/bootloader replacement (`InkBox OS`, `postmarketOS`) on Clara Colour (`kobo12`) — never flash boot partitions or custom kernels. Because stock kernel `4.9.77` has `CONFIG_MODULE_SIG` off, full-device appliances can still dual-boot via `pivot_root` over `/sbin/init` (`Spin42/kobo_firmware` Elixir Nerves / `Spin42/buildroot-kobo`, using stock `.kobo/ssh-enabled`, re-running `mix kobo.install --reinstall` after OTAs, and running `bootcount-ctl reset` within 4 boots). See [docs/prior-art.md](docs/prior-art.md).
2. **Strict Firmware `6.0+` (`6.0.279225+`) ONLY — `< 6.0` (`4.x` / `5.x`) strictly prohibited:**
   - Do **not** build, test, package, document as supported, or maintain fallback code for deprecated `< 6.0` firmware (`KoboRoot.tgz`, Qt 5 / `qmake` / `NickelTC` / `kobuild:nickel-qt5`, Qt 5 `NickelMenu` `v0.6.0`, upstream `shermp/NickelDBus` `v0.2.0`, `kobopatch`, `4.x` KOReader Dropbear `:2222`, `devmodeon` telnet, or `QtWebKit` ES5 workarounds). Back up `.kobo/` and `.adds/` over USB first, then upgrade any `< 6.0.279225` device forward to `6.0.279225+` (on `5.18.270971` or `6.0.274403`, never roll back, factory reset, or sign out).
   - Target **Qt 6.5.2** (`CMake`/C++17+, RHI, `Chromium` WebEngine, `@sha256:` digest-pinned `kobuild` (`nickel-qt6`), `.kobo/Kobo.tgz`, [`open-source-arena/Nickelite`](https://github.com/open-source-arena/Nickelite), [`nicoverbruggen/NickelModManager`](https://github.com/nicoverbruggen/NickelModManager)). Never leave backup/partial `.so` files in `/usr/local/Kobo/imageformats/` (Qt 6 auto-loads every `.so` there; failsafes go in `/usr/local/Kobo/`), never stage `.kobo/Kobo.tgz` alongside `.kobo/update.tar`, and keep persistent binaries/scripts under `/mnt/onboard/.adds/` (`6.0+` OTAs overwrite `rootfs.img`).
   - When deploying static userland bundles (`KoboStuff`, `efbpad`), extract tarballs on your host and copy only static `armv7l` binaries into `/mnt/onboard/.adds/` — never drop `KoboRoot.tgz` into `.kobo/`.
3. **E-ink web UI (`6.0+` Chromium WebEngine):**
   - Baseline every interactive view in **server-rendered HTML + `<form method="POST">`** so core picklist submission needs zero JS; progressive enhancement may use clean modern Chromium JS cleanly without `QtWebKit` ES5 caps.
   - Style in stark `#000` on `#fff` with crisp 2–3px solid borders, >=48px touch targets, pagination instead of scrollbars, and zero animations/shadows that ghost on Kaleido 3.
   - **Picklist consent & safety invariants** (matching `~/src/djbclark-ade/skills/steps/SKILL.md` and `~/src/djbclark-ade/docs/central-questions-plan.md`): escape untrusted prompt/PR text as inert data, preserve `1. ... (Recommended)` option ordering, require an **explicit `Submit` button** (never auto-submit on tap or preselect destructive defaults), bind an idempotent `requestId`/`decisionRevision` token, and never collect secrets in web forms.
4. **Reuse `djbclark-ade` Paseo primitives:** Build the host bridge on `~/src/djbclark-ade/bin/ade_paseo_client.py` (`PaseoClient`, `McpClient`, `WsClient`; note `PaseoClient().mcp` is a property for loopback HTTP/Unix MCP only) and `~/src/djbclark-ade/bin/ade_send_guard.py`. Do not duplicate daemon discovery, credential reading, or archived-agent send guards.
5. **Ports, loopback exposure & Paseo workspace scripts:** Register fixed ports or `ephemeral_processes` patterns in `~/ops/site-public-djbclark/registry/ports.yml` before binding listeners. Follow `~/src/djbclark-ade/docs/paseo-workspace-setup.md`: never add Paseo `worktree.setup`, `worktree.teardown`, or `worktree.terminals`; only use on-demand `type: "service"` scripts binding `${HOST:-127.0.0.1}:${PASEO_PORT}`, and expose loopback-bound listeners to Kobo only via a reverse SSH tunnel (`ssh -N -R`), Tailscale Serve, or an authenticated proxy.

## Development, linting, and verification

1. **Claimed worktrees only:** Never edit or commit directly in `~/src/kobo-linux-ai-skill`; work in a claimed linked worktree (`~/src/kobo-linux-ai-skill-<slice>-wt` + `python3 ~/src/djbclark-ade/bin/ade_claims.py new --path WT`) and commit with `git-commit-own`.
2. **Load-gated / CI-first builds & tests:** Run local test suites through `~/ops/site-private-djbclark/bin/bgrun` after checking `~/src/djbclark-ade/bin/load-watch ci decide`. Heavy cross-compiles (digest-pinned `kobuild` `nickel-qt6`, ARM Rust/Go builds) belong on CI rather than saturating the Mac.
3. **Lint & doc gates:** Before merging or pushing, run `~/src/djbclark-ade/bin/ade-lint --repo WT` and `~/src/djbclark-ade/bin/instruction-lint --root WT --check-refs` cleanly (and keep `skills/kobo/` free of symlinks and local user-home paths so CI `.github/workflows/lint.yml` passes).
4. **Secrets:** Resolve any device passwords or Tailscale keys only via `sudo-secretspec`; never write secrets or `.env` files into this repository.

## Device workflow and documentation map

1. **Kobo development & connection skill:** Use [skills/kobo/SKILL.md](skills/kobo/SKILL.md) (synced with `~/src/djbclark-ade/skills/kobo/SKILL.md` via `skill-everywhere`) for Firmware `6.0+` (`Kobo.tgz`, `Nickelite`, `NickelModManager`, digest-pinned `kobuild`, `koreader-kobov5`), USB backup, `Kobo eReader.conf`, stock OpenSSH port `22` stdin/`/.ssh/authorized_keys` + key-only `sshd_config` hardening, and Tailscale (`--accept-dns=false`) + CA persistence.
2. **Device / HITL QA harness:** See [qa/SETUP.md](qa/SETUP.md) for device setup & smoke checks, [qa/README.md](qa/README.md) for QA harness scope & HITL designation rules, and [qa/Justfile](qa/Justfile) for runner recipes (`qa-doctor`, `qa-connect`, `qa-smoke`).
3. **Search fallback:** Use `graft` first (`graft ask`, `graft grep`, `graft skeleton`). For unindexed files, use `rg <pattern> <path>`, never `grep -r` or `grep -rn`.
