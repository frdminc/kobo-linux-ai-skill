# Rakuten Kobo Development & Paseo Picklist Prior Art

Snapshot date: **2026-12-01**. Synthesizes verified hardware, firmware, browser, native toolchain, and `djbclark-ade` / Paseo integration findings for developing software on Rakuten Kobo e-readers.

---

## 1. Hardware & OS Ground Truth

1. **Not Android.** Stock Kobo e-readers run embedded 32-bit ARMv7hf Linux (`armv7l`, NEONv1) with a BusyBox + glibc userland and Kobo's proprietary Qt **Nickel** shell (`/usr/local/Kobo/nickel` + `libnickel.so.1.0.0`) running largely as `root`. There is **no `adb`**, no Android `AccessibilityService`, no Shizuku, no Termux, and no Doze mode. See local fleet research in [`research-kob.md`](https://github.com/djbclark/site-djbclark/blob/master/docs/plans/new-devices-2026-11-20/research-kob.md) and [`research-kob-android-conversion.md`](https://github.com/djbclark/site-djbclark/blob/master/docs/plans/new-devices-2026-11-20/research-kob-android-conversion.md).
2. **Modern MediaTek SoC details (Clara Colour N367B / Clara BW / Libra Colour):** MediaTek MT8113t-class SoC, Linux 4.9.77 kernel (`CONFIG_ANDROID=y` / binder built in, modules loadable with `CONFIG_MODULE_SIG` off), ~506–512 MiB RAM, 16 GB soldered eMMC (`userdata` FAT32 mounted at `/mnt/onboard`, visible as `KOBOeReader` over USB). GPL kernel/U-Boot/Wi-Fi sources live at [kobolabs/Kobo-Reader](https://github.com/kobolabs/Kobo-Reader).
3. **Locked secure boot:** UART teardowns confirm signature checks (`fit_verify_configed_sign`, `CONFIG_FIT_SIGNATURE=y`) and a soldered eMMC with no SD card slot or `fastboot` unlock command. **Never flash boot partitions or attempt custom Android/Linux kernel replacements**; all userland extensions (`NickelMenu`, `KOReader`, `FBInk`, static Go/Rust binaries, web UIs) stay safely inside `/mnt/onboard/.adds/` or standard rootfs userland hooks.

---

## 2. The 2026 Firmware Generation Split (`4.x` vs `5.x`/`6.x`)

| Aspect | Firmware `4.x` (`4.45.x`–`4.46.23852`) | Firmware `5.x` / `6.x` (`6.0.274403`–`6.0.279225`) |
|---|---|---|
| **UI & Browser Engine** | **Qt5** (`QtWebKit`) | **Yocto + Qt 6.5.2** (GCC 11.5.0, glibc 2.35, `PT_GNU_RELRO` + `DT_BIND_NOW` on `libnickel.so`) + **Chromium** WebEngine |
| **Update Packaging** | `KoboRoot.tgz` unpacked over `/` on reboot | Full Zstd-compressed ext4 `update.tar` rootfs image |
| **`NickelMenu`** | Official [pgaskin/NickelMenu](https://pgaskin.net/NickelMenu/) (`v0.6.0`, `KoboRoot.tgz`) | Official pgaskin build incompatible; requires unofficial Qt6 fork [nicoverbruggen/NickelMenu](https://github.com/nicoverbruggen/NickelMenu/releases) (`Kobo.tgz`, `fork-v1.4`+) or [Nickelite firmware 6 analysis](https://github.com/open-source-arena/Nickelite/blob/dd70ef1a9b3ae416d31e5dd6c80c18c2bf6afd41/docs/firmware-6-analysis.md) |
| **`KFMon` / `kobopatch` / `KOReader`** | Mature one-click support (`mobileread t=314220`); full `kobopatch` | `kobopatch` unsupported; requires `koreader-kobov5-*.zip` (`v2026.07+`); KOReader built-in SSH reported unsupported on `5.x`/`6.x`; `bootcount-ctl reset` required on direct non-Nickel boot (4 boots without reset triggers factory-reset prompt) |
| **Data-Loss Warning** | Stable | FW `5.18.270971` / `6.0.274403` shipped a sideloaded-book & highlights loss bug ([Kobo support](https://help.kobo.com/hc/en-us/articles/43753873356055-Missing-books-reading-stats-or-notes-after-Kobo-software-update)): do not roll back, factory reset, or sign out on affected builds; upgrade to `6.0.279225+` |

**Default recommendation:** Pin development devices to **`4.x`** and decline optional `6.0` beta prompts until a target unit explicitly runs `6.x`.

---

## 3. Developer Onboarding & Device Connectivity

1. **Mandatory pre-mod backup:** Connect via USB, accept "Connect" to mount `KOBOeReader` (`/mnt/onboard`), back up `.kobo/` and `.adds/` to the Mac before modifying files, always use Unix LF line endings in config files, and safely eject before unplugging.
2. **Hidden Developer Mode (`devmodeon`) & `Kobo eReader.conf`:**
   - Typing `devmodeon` in the Nickel home search bar (under Annotations) enables `More > Settings > Device information > Developer options` (CFA color modes on Kaleido 3, syslog dump to `.kobo/`, and unauthenticated `telnet` on `4.x` — disable with `devmodeoff` and never use on untrusted Wi-Fi). See [uwuu.ca Nickel options](https://uwuu.ca/kobo/guide/nickel-options/) and [MobileRead Kobo Configuration Options](https://wiki.mobileread.com/wiki/Kobo_Configuration_Options).
   - Crucial `.kobo/Kobo/Kobo eReader.conf` keys:
     - `[FeatureSettings] ExcludeSyncFolders=(\\.(?!kobo|adobe).+|([^.][^/]*/)+\\..+)` — prevents Nickel (FW `>= 4.17`) from indexing icons/files inside `.adds/` as books.
     - `[DeveloperSettings] ForceWifiOn=true` — keeps Wi-Fi alive while awake (heavy battery impact).
     - `[DeveloperSettings] AutoUsbGadget=true` — auto-mounts USB mass storage even if the screen is unresponsive.
     - **Trap:** `[FeatureSettings] FullScreenBrowser=true` removes browser exit chrome with no way to leave without rebooting; prefer `NickelMenu`'s `nickel_browser:modal:<url>` instead.
3. **Stock OpenSSH vs KOReader Dropbear SSH:**
   - **Stock OpenSSH (MTK Kobos):** Rename `.kobo/ssh-disabled` -> `.kobo/ssh-enabled`, eject, reboot, and `ssh root@<ip>` (first interactive login sets root password; store via `sudo-secretspec`, never in git). **Four critical quirks** verified in [kobo-netbird](https://github.com/koinsaari/kobo-netbird) and community reports:
     1. `/etc/ssh/sshd_config` sets `Match User root ... ForceCommand /etc/ssh/initial_ssh_setup.sh`, which breaks `ssh root@ip cmd`, `scp`, and `sftp`: pipe commands over stdin (`printf '%s\n' 'uname -a' | ssh root@ip`) and transfer files via base64 heredoc or KOReader SFTP.
     2. `root`'s home in `/etc/passwd` is `/`, so relative `AuthorizedKeysFile .ssh/authorized_keys` reads `//.ssh/authorized_keys` (NOT `/root/.ssh/authorized_keys`).
     3. `ssh-copy-id` fails under BusyBox `sh`; append the public key to `/.ssh/authorized_keys` over stdin.
     4. Once key-based `ssh -o BatchMode=yes` succeeds over stdin, harden `/etc/ssh/sshd_config` to key-only authentication (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`, verify with `sshd -t` and `sshd -T`), because community reports note firmware/mod states where `root` has an empty or cleared password after reboot.
   - **KOReader Dropbear SSH:** `Tools > Network > SSH server` (commonly port `2222`) includes OpenSSH `sftp-server`, so `sftp -P 2222` and `scp -s -P 2222` (forcing SFTP subsystem on newer OpenSSH clients) work out of the box while KOReader is running ([KOReader SSH wiki](https://github.com/koreader/koreader/wiki/SSH)).
4. **Tailscale, TLS CA Bundle, & MTK Sleep Quirks:**
   - **Tailscale options:** [koreader-tailscale](https://github.com/victoria-riley-barnett/koreader-tailscale) (`tailscale.koplugin`, runs while KOReader is open; userspace mode exposes HTTP proxy `127.0.0.1:1056`) or a boot-time static binary started from `/etc/init.d/rcS` via `nohup setsid` (see [videah/kobo-tailscale](https://github.com/videah/kobo-tailscale)).
   - **`tmpfs` & missing CAs:** `/var/lib`, `/var/log`, and `/var/run` are ephemeral `tmpfs` rebuilt every boot — store `tailscaled` state under ext4 (`/etc` or `/opt`), install `/etc/ssl/certs/ca-certificates.crt` (stock firmware ships **no root CA bundle**, breaking TLS in static Go/Rust binaries), and run `sync` after editing `rcS` before rebooting.
   - **Sleep & MTK Wi-Fi hardware quirks:** Nickel powers Wi-Fi down on sleep (`disable-wifi.sh`); MTK Kobos can freeze on suspend while plugged into a charger (`KOReader` explicitly blocks suspend on charger); MTK `wmt_loader`/`wmt_launcher` may require Nickel to toggle Wi-Fi once after boot ([koreader#16222](https://github.com/koreader/koreader/issues/16222)) and `wpa_supplicant` can wedge on wake ([koreader#16046](https://github.com/koreader/koreader/issues/16046)). Keep `Auto restore Wi-Fi` enabled in KOReader; in `NickelMenu`, note `nickel_wifi:autoconnect` starts Wi-Fi asynchronously without waiting for DHCP before launching `chain_success` (tap `Reload` once associated, or serve a lightweight retry page).

---

## 4. Kobo UI & Application Paradigms Compared

| Approach | Ecosystem / Tools | Pros | Cons & Constraints | Fit for Paseo Picklists |
|---|---|---|---|---|
| **1. `NickelMenu` Modal Browser + Host HTTP Server** | [NickelMenu](https://pgaskin.net/NickelMenu/res/doc) (`nickel_browser:modal:<url> <css>`) | Zero native cross-compilation; survives inside stock Nickel alongside reading; `modal:` retains a working Close/Quit affordance; CSS injection strips browser chrome ([NickelMenu#179](https://github.com/pgaskin/NickelMenu/issues/179)) | FW `4.x` runs older `QtWebKit` (no `fetch`, arrow functions, CSS Grid, or smooth animations); requires Wi-Fi + reverse SSH tunnel (`ssh -R`), Tailscale Serve, or authenticated LAN proxy to Mac host | **Primary choice** — fast iteration, HTML `<form method="POST">` works with zero JS, safe on both `4.x` (`QtWebKit`) and `6.x` (Chromium) |
| **2. KOReader Plugin (`.koplugin`)** | LuaJIT + `koreader` UI widgets; prior art: [koassistant.koplugin](https://github.com/zeeyado/koassistant.koplugin), [bookshelf.koplugin](https://github.com/AndyHazz/bookshelf.koplugin) | Native e-ink typography/buttons, built-in `NetworkMgr` + `tailscale.koplugin`, clean Lua HTTP/JSON | Only active while user is inside KOReader (not stock Nickel) | **Optional Phase 2 companion** for KOReader-first reading sessions |
| **3. Framebuffer / PNG Polling Apps** | [NiLuJe/FBInk](https://github.com/NiLuJe/FBInk), [go-fbink-v2](https://github.com/shermp/go-fbink-v2), [fbink-rs](https://github.com/sublipri/fbink-rs), [Plato](https://github.com/baskerville/plato), [TRMNL](https://github.com/usetrmnl/larapaper), [tesserae](https://github.com/dmellok/tesserae) | Crisp direct `/dev/fb0` + EPDC waveform control (A2/DU fast tap, GC16 clean), `libevdev` touch (`finger_trace.c`), tiny RAM footprint | Conflicts with live Nickel screen updates unless launched standalone (pausing/replacing Nickel via `KFMon`/`NickelMenu`) | Best for dedicated wall/desk dashboard mode or toast overlays (`fbink`), not pop-up picklists inside Nickel |
| **4. Native Nickel C++/Qt Hooks & D-Bus** | [NickelHook](https://github.com/pgaskin/NickelHook), [NickelTC](https://github.com/pgaskin/NickelTC) (`ghcr.io/pgaskin/nickeltc:1`), [NickelDBus](https://github.com/shermp/NickelDBus) (`qndb`) | Deep integration into Nickel (`pfmDoneProcessing`, browser/menu hooks) | `4.x` (Qt5) vs `6.x` (Qt 6.5.2 / glibc 2.35) ABI split; higher crash/maintenance risk across OTAs | Use `qndb` or `NickelMenu` off-the-shelf rather than writing custom `libnickel` C++ hooks unless required |

---

## 5. Paseo & `djbclark-ade` Integration Architecture

1. **Host-side Paseo bridge (on the Mac, reusing `djbclark-ade`):**
   - Connect to the Paseo daemon using [`ade_paseo_client.py`](https://github.com/djbclark/djbclark-ade/blob/master/bin/ade_paseo_client.py) (`PaseoClient`, `McpClient`, `WsClient`; note `PaseoClient().mcp` is a property exposing `McpClient` for loopback HTTP/Unix MCP prompt sending) and [`ade_send_guard.py`](https://github.com/djbclark/djbclark-ade/blob/master/bin/ade_send_guard.py) instead of re-implementing daemon discovery, auth, or archived-agent protections.
   - Surface pending decisions and picklists cleanly:
     - Native permission prompts (`list_pending_permissions` / `respond_to_permission`).
     - Structured `/steps` / ACP `elicitationForms` multiple-choice items (`1. <recommended> ...`, `2. ...`, optional free-text "Other") matching [`skills/steps/SKILL.md`](https://github.com/djbclark/djbclark-ade/blob/master/skills/steps/SKILL.md) and the central non-blocking invariants in [`docs/central-questions-plan.md`](https://github.com/djbclark/djbclark-ade/blob/master/docs/central-questions-plan.md).
2. **E-Ink Picklist Web UX Rules (`QtWebKit`-safe + Accidental-Tap Safe):**
   - **Plain server-rendered HTML + `<form method="POST">` first**, with optional ES5-only `XMLHttpRequest` polling/enhancement (strictly no `const`/`let`, arrow functions, `fetch`, ES modules, CSS Grid, CSS transitions, or remote fonts).
   - **High contrast & crisp tap targets:** Pure `#000` on `#fff` (2–3px solid borders, zero gradients/shadows that smear on Kaleido 3 / e-ink), >=48px button height, **pagination** instead of scrollbars, **never auto-submit on radio tap** — require an explicit **Submit** button plus an opaque idempotency token (`requestId` / `decisionRevision`) so slow e-ink taps never double-submit.
   - **Safety:** Escape all agent/PR/prompt text as inert data (no raw HTML/Markdown execution), and never collect secret values through picklist web forms (`sudo-secretspec` only).
3. **Ports, Loopback Tunneling & Paseo Workspace Scripts:**
   - Follow [`docs/paseo-workspace-setup.md`](https://github.com/djbclark/djbclark-ade/blob/master/docs/paseo-workspace-setup.md): never add `worktree.setup`, `worktree.teardown`, or `worktree.terminals`; if using on-demand Paseo `scripts` (`type: "service"`), bind `${HOST:-127.0.0.1}:${PASEO_PORT}` with OS ephemeral port allocation (and register persistent ports or `ephemeral_processes` in [`ports.yml`](https://github.com/djbclark/site-djbclark/blob/master/registry/ports.yml)). Expose loopback listeners to the Kobo only via `ssh -N -R 127.0.0.1:<kobo-port>:127.0.0.1:${PASEO_PORT} root@<kobo-ip>`, Tailscale Serve, or an authenticated LAN reverse proxy.
