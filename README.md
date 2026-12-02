# `kobo-linux-ai-skill` — Rakuten Kobo AI Skill & Paseo Picklist Front-End

Software, AI coding-agent skill (`skills/kobo/`), device setup tooling, and an e-ink web front-end & Firmware `6.x` toolchain guide for interacting with the [**Paseo**](https://github.com/frdminc/paseo) AI agent system and AI agent picklists from a **Rakuten Kobo** e-reader (integrated with [`djbclark-ade`](https://github.com/djbclark/djbclark-ade)).

> **Status:** The portable Kobo developer skill (`skills/kobo/`), Firmware `6.x` / `4.x` prior-art synthesis (`docs/prior-art.md`), and device QA scaffold (`qa/`) are ready. The host Paseo HTTP bridge and Kobo e-ink picklist UI server are planned and not built yet.

## Overview & Selected Architecture

Rakuten Kobo e-readers run embedded 32-bit ARMv7hf Linux (`armv7l`, BusyBox/glibc, proprietary Qt **Nickel** shell) — not Android (`adb`, Termux, and Shizuku do not exist on stock Kobos). After a full prior-art evaluation ([docs/prior-art.md](docs/prior-art.md)), this project targets **Firmware `6.x` (`6.0.279225+`, Clara Colour `kobo12`)** as its primary runtime while preserving legacy **Firmware `4.x`** compatibility:

1. **Host-side Paseo Bridge (`djbclark-ade`):** A local HTTP/Web service built on [`ade_paseo_client.py`](https://github.com/djbclark/djbclark-ade/blob/master/bin/ade_paseo_client.py) and [`ade_send_guard.py`](https://github.com/djbclark/djbclark-ade/blob/master/bin/ade_send_guard.py) that aggregates live Paseo agents, pending permission requests, and numbered multiple-choice picklists (`/steps` / ACP `elicitationForms`).
2. **Kobo E-Ink Web Front-End (`Nickelite` / `NickelMenu` Modal Browser):** Launched from a menu entry (`nickel_wifi:autoconnect` chained to `nickel_browser:modal:http://127.0.0.1:8787/` over a reverse SSH tunnel, Tailscale Serve, or an authenticated proxy) using server-rendered HTML (`<form method="POST">`, optional ES5 `XMLHttpRequest`, high-contrast `#000`/`#fff` large tap targets, explicit **Submit** confirmation) compatible with both Firmware `6.x` (Chromium WebEngine) and legacy `4.x` (`QtWebKit`).
3. **Native `6.x` Qt 6 Plugins & Persistent `/mnt/onboard/.adds/` Companions:** Cross-compile native Qt 6 shell UI hooks cleanly via [`nicoverbruggen/kobuild`](https://github.com/nicoverbruggen/kobuild) (`kobuild:nickel-qt6` / `kobuild:qt6`), package with `.kobo/Kobo.tgz` for [`open-source-arena/Nickelite`](https://github.com/open-source-arena/Nickelite) / [`nicoverbruggen/NickelModManager`](https://github.com/nicoverbruggen/NickelModManager), or deploy headless `armv7l` binaries (`FBInk`, Go/Rust) and `KOReader` (`koreader-kobov5`) under `/mnt/onboard/.adds/` to survive `6.x` full-rootfs OTA updates.

## Install the Kobo Agent Skill

- **Generic agent clients (`Claude Code`, `Codex`, `Gemini`, etc.):**
  ```sh
  npx skills add frdminc/kobo-linux-ai-skill
  ```
- **`djbclark-ade` multi-agent fleet:** Maintained alongside ADE in [`djbclark/djbclark-ade`](https://github.com/djbclark/djbclark-ade/tree/master/skills/kobo) and linked to every TUI (`claude`, `codex`, `gemini`, `pi`, `hermes`) via `~/src/djbclark-ade/bin/skill-everywhere kobo`.

## Quick Start

- **AI & Operator Guide:** Read [AGENTS.md](AGENTS.md) (`CLAUDE.md` symlinks to it) and [skills/kobo/SKILL.md](skills/kobo/SKILL.md).
- **Connect & Prepare a Kobo (`6.x` / `4.x`):** Follow [qa/SETUP.md](qa/SETUP.md) for Firmware `6.0.279225+` upgrade, USB backup, stock SSH key-only hardening, `Nickelite` + `.kobo/Kobo.tgz` setup, `kobuild:nickel-qt6` verification, and Tailscale persistence.
- **Run QA & Smoke Checks:** See [qa/README.md](qa/README.md) and [qa/Justfile](qa/Justfile).

## Documentation & Layout

| Path | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | Coding-agent entry point, Paseo/ADE integration rules, lint & verification gates ([CLAUDE.md](CLAUDE.md) links here) |
| [skills/kobo/SKILL.md](skills/kobo/SKILL.md) | Portable agent skill (`device-onboarding.md` + `ui-and-toolchains.md` references) |
| [docs/prior-art.md](docs/prior-art.md) | Hardware, FW `6.x` (Qt 6 / `kobuild` / `Nickelite`) vs `4.x`, SSH/Tailscale quirks, Kobo UI paradigms, and Paseo notes |
| [qa/SETUP.md](qa/SETUP.md) | Self-contained Kobo `6.x` & legacy `4.x` device onboarding, SSH/Tailscale setup, and smoke criteria |
| [qa/README.md](qa/README.md) | QA harness scope, SSH/HTTP transport rules, and HITL protocol |
| [qa/Justfile](qa/Justfile) | Recipes (`qa-doctor`, `qa-connect`, `qa-smoke`) for verifying local tooling and device reachability |
| [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md), [LICENSE](LICENSE) | Vulnerability reporting (`frdminc/kobo-linux-ai-skill`), contributor rules, and MIT license |
| [.github/CODEOWNERS](.github/CODEOWNERS), [.github/workflows/lint.yml](.github/workflows/lint.yml), [.github/workflows/gitleaks.yml](.github/workflows/gitleaks.yml) | Ownership and CI hygiene / secret-scanning workflows |
| [.gitignore](.gitignore), [.ignore](.ignore) | Excludes `/graft/` cache and per-client `graft init` artifacts while keeping `graft/` cards searchable |
