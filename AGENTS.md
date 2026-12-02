# AGENTS.md — `kobo-linux-ai-skill`

Entry point for AI coding agents working in [`frdminc/kobo-linux-ai-skill`](https://github.com/frdminc/kobo-linux-ai-skill) (`~/src/kobo-linux-ai-skill`; `CLAUDE.md` symlinks here).
Project overview for humans: [README.md](README.md). Prior art and architectural trade-offs: [docs/prior-art.md](docs/prior-art.md). Skill package: [skills/kobo/SKILL.md](skills/kobo/SKILL.md).

## Project scope

`kobo-linux-ai-skill` publishes the Rakuten Kobo developer & onboarding skill alongside tooling for two Paseo deliverables:

1. A lightweight host-side bridge to the **Paseo** AI agent system (`~/src/djbclark-ade`).
2. An e-ink web front-end for **AI agent picklists** (pending permissions, `/steps` / ACP elicitation choices, and central-question queues) rendered inside Kobo's `NickelMenu` modal browser (with optional future `KOReader` or `FBInk` companions).

## Architecture and Paseo integration

1. **Kobo is embedded ARMv7hf Linux (`armv7l`, BusyBox/glibc, Qt Nickel), NOT Android.** There is no `adb`, Termux, Shizuku, or AccessibilityService, and secure boot is locked — never attempt kernel/boot-partition flashes or Android tooling. See [docs/prior-art.md](docs/prior-art.md).
2. **Firmware target (`6.x` primary, `4.x` legacy):** Target **Firmware `6.x` (`6.0.279225+`, Clara Colour `kobo12`)** (Qt 6.5.2, CMake/C++17+, RHI, Chromium WebEngine, `kobuild:nickel-qt6` / `kobuild:qt6`, `.kobo/Kobo.tgz`, [`open-source-arena/Nickelite`](https://github.com/open-source-arena/Nickelite), [`nicoverbruggen/NickelModManager`](https://github.com/nicoverbruggen/NickelModManager)) — **never** leave backup/partial `.so` files in `/usr/local/Kobo/imageformats/` (Qt 6 auto-loads every `.so` there; failsafes go in `/usr/local/Kobo/`), never stage `.kobo/Kobo.tgz` alongside `.kobo/update.tar`, and keep persistent binaries/configs under `/mnt/onboard/.adds/` (`6.x` OTAs overwrite `rootfs.img`). Firmware `4.x` (`QtWebKit`, `KoboRoot.tgz`, `NickelMenu`, `NickelTC`) is legacy compatibility only. On `5.18.270971` or `6.0.274403`, never roll back, factory reset, or sign out before upgrading to `6.0.279225+`.
3. **E-ink web UI compatibility (`6.x` Chromium + `4.x` `QtWebKit`):**
   - Baseline every interactive view in **server-rendered HTML + `<form method="POST">`**. Keep progressive JS in **strict ES5** (`XMLHttpRequest`, `var`, `function`); avoid CSS Grid, shadows, animations, or external web fonts so both `6.x` Chromium and legacy `4.x` `QtWebKit` stay crisp on e-ink.
   - Style in stark `#000` on `#fff` with crisp 2–3px borders, >=48px touch targets, and pagination instead of scrollbars.
   - **Picklist consent & safety invariants** (matching `~/src/djbclark-ade/skills/steps/SKILL.md` and `~/src/djbclark-ade/docs/central-questions-plan.md`): render untrusted prompt/PR text as escaped inert data, preserve `1. ... (Recommended)` option ordering, require an **explicit `Submit` button** (never auto-submit on tap or preselect consent), bind an idempotent `requestId`/`decisionRevision` token, and never collect secrets in web forms.
4. **Reuse `djbclark-ade` Paseo primitives:** Build the host bridge on `~/src/djbclark-ade/bin/ade_paseo_client.py` (`PaseoClient`, `McpClient`, `WsClient`; note `PaseoClient().mcp` is a property for loopback HTTP/Unix MCP only) and `~/src/djbclark-ade/bin/ade_send_guard.py`. Do not duplicate daemon discovery, credential reading, or archived-agent send guards.
5. **Ports, loopback exposure & Paseo workspace scripts:** Register fixed ports or `ephemeral_processes` patterns in `~/ops/site-public-djbclark/registry/ports.yml` before binding listeners. Follow `~/src/djbclark-ade/docs/paseo-workspace-setup.md`: never add Paseo `worktree.setup`, `worktree.teardown`, or `worktree.terminals`; only use on-demand `type: "service"` scripts binding `${HOST:-127.0.0.1}:${PASEO_PORT}`, and expose loopback-bound listeners to Kobo only via a reverse SSH tunnel (`ssh -N -R`), Tailscale Serve, or an authenticated proxy.

## Development, linting, and verification

1. **Claimed worktrees only:** Never edit or commit directly in `~/src/kobo-linux-ai-skill`; work in a claimed linked worktree (`~/src/kobo-linux-ai-skill-<slice>-wt` + `python3 ~/src/djbclark-ade/bin/ade_claims.py new --path WT`) and commit with `git-commit-own`.
2. **Load-gated / CI-first builds & tests:** Run local test suites through `~/ops/site-private-djbclark/bin/bgrun` after checking `~/src/djbclark-ade/bin/load-watch ci decide`. Heavy cross-compiles (`kobuild:nickel-qt6` / `kobuild:qt6`, legacy `NickelTC`, ARM Rust/Go builds) belong on CI rather than saturating the Mac.
3. **Lint & doc gates:** Before merging or pushing, run `~/src/djbclark-ade/bin/ade-lint --repo WT` and `~/src/djbclark-ade/bin/instruction-lint --root WT --check-refs` cleanly (and keep `skills/kobo/` free of symlinks and local user-home paths so CI `.github/workflows/lint.yml` passes).
4. **Secrets:** Resolve any device passwords or Tailscale keys only via `sudo-secretspec`; never write secrets or `.env` files into this repository.

## Device workflow and documentation map

1. **Kobo development & connection skill:** Use [skills/kobo/SKILL.md](skills/kobo/SKILL.md) (synced with `~/src/djbclark-ade/skills/kobo/SKILL.md` via `skill-everywhere`) for Firmware `6.x` (`Kobo.tgz`, `Nickelite`, `NickelModManager`, `kobuild:nickel-qt6`), USB backup, `Kobo eReader.conf`, stock OpenSSH stdin/`/.ssh/authorized_keys` + key-only `sshd_config` hardening, Tailscale CA/persistence, and legacy `4.x` (`KoboRoot.tgz`, KOReader `:2222`).
2. **Device / HITL QA harness:** See [qa/SETUP.md](qa/SETUP.md) for device setup & smoke checks, [qa/README.md](qa/README.md) for QA harness scope & HITL designation rules, and [qa/Justfile](qa/Justfile) for runner recipes (`qa-doctor`, `qa-connect`, `qa-smoke`).
3. **Search fallback:** Use `graft` first (`graft ask`, `graft grep`, `graft skeleton`). For unindexed files, use `rg <pattern> <path>`, never `grep -r` or `grep -rn`.
