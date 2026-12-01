# kobo — Rakuten Kobo Interface & AI Agent Picklist Front-End

Software, device setup tooling, and a lightweight e-ink web front-end for interacting with the **Paseo** AI agent system and AI agent picklists from a **Rakuten Kobo** e-reader (connected into the `djbclark-ade` environment).

## Overview & Selected Architecture

Rakuten Kobo e-readers run embedded 32-bit ARMv7hf Linux (`armv7l`, BusyBox/glibc, proprietary Qt **Nickel** shell) — not Android (`adb`, Termux, and Shizuku do not exist on stock Kobos). After a full prior-art evaluation ([docs/prior-art.md](docs/prior-art.md)), this project targets:

1. **Host-side Paseo Bridge (`djbclark-ade`):** A local HTTP/Web service built on [`ade_paseo_client.py`](file:///Users/djbclark/src/djbclark-ade/bin/ade_paseo_client.py) and [`ade_send_guard.py`](file:///Users/djbclark/src/djbclark-ade/bin/ade_send_guard.py) that aggregates live Paseo agents, pending permission requests, and numbered multiple-choice picklists (`/steps` / ACP `elicitationForms` / future central-questions queues).
2. **Kobo E-Ink Web Front-End (`NickelMenu` Modal Browser):** Launched from a custom `NickelMenu` entry (`nickel_wifi:autoconnect` chained to `nickel_browser:modal:<url>`) using server-rendered HTML (`<form method="POST">`, optional ES5 `XMLHttpRequest`, high-contrast `#000`/`#fff` large tap targets, explicit **Submit** confirmation) compatible with both Firmware `4.x` (`QtWebKit`) and `5.x`/`6.x` (Chromium).
3. **Device Access & Companion Targets:** Stock OpenSSH (`.kobo/ssh-enabled`) or KOReader Dropbear (`:2222`) over Tailscale/LAN, with optional future `FBInk` / KOReader `.koplugin` companions.

## Quick Start

- **AI & Operator Guide:** Read [AGENTS.md](AGENTS.md) (`CLAUDE.md` symlinks to it) and the shared [`kobo` skill](file:///Users/djbclark/src/djbclark-ade/skills/kobo/SKILL.md).
- **Connect & Prepare a Kobo:** Follow [qa/SETUP.md](qa/SETUP.md) for USB backup, firmware `4.x` vs `6.x` verification, SSH key installation, Tailscale persistence, and `NickelMenu` modal setup.
- **Run QA & Smoke Checks:** See [qa/README.md](qa/README.md) and [qa/Justfile](qa/Justfile).

## Documentation & Layout

| Path | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | Coding-agent entry point, Paseo/ADE integration rules, lint & verification gates (`CLAUDE.md` links here) |
| [docs/prior-art.md](docs/prior-art.md) | Hardware, FW `4.x` vs `6.x`, SSH/Tailscale quirks, Kobo UI paradigms, and Paseo architecture notes |
| [qa/SETUP.md](qa/SETUP.md) | Self-contained Kobo device onboarding, SSH/Tailscale setup, and smoke criteria |
| [qa/README.md](qa/README.md) | QA harness scope, SSH/HTTP transport rules, and HITL protocol |
| [qa/Justfile](qa/Justfile) | Recipes (`qa-doctor`, `qa-connect`, `qa-smoke`) for verifying local tooling and device reachability |
| [.gitignore](.gitignore), [.ignore](.ignore) | Excludes `/graft/` cache and per-client `graft init` artifacts while keeping `graft/` cards searchable |
