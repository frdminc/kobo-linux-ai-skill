# Rakuten Kobo Development & Paseo Picklist Prior Art

Snapshot date: **2026-12-01**. Synthesizes verified hardware, Firmware `6.x` (Qt 6, `kobo12` Clara Colour) vs legacy `4.x`, browser, native SDK (`kobuild`), and `djbclark-ade` / Paseo integration findings for developing software on Rakuten Kobo e-readers.

---

## 1. Hardware & OS Ground Truth

1. **Not Android.** Stock Kobo e-readers run embedded 32-bit ARMv7hf Linux (`armv7l`, NEONv1) with a BusyBox + glibc userland and Kobo's proprietary Qt **Nickel** shell (`/usr/local/Kobo/nickel` + `libnickel.so.1.0.0`) running largely as `root`. There is **no `adb`**, no Android `AccessibilityService`, no Shizuku, no Termux, and no Doze mode. See local fleet research in [`research-kob.md`](https://github.com/djbclark/site-djbclark/blob/master/docs/plans/new-devices-2026-11-20/research-kob.md) and [`research-kob-android-conversion.md`](https://github.com/djbclark/site-djbclark/blob/master/docs/plans/new-devices-2026-11-20/research-kob-android-conversion.md).
2. **Modern MediaTek SoC details (Clara Colour N367B `kobo12` / Clara BW `N365` / Libra Colour):** MediaTek MT8113t-class SoC, Linux 4.9.77 kernel (`CONFIG_ANDROID=y` / binder built in, modules loadable with `CONFIG_MODULE_SIG` off), ~506–512 MiB RAM, 16 GB soldered eMMC (`userdata` FAT32 mounted at `/mnt/onboard`, visible as `KOBOeReader` over USB). GPL kernel/U-Boot/Wi-Fi sources live at [kobolabs/Kobo-Reader](https://github.com/kobolabs/Kobo-Reader).
3. **Locked secure boot:** UART teardowns confirm signature checks (`fit_verify_configed_sign`, `CONFIG_FIT_SIGNATURE=y`) and a soldered eMMC with no SD card slot or `fastboot` unlock command. **Never flash boot partitions or attempt custom Android/Linux kernel replacements**; all userland extensions (`Nickelite`, `NickelModManager`, `KOReader`, `FBInk`, static Go/Rust binaries, web UIs) stay safely inside `/mnt/onboard/.adds/` or standard `Kobo.tgz` userland hooks.

---

## 2. Firmware `6.x` (Current Target) vs Firmware `4.x` (Legacy)

Developing directly against **Firmware `6.x` (`6.0.279225+`, Clara Colour `kobo12`)** is the primary workflow for native UI plugins and Qt/C++ applications because Kobo's entire graphics and runtime stack changed between `4.x` and `6.x`:

| Component | Firmware `4.x` (Legacy) | Firmware `6.x` (`6.0.279225+`, Current Target) |
|---|---|---|
| **GUI & Web Engine** | **Qt 5** (`qmake` / C++11) + `QtWebKit` | **Yocto + Qt 6.5.2** (`CMake` / C++17+, RHI graphics stack, GCC 11.5.0, `glibc 2.35`, `PT_GNU_RELRO` + `DT_BIND_NOW` on `libnickel.so`) + **Chromium** WebEngine |
| **Update Archive** | `.kobo/KoboRoot.tgz` (extracts to `/`) | **`.kobo/Kobo.tgz`** (extracts into `/usr/local/Kobo/` plugins; full OS updates use Zstd-compressed ext4 `update.tar`) |
| **OTA Update Behavior** | Delta updates preserve most `/usr/local/` files | **Full `rootfs.img` replacement** wipes `/usr/local/Kobo/` (and `/etc/ssh/sshd_config` / `/etc/init.d/rcS`), while `/mnt/onboard/.adds/` persists |
| **Plugin Auto-Loading** | Official [pgaskin/NickelMenu](https://pgaskin.net/NickelMenu/) (`v0.6.0`, `KoboRoot.tgz`) | Qt 6 auto-loads **every `.so`** in `/usr/local/Kobo/imageformats/` — failsafe files go one level up in `/usr/local/Kobo/` (e.g., `/usr/local/Kobo/libnm.so.failsafe`) |
| **Menu / Hook / Mod Layer** | [`pgaskin/NickelMenu`](https://pgaskin.net/NickelMenu/) (`NickelHook`), `KFMon`, `kobopatch` | [`open-source-arena/Nickelite`](https://github.com/open-source-arena/Nickelite) (`Kobo.tgz`), [`nicoverbruggen/NickelModManager`](https://github.com/nicoverbruggen/NickelModManager) (`More > Manage Mods`, OTA restore) |
| **Cross-Compile SDK** | [`pgaskin/NickelTC`](https://github.com/pgaskin/NickelTC) / `kobuild:nickel-qt5` | [`nicoverbruggen/kobuild`](https://github.com/nicoverbruggen/kobuild) (`ghcr.io/nicoverbruggen/kobuild:nickel-qt6` / `kobuild:qt6` alias + QEMU ARM harness) |
| **`KOReader` & Data Safety** | One-click bundle (`mobileread t=314220`); Dropbear SSH `:2222` | `kobopatch` unsupported; requires `koreader-kobov5-*.zip` (`v2026.07+`; built-in SSH reported unsupported on `5.x`/`6.x`); `bootcount-ctl reset` required on direct non-Nickel boots (4 unreset boots show a factory-reset prompt whose tap wipes userdata). On `5.18.270971` / `6.0.274403`, never roll back, factory reset, or **sign out** — upgrade to `6.0.279225+` ([Kobo support](https://help.kobo.com/hc/en-us/articles/43753873356055-Missing-books-reading-stats-or-notes-after-Kobo-software-update)) |

**Critical `6.x` Packaging Rules:**
1. **Archive name (`.kobo/Kobo.tgz`):** Firmware `6.x` ignores `KoboRoot.tgz`. Package hooks strictly as `.kobo/Kobo.tgz`, and never stage `.kobo/Kobo.tgz` alongside `.kobo/update.tar` (used by optional stage1 `KFMon`).
2. **Never leave stray `.so` files in `/usr/local/Kobo/imageformats/`:** Qt 6's imageformat plugin loader loads *every* shared library there on startup — no backup `.so` copies, `.old` shared objects, or half-written binaries inside `imageformats/`.
3. **Keep payloads in `/mnt/onboard/.adds/`:** Because `6.x` OTAs flash a full `rootfs.img`, treat `Kobo.tgz` strictly as the thin hook/symlink shim and keep binaries, configs, and scripts on `/mnt/onboard/.adds/` (or pair with `NickelModManager`'s auto-restore).

---

## 3. Developer Onboarding & Device Connectivity

1. **Upgrade & Mandatory Pre-Mod USB Backup:** On Clara Colour (`kobo12`), update to `6.0.279225+` (`More > Settings > Device information > Check for updates` or sideload the `kobo12` `6.0+` update ZIP), connect via USB, tap **Connect** to mount `KOBOeReader` (`/mnt/onboard`), back up `.kobo/` and `.adds/` to the Mac, always use Unix LF line endings, and safely eject before unplugging.
2. **Hidden Developer Mode (`devmodeon`) & `Kobo eReader.conf`:**
   - Typing `devmodeon` in the Nickel home search bar (under Annotations) enables `More > Settings > Device information > Developer options` (CFA color modes on Kaleido 3, syslog dump to `.kobo/`, and unauthenticated `telnet` on `4.x` — disable with `devmodeoff` and never use on untrusted Wi-Fi). See [uwuu.ca Nickel options](https://uwuu.ca/kobo/guide/nickel-options/) and [MobileRead Kobo Configuration Options](https://wiki.mobileread.com/wiki/Kobo_Configuration_Options).
   - Crucial `.kobo/Kobo/Kobo eReader.conf` keys:
     - `[FeatureSettings] ExcludeSyncFolders=(\\.(?!kobo|adobe).+|([^.][^/]*/)+\\..+)` — prevents Nickel from indexing `.adds/` assets/icons as books.
     - `[DeveloperSettings] ForceWifiOn=true` — keeps Wi-Fi alive while awake (heavy battery impact).
     - `[DeveloperSettings] AutoUsbGadget=true` — auto-mounts USB mass storage even if the screen is unresponsive.
     - **Trap:** `[FeatureSettings] FullScreenBrowser=true` removes browser exit chrome with no way to leave without rebooting; prefer `Nickelite` / `NickelMenu`'s `nickel_browser:modal:<url>` instead.
3. **Stock OpenSSH (`6.x` & MTK `4.x`) vs Legacy KOReader Dropbear (`4.x`):**
   - **Stock OpenSSH:** Create empty `.kobo/ssh-enabled` (renaming `.kobo/ssh-disabled` if present), eject, reboot, and `ssh root@<ip>` (first interactive login sets root password; store via `sudo-secretspec`, never in git; confirm `uname -a` and `/etc/kobo-version`). **Four critical quirks** verified in [kobo-netbird](https://github.com/koinsaari/kobo-netbird) and community reports:
     1. `/etc/ssh/sshd_config` sets `Match User root ... ForceCommand /etc/ssh/initial_ssh_setup.sh`, breaking `ssh root@ip cmd`, `scp`, and `sftp`: pipe commands over stdin (`printf '%s\n' 'uname -a' | ssh root@ip`) and transfer files via `base64` heredoc into `/mnt/onboard/.adds/`.
     2. `root`'s home in `/etc/passwd` is `/`, so relative `AuthorizedKeysFile .ssh/authorized_keys` reads `//.ssh/authorized_keys` (NOT `/root/.ssh/authorized_keys`).
     3. `ssh-copy-id` fails under BusyBox `sh`; append the public key to `/.ssh/authorized_keys` over stdin.
     4. Once key-based `ssh -o BatchMode=yes` succeeds over stdin, harden `/etc/ssh/sshd_config` (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`, verify with `sshd -t` and `sshd -T`), keeping an idempotent re-apply script on host because `6.x` full-rootfs OTAs overwrite `/etc/ssh/sshd_config`.
   - **KOReader Dropbear SSH (`4.x` only):** `Tools > Network > SSH server` (port `2222`) includes OpenSSH `sftp-server` (`sftp -P 2222` / `scp -s -P 2222`) while KOReader runs on `4.x`; built-in SSH is reported unsupported on `5.x`/`6.x` ([KOReader SSH wiki](https://github.com/koreader/koreader/wiki/SSH)).
4. **Tailscale, TLS CA Bundle, & MTK Sleep Quirks:**
   - **Tailscale options:** [koreader-tailscale](https://github.com/victoria-riley-barnett/koreader-tailscale) (`tailscale.koplugin`, runs while KOReader is open) or a boot-time static binary in `/mnt/onboard/.adds/` started from `/etc/init.d/rcS` via `nohup setsid` (see [videah/kobo-tailscale](https://github.com/videah/kobo-tailscale)).
   - **`tmpfs`, `rootfs.img` OTAs, & missing CAs:** `/var/lib`, `/var/log`, and `/var/run` are ephemeral `tmpfs` rebuilt every boot, and `6.x` OTAs overwrite `/` (`/etc/`, `/opt/`, `/etc/ssl/`). Install `/etc/ssl/certs/ca-certificates.crt` (stock firmware ships **no root CA bundle**), keep binaries/configs under `/mnt/onboard/.adds/`, keep an idempotent host script to re-seed `rcS`/CA/ext4 state after `6.x` OTAs, and run `sync` before rebooting.
   - **Sleep & MTK Wi-Fi hardware quirks:** Nickel powers Wi-Fi down on sleep (`disable-wifi.sh`); MTK Kobos can freeze on suspend while plugged into a charger (`KOReader` explicitly blocks suspend on charger); MTK `wmt_loader`/`wmt_launcher` may require Nickel to toggle Wi-Fi once after boot ([koreader#16222](https://github.com/koreader/koreader/issues/16222)) and `wpa_supplicant` can wedge on wake ([koreader#16046](https://github.com/koreader/koreader/issues/16046)). Keep `Auto restore Wi-Fi` enabled in KOReader; in `Nickelite` / `NickelMenu`, note `nickel_wifi:autoconnect` starts Wi-Fi asynchronously without waiting for DHCP before launching `chain_success` (tap `Reload` once associated, or serve a lightweight retry page).

---

## 4. Kobo UI & Active `6.x` Application Paradigms Compared

| Approach | Ecosystem / Active `6.x` Tools | Pros | Cons & Constraints | Fit for Paseo Picklists |
|---|---|---|---|---|
| **1. `Nickelite` / `NickelMenu` Modal Browser + Host HTTP Server** | [`open-source-arena/Nickelite`](https://github.com/open-source-arena/Nickelite) (`6.x`), [NickelMenu](https://pgaskin.net/NickelMenu/res/doc) (`4.x`), `nickel_browser:modal:<url>` | Zero native cross-compilation; survives inside stock Nickel alongside reading; `modal:` keeps a Close affordance; Chromium WebEngine on `6.x` | Requires Wi-Fi + reverse SSH tunnel (`ssh -R`), Tailscale Serve, or authenticated LAN proxy to Mac host; keep server-rendered `<form method="POST">` + strict ES5 for `4.x` `QtWebKit` parity | **Primary choice for Paseo Picklists** — fast iteration, HTML `<form method="POST">` works with zero JS, safe on both `6.x` (Chromium) and `4.x` (`QtWebKit`) |
| **2. Native `6.x` Qt 6 C++ Shell Plugins & Apps** | [`nicoverbruggen/kobuild`](https://github.com/nicoverbruggen/kobuild) (`nickel-qt6` / `qt6`), [`open-source-arena/Nickelite`](https://github.com/open-source-arena/Nickelite), [`nicoverbruggen/NickelModManager`](https://github.com/nicoverbruggen/NickelModManager), [`nicoverbruggen/kobalt`](https://github.com/nicoverbruggen/kobalt) | Full native Qt 6 (`CMake` / C++17+) shell UI, Kobo keyboard hooks from Qt 6 widgets (`Nickelite`), QEMU ARM + VNC simulator tests, OTA auto-restore (`NickelModManager`) | Private `libnickel.so` symbols still require per-OTA verification; `.kobo/Kobo.tgz` + `imageformats/` rules must be respected | **Primary choice for native `6.x` shell GUI plugins** |
| **3. `KOReader` (`koreader-kobov5`) Plugin (`.koplugin`)** | LuaJIT + `koreader` UI widgets (`koreader-kobov5` nightlies); [koassistant.koplugin](https://github.com/zeeyado/koassistant.koplugin) | Direct Linux framebuffer/input stack in `/mnt/onboard/.adds/` — immune to Qt 5→6 API churn & `6.x` OTAs | Only active while inside KOReader | **Optional companion** for KOReader reading sessions |
| **4. Framebuffer / Headless `armv7l` Services (`FBInk` / Go / Rust)** | [NiLuJe/FBInk](https://github.com/NiLuJe/FBInk), [go-fbink-v2](https://github.com/shermp/go-fbink-v2), [fbink-rs](https://github.com/sublipri/fbink-rs), [Plato](https://github.com/baskerville/plato) | Survives `6.x` OTAs inside `/mnt/onboard/.adds/`, tiny RAM footprint, direct `/dev/fb0` + `libevdev` + EPDC waveforms | Conflicts with live Nickel screen updates unless standalone | Best for background daemons, CLI helpers, or dedicated dashboards |

---

## 5. Paseo & `djbclark-ade` Integration Architecture

1. **Host-side Paseo bridge (on the Mac, reusing `djbclark-ade`):**
   - Connect to the Paseo daemon using [`ade_paseo_client.py`](https://github.com/djbclark/djbclark-ade/blob/master/bin/ade_paseo_client.py) (`PaseoClient`, `McpClient`, `WsClient`; note `PaseoClient().mcp` is a property exposing `McpClient` for loopback HTTP/Unix MCP prompt sending) and [`ade_send_guard.py`](https://github.com/djbclark/djbclark-ade/blob/master/bin/ade_send_guard.py) instead of re-implementing daemon discovery, auth, or archived-agent protections.
   - Surface pending decisions and picklists cleanly:
     - Native permission prompts (`list_pending_permissions` / `respond_to_permission`).
     - Structured `/steps` / ACP `elicitationForms` multiple-choice items (`1. <recommended> ...`, `2. ...`, optional free-text "Other") matching [`skills/steps/SKILL.md`](https://github.com/djbclark/djbclark-ade/blob/master/skills/steps/SKILL.md) and the central non-blocking invariants in [`docs/central-questions-plan.md`](https://github.com/djbclark/djbclark-ade/blob/master/docs/central-questions-plan.md).
2. **E-Ink Picklist Web UX Rules (`6.x` Chromium + `4.x` `QtWebKit`-safe + Accidental-Tap Safe):**
   - **Plain server-rendered HTML + `<form method="POST">` first**, with optional ES5-only `XMLHttpRequest` polling/enhancement (no `const`/`let`, arrow functions, `fetch`, ES modules, CSS Grid, CSS transitions, or remote fonts so legacy `4.x` remains clean too).
   - **High contrast & crisp tap targets:** Pure `#000` on `#fff` (2–3px solid borders, zero gradients/shadows that smear on Kaleido 3 / e-ink), >=48px button height, **pagination** instead of scrollbars, **never auto-submit on radio tap** — require an explicit **Submit** button plus an opaque idempotency token (`requestId` / `decisionRevision`) so slow e-ink taps never double-submit.
   - **Safety:** Escape all agent/PR/prompt text as inert data (no raw HTML/Markdown execution), and never collect secret values through picklist web forms (`sudo-secretspec` only).
3. **Ports, Loopback Tunneling & Paseo Workspace Scripts:**
   - Follow [`docs/paseo-workspace-setup.md`](https://github.com/djbclark/djbclark-ade/blob/master/docs/paseo-workspace-setup.md): never add `worktree.setup`, `worktree.teardown`, or `worktree.terminals`; if using on-demand Paseo `scripts` (`type: "service"`), bind `${HOST:-127.0.0.1}:${PASEO_PORT}` with OS ephemeral port allocation (and register persistent ports or `ephemeral_processes` in [`ports.yml`](https://github.com/djbclark/site-djbclark/blob/master/registry/ports.yml)). Expose loopback listeners to the Kobo only via `ssh -N -R 127.0.0.1:<kobo-port>:127.0.0.1:${PASEO_PORT} root@<kobo-ip>`, Tailscale Serve, or an authenticated LAN reverse proxy.
