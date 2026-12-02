# `kobo-linux-ai-skill` — Rakuten Kobo Firmware `6.0+` AI Skill, Dev Guide & Examples

An AI coding-agent skill (`skills/kobo/`), Firmware `6.0+` developer guide, and device QA scaffold for building, deploying, and debugging software on **Rakuten Kobo** e-readers running **Firmware `6.0+` (`6.0.279225+`)** — plus the home of our upcoming e-ink picklist UI for the [**Paseo**](https://github.com/frdminc/paseo) AI agent system.

> **Why this exists:** Most AI coding agents (and older search results) still generate broken advice for Kobo e-readers — telling you to use `adb`, `KoboRoot.tgz`, Qt 5 `NickelMenu`, `NickelTC`, `kobopatch`, Dropbear on port `2222`, or ES5 `QtWebKit` hacks. Firmware `6.0+` switched Kobo to **Qt 6.5.2**, **Chromium WebEngine**, **`.kobo/Kobo.tgz`**, **stock OpenSSH on port `22`**, and **full-`rootfs.img` OTAs**. Installing this skill teaches your AI assistant the real `6.0+` hardware, packaging, SSH, and toolchain rules so it stops breaking your device or wasting hours on obsolete guides.

> **Strict Target Policy (`6.0+` Only):** This repository strictly targets **Firmware `6.0+` (`6.0.279225+`, e.g., Clara Colour `kobo12`, Clara BW, Libra Colour)**. Always back up `.kobo/` and `.adds/` over USB first, then upgrade any pre-`6.0` device forward to `6.0.279225+` (on `5.18.270971` or `6.0.274403`, never roll back, factory reset, or sign out). Developing, testing, or maintaining fallbacks for deprecated `< 6.0` (`4.x` / `5.x`) firmware is out of scope.

---

## Quick Start: Install the Agent Skill

### 1. Any AI coding agent (`Claude Code`, `Codex`, `Gemini`, `Cursor`, etc.)

```sh
npx skills add frdminc/kobo-linux-ai-skill
```

Prefer to inspect or vendor it manually? Clone the repo and point your agent at [skills/kobo/SKILL.md](skills/kobo/SKILL.md) (which links to [device-onboarding.md](skills/kobo/references/device-onboarding.md) and [ui-and-toolchains.md](skills/kobo/references/ui-and-toolchains.md)).

### 2. `djbclark-ade` multi-agent fleet

Maintained alongside ADE in [`djbclark/djbclark-ade`](https://github.com/djbclark/djbclark-ade/tree/master/skills/kobo) and linked to every TUI (`claude`, `codex`, `gemini`, `pi`, `hermes`) via `~/src/djbclark-ade/bin/skill-everywhere kobo`.

---

## Example Prompts to Try with Your AI Agent

Once the `kobo` skill is installed, your agent automatically knows Kobo's ARMv7hf Linux environment, Firmware `6.0+` packaging traps, and verified toolchains. Try prompts like:

- **First-time device setup:**
  > "Walk me through backing up my Kobo Clara Colour over USB, checking that it's on Firmware 6.0.279225+, configuring `Kobo eReader.conf`, and enabling key-only stock OpenSSH on port 22."
- **Pick the right architecture:**
  > "I want to show my Home Assistant dashboard on a Kobo running Firmware 6.0+ without leaving Nickel. Which stack should I use, and how do I wire it into `Nickelite`?"
- **Build an e-ink companion web UI:**
  > "Create a small server-rendered HTML `<form method="POST">` dashboard optimized for Kobo's 6.0+ Chromium modal browser with stark `#000`/`#fff` styling, >=48px tap targets, and no auto-submit on tap."
- **Cross-compile a native Qt 6 plugin:**
  > "Scaffold a Qt 6 CMake `NickelHook` plugin for Kobo 6.0+ using a digest-pinned `kobuild` container (`:ro` source mount) and package it safely as `.kobo/Kobo.tgz` without leaving stray `.so` files in `imageformats/`."
- **Deploy a static Go/Rust binary that survives OTAs:**
  > "Build a static ARMv7hf Go utility for my Kobo, transfer it over stock OpenSSH stdin, keep the persistent copy in `/mnt/onboard/.adds/`, and explain how to restore `/etc/ssl/certs/ca-certificates.crt` after a 6.0+ OTA."
- **Explore a dedicated Elixir/Linux appliance:**
  > "How does `Spin42/kobo_firmware` (Elixir Nerves `pivot_root` dual-boot) work on Clara Colour `kobo12` without flashing the signed kernel, and what 6.0+ OTA and bootcount caveats do I need to handle?"

---

## Choose Your `6.0+` Stack at a Glance

Kobo e-readers run **32-bit ARMv7hf Linux (`armv7l`, BusyBox + `glibc 2.35`, Qt 6 Nickel shell as `root`)** — not Android. Pick the lightest stack that fits what you're building (full 5-way comparison in [docs/prior-art.md](docs/prior-art.md)):

| If you want to build… | Recommended `6.0+` Stack | Why it works well |
|---|---|---|
| **Interactive companion UI / AI picklists alongside reading** | [`Nickelite`](https://github.com/open-source-arena/Nickelite) modal browser (`nickel_browser:modal:<url>`) + host HTTP server | Zero cross-compiling; runs on `6.0+` Chromium WebEngine; server-rendered HTML + `<form method="POST">` needs zero JS |
| **Native Nickel menus, overlays, or shell hooks** | Qt 6 C++ `NickelHook` plugin built with digest-pinned [`kobuild`](https://github.com/nicoverbruggen/kobuild) + `.kobo/Kobo.tgz` + [`NickelModManager`](https://github.com/nicoverbruggen/NickelModManager) | Native Qt 6.5.2 UI, soft-keyboard support, QEMU+VNC tests, and automatic OTA mod restore |
| **Reading-session plugins or a pocket terminal** | [`KOReader`](https://github.com/koreader/koreader) (`koreader-kobov5` `v2026.07+`) LuaJIT `.koplugin` in `/mnt/onboard/.adds/koreader` | Survives `6.0+` OTAs, includes a built-in Terminal emulator and `hotspot.koplugin` (exit via `Exit -> Reboot device` on `6.0.279225`) |
| **Headless daemon, CLI utility, or `/dev/fb0` tool** | Static Go or Rust (`armv7-unknown-linux-musleabihf`) + [`FBInk`](https://github.com/NiLuJe/FBInk) / [`efbpad`](https://github.com/enthdegree/efbpad) | Tiny RAM footprint; store persistent copies in `/mnt/onboard/.adds/` and stage executables to ext4 `/opt/bin/` (`chmod 755`) |
| **Dedicated Elixir/OTP kiosk or full custom Buildroot Linux** | [`Spin42/kobo_firmware`](https://github.com/Spin42/kobo_firmware) or [`Spin42/buildroot-kobo`](https://github.com/Spin42/buildroot-kobo) (`pivot_root` dual-boot) | Keeps Kobo's signed stock `4.9.77` kernel intact with a 10-second touchscreen dual-boot back to stock Nickel (experimental; observe OTA reinstall & 4-boot `bootcount-ctl reset`) |

---

## Hands-On Examples

### Example 1: Connect over Stock OpenSSH (`6.0+` Port `22`)

On Firmware `6.0+`, create an empty `/Volumes/KOBOeReader/.kobo/ssh-enabled` file over USB (after backing up `.kobo/` and `.adds/`), eject, reboot, and log in interactively once (`ssh root@<kobo-ip>`) to set your root password.

Two `6.0+` quirks trip up almost everyone on day one:
1. Stock `sshd_config` sets `ForceCommand /etc/ssh/initial_ssh_setup.sh`, which breaks `ssh root@ip "cmd"`, `scp`, `sftp`, and `ssh-copy-id`. **Pipe commands over `stdin` instead.**
2. `root`'s home directory in `/etc/passwd` is `/`, so authorized keys live at **`/.ssh/authorized_keys`** (not `/root/.ssh/authorized_keys`).

```sh
# 1. Verify kernel, storage, and 6.0+ build over non-interactive stdin SSH
printf '%s\n' 'uname -a; cat /etc/kobo-version 2>/dev/null || cat /mnt/onboard/.kobo/version' \
  | ssh root@<kobo-ip>

# 2. Install your SSH public key to /.ssh/authorized_keys (then harden sshd_config to key-only)
PUBKEY="$(cat ~/.ssh/id_ed25519.pub)"
printf 'mkdir -p /.ssh && chmod 700 /.ssh && printf "%%s\n" %q >> /.ssh/authorized_keys && chmod 600 /.ssh/authorized_keys && sort -u /.ssh/authorized_keys -o /.ssh/authorized_keys\n' "$PUBKEY" \
  | ssh root@<kobo-ip>
```

See [qa/SETUP.md](qa/SETUP.md) and [skills/kobo/references/device-onboarding.md](skills/kobo/references/device-onboarding.md) for key-only `sshd_config` hardening, `base64` file transfers, CA certificates (`/etc/ssl/certs/ca-certificates.crt`), and Tailscale (`--accept-dns=false`) persistence across `6.0+` OTAs.

### Example 2: Open a Local Host Web App Inside `Nickelite`

After installing [`open-source-arena/Nickelite`](https://github.com/open-source-arena/Nickelite) via `.kobo/Kobo.tgz` (matching your exact `6.0.x` firmware version), expose a loopback-only web service on your laptop over a reverse SSH tunnel — no unauthenticated LAN port required:

```sh
# Forward Kobo's localhost:8787 to your host's localhost:8787
ssh -N -R 127.0.0.1:8787:127.0.0.1:8787 root@<kobo-ip>
```

Then add a menu entry at `/Volumes/KOBOeReader/.adds/nm/my-app` (Unix LF line endings):

```text
menu_item :main    :My E-Ink App :nickel_wifi:autoconnect
  chain_success                  :nickel_browser:modal:http://127.0.0.1:8787/
menu_item :browser :Reload       :nickel_browser:modal:http://127.0.0.1:8787/
menu_item :browser :Quit Browser :nickel_misc:home
```

Design your pages around stark `#000` on `#fff`, 2–3px solid borders, >=48px touch targets, server-rendered `<form method="POST">`, and an explicit **Submit** button (see the complete HTML template in [skills/kobo/references/ui-and-toolchains.md](skills/kobo/references/ui-and-toolchains.md)).

### Example 3: Cross-Compile for `6.0+` (Static Go or Qt 6 `kobuild`)

**Static ARMv7hf Go CLI (runs from `/opt/bin/`, persisted in `/mnt/onboard/.adds/`):**

```sh
CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=7 go build -ldflags="-s -w" -o my-kobo-tool ./cmd/my-kobo-tool
file my-kobo-tool
# ELF 32-bit LSB executable, ARM, EABI5 version 1 (SYSV), statically linked
```

**Native Qt 6 C++ `NickelHook` plugin (using a provenance-audited, digest-pinned `kobuild` image):**

```sh
KOBUILD_IMAGE="ghcr.io/nicoverbruggen/kobuild@sha256:<audited-64-hex-digest>"
mkdir -p build/nickel-qt6
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PWD:/src:ro" \
  -v "$PWD/build/nickel-qt6:/build" \
  "$KOBUILD_IMAGE" \
  sh -c 'cmake -S /src -B /build -G Ninja && cmake --build /build'
file build/nickel-qt6/*.so
# ELF 32-bit LSB shared object, ARM, EABI5 ...
```

Package Qt 6 plugins as **`.kobo/Kobo.tgz`** (never `KoboRoot.tgz`), never leave backup or partial `.so` files in `/usr/local/Kobo/imageformats/` (Qt 6 auto-loads every `.so` there), and keep persistent files under `/mnt/onboard/.adds/` because `6.0+` OTAs replace the full `rootfs.img`.

### Example 4: Verify Your Host & Kobo with the Built-In QA Harness

```sh
# Check local host dependencies (ssh, python3, just)
just -f qa/Justfile qa-doctor

# Probe a Firmware 6.0+ Kobo over stdin-safe stock OpenSSH (port 22)
just -f qa/Justfile qa-connect <kobo-ip-or-tailscale-host>

# Verify both host and Kobo can reach your e-ink web endpoint
just -f qa/Justfile qa-smoke <kobo-ip-or-tailscale-host> http://127.0.0.1:8787/
```

---

## Project Status & Paseo E-Ink Picklists Roadmap

- **Ready today:** Portable `kobo` agent skill ([skills/kobo/SKILL.md](skills/kobo/SKILL.md)), Firmware `6.0+` hardware & prior-art synthesis ([docs/prior-art.md](docs/prior-art.md)), step-by-step onboarding guide ([qa/SETUP.md](qa/SETUP.md)), and `qa/Justfile` smoke harness.
- **Next up:** A lightweight host-side bridge for [**Paseo**](https://github.com/frdminc/paseo) (reusing [`djbclark-ade`](https://github.com/djbclark/djbclark-ade) primitives) and an e-ink web front-end rendered in `Nickelite`'s modal browser for approving AI agent permissions and answering numbered multiple-choice prompts (`/steps` / ACP `elicitationForms`) from a Kobo e-reader.

---

## Contributing — Pull Requests Welcome!

PRs, real-device reports, and issue discussions are gratefully accepted! Especially helpful contributions:

- **Device & firmware coverage:** Verifying steps and quirks on additional `6.0+` hardware (Clara BW, Libra Colour, Elipsa/Sage models as they receive `6.0+`) or new `6.0.x` OTA builds.
- **Skill & reference improvements:** Clearer `Nickelite`, `NickelModManager`, `kobuild`, `KOReader` (`koreader-kobov5`), `FBInk`, Tailscale, or `Spin42/kobo_firmware` recipes and gotchas.
- **Examples & QA checks:** Additional runnable examples, headless e-ink UI tests, or work on the Paseo e-ink picklist web UI.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR (summary: strictly Firmware `6.0+`, no secrets or personal IPs, keep `skills/kobo/` free of symlinks and local user paths, and run `just -f qa/Justfile qa-doctor`).

---

## Repository Map

| Path | Purpose |
|---|---|
| [skills/kobo/SKILL.md](skills/kobo/SKILL.md) | Portable AI coding-agent skill (with [device-onboarding.md](skills/kobo/references/device-onboarding.md) & [ui-and-toolchains.md](skills/kobo/references/ui-and-toolchains.md)) |
| [docs/prior-art.md](docs/prior-art.md) | Hardware ground truth (`kobo12`), `6.0+` vs `< 6.0` breakdown, 5-way stack comparison, and Paseo architecture |
| [qa/SETUP.md](qa/SETUP.md) | Step-by-step Firmware `6.0.279225+` backup, upgrade, OpenSSH, `Nickelite`, `kobuild`, and Tailscale onboarding |
| [qa/README.md](qa/README.md) & [qa/Justfile](qa/Justfile) | QA harness rules and runnable recipes (`qa-doctor`, `qa-connect`, `qa-smoke`) |
| [AGENTS.md](AGENTS.md) | Coding-agent project instructions, strict `6.0+` policy, and lint/verification gates ([CLAUDE.md](CLAUDE.md) links here) |
| [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md), [LICENSE](LICENSE) | Contributor workflow, security reporting, and MIT license |
| [.github/CODEOWNERS](.github/CODEOWNERS), [.github/workflows/lint.yml](.github/workflows/lint.yml), [.github/workflows/gitleaks.yml](.github/workflows/gitleaks.yml) | Ownership, repo/link hygiene CI, and secret-scanning workflows |
