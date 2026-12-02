# `kobo-linux-ai-skill` — Rakuten Kobo Firmware `6.0+` AI Skill & Paseo Picklist Front-End

Software, AI coding-agent skill (`skills/kobo/`), device setup tooling, and an e-ink web front-end & Firmware `6.0+` Qt 6 / Linux toolchain guide for interacting with the [**Paseo**](https://github.com/frdminc/paseo) AI agent system and AI agent picklists from a **Rakuten Kobo** e-reader (integrated with [`djbclark-ade`](https://github.com/djbclark/djbclark-ade)).

> **Status & Strict Target Policy:** The portable Kobo developer skill (`skills/kobo/`), Firmware `6.0+` prior-art synthesis (`docs/prior-art.md`), and device QA scaffold (`qa/`) are ready; the host Paseo HTTP bridge and Kobo e-ink picklist UI server are next. **Only Firmware `6.0+` (`6.0.279225+`, e.g., Clara Colour `kobo12`) is supported — developing, building, testing, packaging, or maintaining fallbacks for deprecated `< 6.0` (`4.x` / `5.x`) firmware is strictly prohibited.**

## Overview & Selected Architecture

Rakuten Kobo e-readers run embedded 32-bit ARMv7hf Linux (`armv7l`, BusyBox/glibc, proprietary Qt **Nickel** shell) — not Android (`adb`, Termux, and Shizuku do not exist, and InkBox OS / postmarketOS cannot boot on Clara Colour `kobo12`). After a full prior-art evaluation ([docs/prior-art.md](docs/prior-art.md)), this project exclusively targets **Firmware `6.0+` (`6.0.279225+`, Clara Colour `kobo12`)**:

1. **Host-side Paseo Bridge (`djbclark-ade`):** A local HTTP/Web service built on [`ade_paseo_client.py`](https://github.com/djbclark/djbclark-ade/blob/master/bin/ade_paseo_client.py) and [`ade_send_guard.py`](https://github.com/djbclark/djbclark-ade/blob/master/bin/ade_send_guard.py) that aggregates live Paseo agents, pending permission requests, and numbered multiple-choice picklists (`/steps` / ACP `elicitationForms`).
2. **Kobo E-Ink Web Front-End (`Nickelite` Modal Browser on Chromium WebEngine):** Launched from [`open-source-arena/Nickelite`](https://github.com/open-source-arena/Nickelite) (`nickel_wifi:autoconnect` chained to `nickel_browser:modal:http://127.0.0.1:8787/` over a reverse SSH tunnel, Tailscale Serve, or an authenticated proxy) using server-rendered HTML (`<form method="POST">`, optional clean Chromium progressive enhancement, high-contrast `#000`/`#fff` large tap targets, explicit **Submit** confirmation — no `< 6.0` `QtWebKit` fallbacks).
3. **Native `6.0+` Qt 6 Plugins & Persistent `/mnt/onboard/.adds/` Companions:** Cross-compile native Qt 6 shell UI hooks with an audited `@sha256:` digest-pinned [`nicoverbruggen/kobuild`](https://github.com/nicoverbruggen/kobuild) image (`:ro` source mount), package with `.kobo/Kobo.tgz` for `Nickelite` / [`nicoverbruggen/NickelModManager`](https://github.com/nicoverbruggen/NickelModManager), or deploy headless `armv7l` binaries (`FBInk` RGBA, `efbpad` extracted on host, `KoboStuff` binaries, Go/Rust) and `KOReader` (`koreader-kobov5`) under `/mnt/onboard/.adds/` to survive `6.0+` full-rootfs OTA updates.
4. **Full-Device Elixir Nerves / Buildroot `pivot_root` Dual-Boot:** When a dedicated OTP appliance or custom Linux rootfs needs full device ownership on Clara Colour (`spa_colour` / `kobo12`), [`Spin42/kobo_firmware`](https://github.com/Spin42/kobo_firmware) (`ex_kobo_eink`, `kobo_wifi`, `fbink_nif`) and [`Spin42/buildroot-kobo`](https://github.com/Spin42/buildroot-kobo) keep Kobo's signed stock kernel intact (`CONFIG_MODULE_SIG` off) and add a 10-second touchscreen dual-boot via `init-nerves`. See [docs/prior-art.md](docs/prior-art.md) for the complete 5-way stack selector.

## Install the Kobo Agent Skill

- **Generic agent clients (`Claude Code`, `Codex`, `Gemini`, etc.):**
  ```sh
  npx skills add frdminc/kobo-linux-ai-skill
  ```
- **`djbclark-ade` multi-agent fleet:** Maintained alongside ADE in [`djbclark/djbclark-ade`](https://github.com/djbclark/djbclark-ade/tree/master/skills/kobo) and linked to every TUI (`claude`, `codex`, `gemini`, `pi`, `hermes`) via `~/src/djbclark-ade/bin/skill-everywhere kobo`.

## Quick Start

- **AI & Operator Guide:** Read [AGENTS.md](AGENTS.md) (`CLAUDE.md` symlinks to it) and [skills/kobo/SKILL.md](skills/kobo/SKILL.md).
- **Connect & Prepare a `6.0+` Kobo:** Follow [qa/SETUP.md](qa/SETUP.md) to back up `.kobo/` and `.adds/` over USB first, upgrade pre-`6.0` devices to `6.0.279225+`, configure stock OpenSSH key-only auth on port `22`, install `Nickelite` via `.kobo/Kobo.tgz`, verify digest-pinned `kobuild` (`:ro` source mount), and configure Tailscale (`--accept-dns=false`) and persistent `/mnt/onboard/.adds/` tooling.
- **Run QA & Smoke Checks:** See [qa/README.md](qa/README.md) and [qa/Justfile](qa/Justfile).

## Documentation & Layout

| Path | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | Coding-agent entry point, strict `6.0+` policy, Paseo/ADE rules, lint & verification gates ([CLAUDE.md](CLAUDE.md) links here) |
| [skills/kobo/SKILL.md](skills/kobo/SKILL.md) | Portable agent skill (`device-onboarding.md` + `ui-and-toolchains.md` references) |
| [docs/prior-art.md](docs/prior-art.md) | Clara Colour `kobo12` Linux hardware, `6.0+` Qt 6 / Chromium / `kobuild` / `Nickelite`, SSH/Tailscale, static tools & Paseo prior art |
| [qa/SETUP.md](qa/SETUP.md) | Self-contained Firmware `6.0.279225+` device onboarding, SSH/Tailscale setup, and smoke criteria |
| [qa/README.md](qa/README.md) | QA harness scope, SSH/HTTP transport rules, and HITL protocol |
| [qa/Justfile](qa/Justfile) | Recipes (`qa-doctor`, `qa-connect`, `qa-smoke`) for verifying local tooling and device reachability |
| [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md), [LICENSE](LICENSE) | Vulnerability reporting (`frdminc/kobo-linux-ai-skill`), contributor rules, and MIT license |
| [.github/CODEOWNERS](.github/CODEOWNERS), [.github/workflows/lint.yml](.github/workflows/lint.yml), [.github/workflows/gitleaks.yml](.github/workflows/gitleaks.yml) | Ownership and CI hygiene / secret-scanning workflows |
| [.gitignore](.gitignore), [.ignore](.ignore) | Excludes `/graft/` cache and per-client `graft init` artifacts while keeping `graft/` cards searchable |
