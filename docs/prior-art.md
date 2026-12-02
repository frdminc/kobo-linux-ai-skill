# Rakuten Kobo Development & Paseo Picklist Prior Art (Firmware `6.0+` Only)

Snapshot date: **2026-12-01**. Synthesizes verified hardware, **Firmware `6.0+` (`6.0.279225+`, Clara Colour `kobo12`)** Qt 6 / Chromium WebEngine, `kobuild`, `Nickelite`, `NickelModManager`, `KOReader`, `FBInk`, static Linux userland tools, and `djbclark-ade` / Paseo integration findings. **Legacy `< 6.0` (`4.x` / `5.x`) targets and fallbacks are strictly prohibited.**

---

## 1. Hardware & OS Ground Truth (Clara Colour `kobo12`)

1. **Not Android.** Stock Kobo e-readers run embedded 32-bit ARMv7hf Linux (`armv7l`, NEONv1) with a BusyBox + glibc userland and Kobo's proprietary Qt **Nickel** shell (`/usr/local/Kobo/nickel` + `libnickel.so.1.0.0`) running largely as `root`. There is **no `adb`**, no Android `AccessibilityService`, no Shizuku, no Termux, and no Doze mode. See local fleet research in [`research-kob.md`](https://github.com/djbclark/site-djbclark/blob/master/docs/plans/new-devices-2026-11-20/research-kob.md) and [`research-kob-android-conversion.md`](https://github.com/djbclark/site-djbclark/blob/master/docs/plans/new-devices-2026-11-20/research-kob-android-conversion.md).
2. **Modern MediaTek SoC details (Clara Colour N367B `kobo12` / Clara BW `N365` / Libra Colour):** MediaTek MT8113t-class SoC, Linux 4.9.77 kernel (`CONFIG_ANDROID=y` / binder built in, modules loadable with `CONFIG_MODULE_SIG` off), ~506–512 MiB RAM, 16 GB soldered eMMC (`userdata` FAT32 mounted at `/mnt/onboard`, visible as `KOBOeReader` over USB). GPL kernel/U-Boot/Wi-Fi sources live at [kobolabs/Kobo-Reader](https://github.com/kobolabs/Kobo-Reader).
3. **Why InkBox OS / postmarketOS cannot boot (and why stock Linux wins):** UART teardowns confirm signature-verified boot (`fit_verify_configed_sign`, `CONFIG_FIT_SIGNATURE=y`), soldered eMMC without a removable internal microSD card, and Kaleido 3 color waveforms tightly coupled to Kobo's proprietary kernel/userspace drivers. **Never flash boot partitions or attempt alternative OS/kernel replacements** — stock `6.0+` OS already gives full `root` ARMv7hf Linux over SSH, keeping the device unbrickable while running `Nickelite`, `NickelModManager`, `KOReader` (`koreader-kobov5`), `FBInk`, `efbpad`, static Go/Rust binaries, and web UIs under `/mnt/onboard/.adds/` or `.kobo/Kobo.tgz`.

---

## 2. Exclusive Target: Firmware `6.0+` (`6.0.279225+`) & Prohibited `< 6.0` Workflows

Developing directly against **Firmware `6.0+` (`6.0.279225+`, Clara Colour `kobo12`)** is mandatory because Kobo replaced Qt 5 / `QtWebKit` and delta `/usr/local` updates with Qt 6 / Chromium and full-`rootfs.img` OTAs:

| Component | Firmware `6.0+` (`6.0.279225+`, Exclusive Target) | Prohibited `< 6.0` (`4.x` / `5.x`) Legacy |
|---|---|---|
| **GUI & Web Engine** | **Yocto + Qt 6.5.2** (`CMake` / C++17+, RHI graphics, GCC 11.5.0, `glibc 2.35`, `PT_GNU_RELRO` + `DT_BIND_NOW` on `libnickel.so`) + **Chromium** WebEngine | Qt 5 (`qmake` / C++11) + `QtWebKit` (prohibited) |
| **Update Archive** | **`.kobo/Kobo.tgz`** (extracts into `/usr/local/Kobo/` plugins; full OS updates use Zstd ext4 `update.tar`) | `.kobo/KoboRoot.tgz` (ignored on `6.0+`; prohibited) |
| **OTA Update Behavior** | **Full `rootfs.img` replacement** wipes `/usr/local/Kobo/`, `/etc/`, and `/opt/`, while `/mnt/onboard/.adds/` persists | Delta `/usr/local` preservation (obsolete) |
| **Plugin Auto-Loading** | Qt 6 auto-loads **every `.so`** in `/usr/local/Kobo/imageformats/` — failsafe files go one level up in `/usr/local/Kobo/` (`libnm.so.failsafe`) | Explicit `libnm.so` / `NickelHook` `4.x` load |
| **Menu / Mod Layer** | [`open-source-arena/Nickelite`](https://github.com/open-source-arena/Nickelite) (`Kobo.tgz`), [`nicoverbruggen/NickelModManager`](https://github.com/nicoverbruggen/NickelModManager) (`More > Manage Mods`, OTA restore) | Qt 5 `NickelMenu` `v0.6.0`, `kobopatch` (prohibited) |
| **Cross-Compile SDK** | [`nicoverbruggen/kobuild`](https://github.com/nicoverbruggen/kobuild) (`ghcr.io/nicoverbruggen/kobuild:nickel-qt6` / `kobuild:qt6` alias + QEMU ARM harness) | `NickelTC` / `kobuild:nickel-qt5` (prohibited) |
| **`KOReader` & Data Safety** | `koreader-kobov5-*.zip` (`v2026.07+`; built-in SSH unsupported; exit via `Exit -> Reboot device` on `6.0.279225`); `bootcount-ctl reset` within 4 non-Nickel boots. Upgrade `5.18.270971` / `6.0.274403` forward to `6.0.279225+` without rolling back, factory resetting, or signing out ([Kobo support](https://help.kobo.com/hc/en-us/articles/43753873356055-Missing-books-reading-stats-or-notes-after-Kobo-software-update)) | One-click `4.x` bundle & Dropbear `:2222` (prohibited) |

**Critical `6.0+` Packaging & Feature Rules:**
1. **Archive name (`.kobo/Kobo.tgz`):** Firmware `6.0+` ignores `KoboRoot.tgz`. Package hooks strictly as `.kobo/Kobo.tgz`, and never stage `.kobo/Kobo.tgz` alongside `.kobo/update.tar` (optional stage1 `KFMon`).
2. **Never leave stray `.so` files in `/usr/local/Kobo/imageformats/`:** Qt 6's imageformat plugin loader loads *every* shared library there on startup — no backup `.so` copies, `.old` shared objects, or half-written binaries inside `imageformats/`.
3. **Keep payloads in `/mnt/onboard/.adds/`:** Because `6.0+` OTAs flash a full `rootfs.img`, use `Kobo.tgz` strictly as the thin hook/symlink shim and store binaries, configs, and scripts on `/mnt/onboard/.adds/` (optionally paired with `NickelModManager`'s auto-restore).
4. **`Nickelite` `6.0.279225` feature parity ([feature matrix](https://github.com/open-source-arena/Nickelite/blob/main/docs/feature-matrix.md)):** Working actions include `cmd_spawn`, `cmd_output`, `nickel_browser:modal` (+ CSS injection), `nickel_wifi`, `nickel_setting:dark_mode`, `nickel_screenshot:capture`, `kfmon`, and `.adds/nickelite/tab.ini` short-tap override. `nickel_extras` games/sketchpad (`ExtrasPluginLoader::loadPlugin`), legacy Qt 5 Bluetooth actions, and Pocket/Reading Life return unsupported errors on Qt 6.

---

## 3. Developer Onboarding & Device Connectivity (`6.0+`)

1. **Mandatory Upgrade & Pre-Mod USB Backup:** On Clara Colour (`kobo12`), update to `6.0.279225+` (`More > Settings > Device information > Check for updates` or sideload the `kobo12` `6.0+` update ZIP), connect via USB, tap **Connect** to mount `KOBOeReader` (`/mnt/onboard`), back up `.kobo/` and `.adds/` to the Mac, always use Unix LF line endings, and safely eject before unplugging.
2. **Hidden Developer Mode (`devmodeon`) & `Kobo eReader.conf`:**
   - Typing `devmodeon` in the Nickel home search bar (Annotations) reveals `More > Settings > Device information > Developer options` (Kaleido 3 CFA modes, syslog dump to `.kobo/`; disable with `devmodeoff`). See [uwuu.ca Nickel options](https://uwuu.ca/kobo/guide/nickel-options/) and [MobileRead Kobo Configuration Options](https://wiki.mobileread.com/wiki/Kobo_Configuration_Options).
   - Crucial `.kobo/Kobo/Kobo eReader.conf` keys:
     - `[FeatureSettings] ExcludeSyncFolders=(\\.(?!kobo|adobe).+|([^.][^/]*/)+\\..+)` — prevents Nickel from indexing `.adds/` assets/icons as books.
     - `[DeveloperSettings] ForceWifiOn=true` — keeps Wi-Fi alive while awake (heavy battery impact).
     - `[DeveloperSettings] AutoUsbGadget=true` — auto-mounts USB mass storage even if the screen is unresponsive.
     - **Trap:** `[FeatureSettings] FullScreenBrowser=true` removes browser exit chrome with no way to leave without rebooting; use `Nickelite`'s `nickel_browser:modal:<url>` instead.
3. **Stock OpenSSH (`6.0+` Port `22` Only — no KOReader `:2222`):**
   - Create empty `.kobo/ssh-enabled` (renaming `.kobo/ssh-disabled` if present), eject, reboot, and `ssh root@<ip>` (first interactive login sets root password; store via `sudo-secretspec`, never in git; confirm `uname -a` and `/etc/kobo-version`). **Four critical quirks** verified in [kobo-netbird](https://github.com/koinsaari/kobo-netbird) and community reports:
     1. `/etc/ssh/sshd_config` sets `Match User root ... ForceCommand /etc/ssh/initial_ssh_setup.sh`, breaking `ssh root@ip cmd`, `scp`, and `sftp`: pipe commands over stdin (`printf '%s\n' 'uname -a' | ssh root@ip`) and transfer files via `base64` heredoc into `/mnt/onboard/.adds/`.
     2. `root`'s home in `/etc/passwd` is `/`, so relative `AuthorizedKeysFile .ssh/authorized_keys` reads `//.ssh/authorized_keys` (NOT `/root/.ssh/authorized_keys`).
     3. `ssh-copy-id` fails under BusyBox `sh`; append the public key to `/.ssh/authorized_keys` over stdin.
     4. Once key-based `ssh -o BatchMode=yes` succeeds over stdin, harden `/etc/ssh/sshd_config` (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`, verify with `sshd -t` and `sshd -T`), keeping an idempotent re-apply script because `6.0+` full-rootfs OTAs overwrite `/etc/ssh/sshd_config`.
   - KOReader's built-in Dropbear SSH server is unsupported on `5.x`/`6.x` ([KOReader SSH wiki](https://github.com/koreader/koreader/wiki/SSH)) and prohibited.
4. **Tailscale, TLS CAs, Static Linux Userland, & MTK Quirks:**
   - **Tailscale options:** [koreader-tailscale](https://github.com/victoria-riley-barnett/koreader-tailscale) (`tailscale.koplugin`, runs while KOReader is open) or a boot-time static binary in `/mnt/onboard/.adds/` started from `/etc/init.d/rcS` via `nohup setsid` (see [videah/kobo-tailscale](https://github.com/videah/kobo-tailscale)). Run **`tailscale set --accept-dns=false`** so Tailscale does not clobber Kobo's `/etc/resolv.conf`.
   - **Static userland bundles (`KoboStuff`, `efbpad`) on `6.0+`:** Upstream [`KoboStuff`](https://www.mobileread.com/forums/showthread.php?t=254214) (`rsync`, `htop`, `tmux`, `zsh`, `vim`/`nano`, `curl`, `jq`, `fbgrab`, `fbink`) and [`enthdegree/efbpad`](https://github.com/enthdegree/efbpad) (framebuffer terminal reading `/dev/input/event*` with BLE keyboards paired via `bluetoothctl`) package legacy `KoboRoot.tgz` archives for `4.x`. **Never drop `KoboRoot.tgz` into `.kobo/` on `6.0+`** — extract static `armv7l` binaries on the Mac/host and place them inside `/mnt/onboard/.adds/`.
   - **`tmpfs`, `rootfs.img` OTAs, & missing CAs:** `/var/lib`, `/var/log`, and `/var/run` are ephemeral `tmpfs` rebuilt every boot, and `6.0+` OTAs overwrite `/` (`/etc/`, `/opt/`, `/etc/ssl/`). Install `/etc/ssl/certs/ca-certificates.crt` (stock firmware ships **no root CA bundle**), store binaries/scripts/configs under `/mnt/onboard/.adds/`, keep ext4 Unix-socket runtime dirs under `/opt` or `/etc` via an idempotent post-OTA re-seed script, and run `sync` before rebooting.
   - **Sleep, `KOReader`, & MTK Wi-Fi hardware quirks:** Nickel powers Wi-Fi down on sleep (`disable-wifi.sh`); MTK Kobos can freeze on suspend while plugged into a charger (`KOReader` explicitly blocks suspend on charger); MTK `wmt_loader`/`wmt_launcher` may require Nickel to toggle Wi-Fi once after boot ([koreader#16222](https://github.com/koreader/koreader/issues/16222)) and `wpa_supplicant` can wedge on wake ([koreader#16046](https://github.com/koreader/koreader/issues/16046)). Use `koreader-kobov5` + `hotspot.koplugin` ([MobileRead `t=376001`](https://www.mobileread.com/forums/showthread.php?t=376001)) if AP mode or KOReader's Terminal emulator is needed, and on `6.0.279225` exit KOReader via **`Exit -> Reboot device`** (`Exit -> Exit` can freeze on boot animation). In `Nickelite`, `nickel_wifi:autoconnect` starts asynchronously without waiting for DHCP before `chain_success` (tap `Reload` once associated, or serve a retry page).

---

## 4. Kobo UI & Active `6.0+` Application Paradigms Compared

| Approach | Ecosystem / Active `6.0+` Tools | Pros | Cons & Constraints | Fit for Paseo Picklists |
|---|---|---|---|---|
| **1. `Nickelite` Modal Browser + Host HTTP Server** | [`open-source-arena/Nickelite`](https://github.com/open-source-arena/Nickelite), `nickel_browser:modal:<url>`, Chromium WebEngine | Zero native cross-compilation; runs inside stock Nickel alongside reading; `modal:` keeps Close affordance; modern Chromium | Requires Wi-Fi + reverse SSH tunnel (`ssh -R`), Tailscale Serve, or authenticated LAN proxy to Mac host | **Primary choice for Paseo Picklists** — fast iteration, `<form method="POST">` works with zero JS, enhanced cleanly in Chromium |
| **2. Native `6.0+` Qt 6 C++ Shell Plugins & Apps** | [`nicoverbruggen/kobuild`](https://github.com/nicoverbruggen/kobuild) (`nickel-qt6` / `qt6`), `Nickelite`, [`nicoverbruggen/NickelModManager`](https://github.com/nicoverbruggen/NickelModManager), [`nicoverbruggen/kobalt`](https://github.com/nicoverbruggen/kobalt) | Full native Qt 6 (`CMake` / C++17+) shell UI, Kobo soft keyboard hooks from Qt 6 widgets (`Nickelite`), QEMU ARM + VNC simulator tests, OTA auto-restore (`NickelModManager`) | Private `libnickel.so` symbols still require per-OTA verification; `.kobo/Kobo.tgz` + `imageformats/` rules must be respected | **Primary choice for native `6.0+` shell GUI plugins** |
| **3. `KOReader` (`koreader-kobov5`) Plugin (`.koplugin`)** | LuaJIT + `koreader` UI widgets (`koreader-kobov5`), Terminal emulator, `hotspot.koplugin`, [koassistant.koplugin](https://github.com/zeeyado/koassistant.koplugin) | Direct Linux framebuffer/input stack in `/mnt/onboard/.adds/` — immune to Qt 6 API churn & `6.0+` OTAs | Only active while inside KOReader; exit via `Reboot device` on `6.0.279225` | **Optional companion** for KOReader & on-device terminal sessions |
| **4. Framebuffer / Headless `armv7l` Services (`FBInk` / `efbpad` / Go / Rust)** | [NiLuJe/FBInk](https://github.com/NiLuJe/FBInk) (Kaleido 3 RGBA), [go-fbink-v2](https://github.com/shermp/go-fbink-v2), [fbink-rs](https://github.com/sublipri/fbink-rs), [enthdegree/efbpad](https://github.com/enthdegree/efbpad), [Plato](https://github.com/baskerville/plato) | Survives `6.0+` OTAs inside `/mnt/onboard/.adds/`, tiny RAM footprint, direct `/dev/fb0` + `libevdev` + Kaleido 3 color | Conflicts with live Nickel screen updates unless standalone | Best for background daemons, `efbpad` terminal, CLI helpers, or dedicated dashboards |

---

## 5. Paseo & `djbclark-ade` Integration Architecture

1. **Host-side Paseo bridge (on the Mac, reusing `djbclark-ade`):**
   - Connect to the Paseo daemon using [`ade_paseo_client.py`](https://github.com/djbclark/djbclark-ade/blob/master/bin/ade_paseo_client.py) (`PaseoClient`, `McpClient`, `WsClient`; note `PaseoClient().mcp` is a property exposing `McpClient` for loopback HTTP/Unix MCP prompt sending) and [`ade_send_guard.py`](https://github.com/djbclark/djbclark-ade/blob/master/bin/ade_send_guard.py) instead of re-implementing daemon discovery, auth, or archived-agent protections.
   - Surface pending decisions and picklists cleanly:
     - Native permission prompts (`list_pending_permissions` / `respond_to_permission`).
     - Structured `/steps` / ACP `elicitationForms` multiple-choice items (`1. <recommended> ...`, `2. ...`, optional free-text "Other") matching [`skills/steps/SKILL.md`](https://github.com/djbclark/djbclark-ade/blob/master/skills/steps/SKILL.md) and the central non-blocking invariants in [`docs/central-questions-plan.md`](https://github.com/djbclark/djbclark-ade/blob/master/docs/central-questions-plan.md).
2. **E-Ink Picklist Web UX Rules (`6.0+` Chromium WebEngine + Accidental-Tap Safe):**
   - **Plain server-rendered HTML + `<form method="POST">` baseline** with optional clean progressive JS supported by Chromium (no `QtWebKit` ES5 compromises needed).
   - **High contrast & crisp tap targets:** Pure `#000` on `#fff` (2–3px solid borders, zero gradients/animations/shadows that ghost on Kaleido 3 / e-ink), >=48px button height, **pagination** instead of scrollbars, **never auto-submit on radio tap** — require an explicit **Submit** button plus an opaque idempotency token (`requestId` / `decisionRevision`) so slow e-ink taps never double-submit.
   - **Safety:** Escape all agent/PR/prompt text as inert data (no raw HTML/Markdown execution), and never collect secret values through picklist web forms (`sudo-secretspec` only).
3. **Ports, Loopback Tunneling & Paseo Workspace Scripts:**
   - Follow [`docs/paseo-workspace-setup.md`](https://github.com/djbclark/djbclark-ade/blob/master/docs/paseo-workspace-setup.md): never add `worktree.setup`, `worktree.teardown`, or `worktree.terminals`; if using on-demand Paseo `scripts` (`type: "service"`), bind `${HOST:-127.0.0.1}:${PASEO_PORT}` with OS ephemeral port allocation (and register persistent ports or `ephemeral_processes` in [`ports.yml`](https://github.com/djbclark/site-djbclark/blob/master/registry/ports.yml)). Expose loopback listeners to the Kobo only via `ssh -N -R 127.0.0.1:<kobo-port>:127.0.0.1:${PASEO_PORT} root@<kobo-ip>`, Tailscale Serve, or an authenticated LAN reverse proxy.
