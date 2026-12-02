# Kobo Device Developer Setup & Onboarding (`qa/SETUP.md`)

Self-contained guide strictly for **Firmware `6.0+` (`6.0.279225+`, e.g., Clara Colour `kobo12`)** Rakuten Kobo e-readers. Workflows and fallbacks for deprecated `< 6.0` (`4.x` / `5.x`) firmware — `.kobo/KoboRoot.tgz`, `pgaskin/NickelMenu` Qt 5, `NickelTC`, `kobuild:nickel-qt5`, `kobopatch`, Dropbear `:2222`, and `QtWebKit` ES5 caps — are prohibited.

## 0. USB Backup First, Then Mandatory Upgrade to `6.0.279225+` (~5 min)

1. Connect the Kobo to the Mac with a verified **data-capable USB-C cable** and tap **Connect** on the device screen.
2. **Back up `.kobo` and `.adds` on `/Volumes/KOBOeReader` FIRST** to a local backup directory outside this repository before inspecting, changing, or upgrading any files (`mkdir -p ~/kobo-backups/$(date +%Y%m%d) && rsync -a /Volumes/KOBOeReader/.kobo /Volumes/KOBOeReader/.adds ~/kobo-backups/$(date +%Y%m%d)/`).
3. Check the current build in `/Volumes/KOBOeReader/.kobo/version` (`More > Settings > Device information`, or `/etc/kobo-version` over SSH). Note InkBox OS and postmarketOS cannot boot on Clara Colour (`kobo12`) due to MediaTek drivers, soldered eMMC, Kaleido 3 waveforms, and verified boot — use stock `6.0+` ARMv7hf Linux.
4. **If `< 6.0.279225`, upgrade Clara Colour (`kobo12`) forward to Firmware `6.0.279225+`:** Use `More > Settings > Device information > Check for updates` (or, while mounted over USB, extract the `kobo12` `6.0+` update ZIP contents into `/Volumes/KOBOeReader/.kobo/`, safely eject, and let it reboot/install; then reconnect and re-back up `.kobo`). Note models discontinued before `6.0` are outside the `6.0+` target policy.
   - **Data-loss warning:** On `5.18.270971` or `6.0.274403`, never roll back, factory reset, or **sign out** if sideloaded books vanished — upgrade directly forward to `6.0.279225+` ([Kobo support](https://help.kobo.com/hc/en-us/articles/43753873356055-Missing-books-reading-stats-or-notes-after-Kobo-software-update)).
   - **Custom bootcount rule:** On `6.0+` direct non-Nickel custom boots, run `bootcount-ctl reset` within 4 boots or startup displays a factory-reset prompt whose tap wipes `/mnt/onboard` and userdata.
5. Always use Unix **LF** line endings in `.kobo/Kobo/Kobo eReader.conf` and `.adds/nm/*`, and **safely eject** (`diskutil eject /Volumes/KOBOeReader`) before unplugging.

## 1. `Kobo eReader.conf` Baseline

With `KOBOeReader` mounted, verify `.kobo/Kobo/Kobo eReader.conf` includes:

```ini
[FeatureSettings]
ExcludeSyncFolders=(\\.(?!kobo|adobe).+|([^.][^/]*/)+\\..+)

[DeveloperSettings]
AutoUsbGadget=true
```

- `ExcludeSyncFolders` stops Nickel (`>= 4.17`) from scanning `.adds/` icons/scripts into your book library.
- Optional while plugged in on a trusted desk: `[DeveloperSettings] ForceWifiOn=true` keeps Wi-Fi awake between sleeps (watch battery impact; note MTK Kobos can freeze if suspended while plugged into a charger in Nickel).
- **Do NOT set `FullScreenBrowser=true`** — it removes the exit button and traps Nickel inside the browser until reboot. Use `Nickelite`'s `nickel_browser:modal:<url>` instead.
- Optional hidden diagnostics: search `devmodeon` (Annotations) in Nickel to reveal `Settings > Device information > Developer options` (CFA modes, syslog dump; `devmodeoff` hides it).

## 2. Enable Stock Root OpenSSH (`6.0+` Port `22` Only, ~5 min)

> **Prohibited:** Do not install `4.x` KOReader Dropbear SSH (`:2222`) or one-click `4.x` bundles — KOReader's built-in SSH is unsupported on `5.x`/`6.x`.

1. With USB connected, create an empty file named `ssh-enabled` inside `/Volumes/KOBOeReader/.kobo/` (renaming `ssh-disabled` if present), safely eject, and reboot the Kobo.
2. Find the Kobo's IP (`Settings > Device information > IP address`, or your router lease) and connect interactively once from the Mac to set a `root` password (`ssh root@<kobo-ip>`). Store any fleet password in **`sudo-secretspec`** (never commit passwords, `.env` files, or personal IPs).
3. **Verify `6.0.279225+` version and work around `ForceCommand` + `HOME=/`:**
   - `sshd_config` enforces `ForceCommand /etc/ssh/initial_ssh_setup.sh` for `root`, so `ssh root@<ip> "cmd"`, `scp`, `sftp`, and `ssh-copy-id` fail. Pipe commands over stdin instead:
     `printf 'uname -a; cat /etc/kobo-version 2>/dev/null || cat /mnt/onboard/.kobo/version\n' | ssh root@<kobo-ip>`
   - `root`'s home in `/etc/passwd` is `/`, so `AuthorizedKeysFile .ssh/authorized_keys` resolves to **`//.ssh/authorized_keys`** (NOT `/root/.ssh/authorized_keys`). Install your public key via stdin:
     ```sh
     PUBKEY="$(cat ~/.ssh/id_ed25519.pub)"
     printf 'mkdir -p /.ssh && chmod 700 /.ssh && printf "%%s\n" %q >> /.ssh/authorized_keys && chmod 600 /.ssh/authorized_keys && sort -u /.ssh/authorized_keys -o /.ssh/authorized_keys\n' "$PUBKEY" | ssh root@<kobo-ip>
     ```
   - **Harden SSH to key-only authentication once `/.ssh/authorized_keys` is verified:** Disable password logins in `/etc/ssh/sshd_config` (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`), verify config and effective root settings (`sshd -t` and `sshd -T`), and reload `sshd` while keeping a test shell open. Because `6.0+` OTAs replace the full `rootfs.img`, re-run SSH hardening after every firmware update.

## 3. Install `Nickelite`, `NickelModManager`, & Paseo Modal Entry (`Kobo.tgz` Only, ~3 min)

1. **Install [`open-source-arena/Nickelite`](https://github.com/open-source-arena/Nickelite) on Firmware `6.0+`:**
   - Download the release ZIP + `SHA256SUMS` matching your **exact** `.kobo/version` / `/etc/kobo-version` build (e.g., `6.0.279225`), verify SHA-256 (`shasum -a 256 -c SHA256SUMS`), and copy `Kobo.tgz` (exact filename — `6.0+` ignores `KoboRoot.tgz`) into `/Volumes/KOBOeReader/.kobo/Kobo.tgz`.
   - **Critical `6.0+` packaging rules:** Never unpack `Kobo.tgz` locally, never stage `.kobo/Kobo.tgz` alongside `.kobo/update.tar` (stage1 `KFMon`), and never leave backup/partial `.so` files inside `/usr/local/Kobo/imageformats/` (Qt 6 auto-loads every `.so` there; failsafe copies go one directory up in `/usr/local/Kobo/`).
   - Safely eject and reboot. Confirm a **Nickelite** tab appears on the Home screen and opens **Nickelite Settings** (configs persist across OTAs under `/mnt/onboard/.adds/nm/`).
   - **Optional mod manager (`NickelModManager`):** Install [`nicoverbruggen/NickelModManager`](https://github.com/nicoverbruggen/NickelModManager) (`Kobo.tgz`) for **More > Manage Mods**, 3s Home boot-failure failsafe, and automatic mod restore across `6.0+` `rootfs.img` OTAs.
2. Expose your Mac loopback Paseo picklist service (`127.0.0.1:${PASEO_PORT}`) safely without opening an unauthenticated LAN listener — recommended: `ssh -N -R 127.0.0.1:8787:127.0.0.1:${PASEO_PORT} root@<kobo-ip>`, or Tailscale Serve / an authenticated proxy registered in `ports.yml`.
3. Reconnect USB and create `/Volumes/KOBOeReader/.adds/nm/paseo` (LF line endings):
   ```text
   menu_item :main    :Paseo Picklists :nickel_wifi:autoconnect
     chain_success                      :nickel_browser:modal:http://127.0.0.1:8787/
   menu_item :browser :Reload          :nickel_browser:modal:http://127.0.0.1:8787/
   menu_item :browser :Quit Browser    :nickel_misc:home
   ```
   - `modal:` preserves the close button without rebooting; `nickel_wifi:autoconnect` begins connecting asynchronously without waiting for DHCP (wait briefly and tap `Reload` if Wi-Fi was asleep). Note `nickel_extras` games/sketchpad, legacy Qt 5 Bluetooth actions, and Pocket/Reading Life are unsupported/removed on Qt 6.
   - **Failsafe uninstall:** Creating an empty file `.adds/nm/uninstall` and rebooting removes `Nickelite` cleanly while keeping `/mnt/onboard/.adds/` configs.

## 4. Qt 6 Cross-Compilation SDK (`kobuild`), Tailscale & Persistent Linux Tooling (`6.0+`)

1. **Pull `kobuild` (`Docker` / `Podman`, digest-pinned after auditing provenance):**
   ```sh
   # Audit upstream provenance first, then pin an immutable @sha256:<digest>
   # (or build locally from an audited commit: CONTAINER_ENGINE=podman ./build.sh nickel-qt6)
   KOBUILD_IMAGE="ghcr.io/nicoverbruggen/kobuild@sha256:<audited-64-hex-digest>"
   docker pull "$KOBUILD_IMAGE"
   ```
2. **Test a `CMake` + `Ninja` build (`:ro` source mount) and verify ARM32 ELF output:**
   ```sh
   mkdir -p build/nickel-qt6
   docker run --rm --user "$(id -u):$(id -g)" \
     -v "$PWD:/src:ro" \
     -v "$PWD/build/nickel-qt6:/build" \
     "$KOBUILD_IMAGE" \
     sh -c 'cmake -S /src -B /build -G Ninja && cmake --build /build'
   file build/nickel-qt6/*.so
   # Expected: ELF 32-bit LSB shared object, ARM, EABI5
   ```
   Study active `6.0+` references: [`nicoverbruggen/kobuild`](https://github.com/nicoverbruggen/kobuild), [`open-source-arena/Nickelite`](https://github.com/open-source-arena/Nickelite), [`nicoverbruggen/NickelModManager`](https://github.com/nicoverbruggen/NickelModManager), [`nicoverbruggen/kobalt`](https://github.com/nicoverbruggen/kobalt), and `KOReader` (`koreader-kobov5` — exit via `Exit -> Reboot device` on `6.0.279225`).
3. **Tailscale, TLS CAs, static userland (`KoboStuff`, `efbpad`), & `rootfs.img` persistence:**
   - Install `/etc/ssl/certs/ca-certificates.crt` (stock firmware ships **no root CA bundle**, breaking TLS in static Go/Rust tools and `tailscaled`).
   - Run **`tailscale set --accept-dns=false`** so Tailscale does not overwrite Kobo's `/etc/resolv.conf`.
   - Understand all three storage tiers: `/var/*` is ephemeral `tmpfs` (reset every boot; bind `/var/run/tailscale/tailscaled.sock` here), FAT32 `/mnt/onboard/.adds/` persists across OTAs without Unix sockets or execute mode bits (and is readable by any USB-connected host), and ext4 rootfs (`/usr/local/`, `/etc/`, `/opt/`, `/.ssh/`) is wiped on every `6.0+` full-`rootfs.img` OTA. Keep static `armv7l` binaries (extracted on host from `KoboStuff` / `efbpad` — never via `.kobo/KoboRoot.tgz`), configs, public key backups, and re-seed scripts on `/mnt/onboard/.adds/`, and copy executables to `/opt/bin/` with `chmod 755` for execution. After an OTA wipes `rcS` (while `.kobo/ssh-enabled` and `.adds/` persist), bootstrap your re-seed script once via interactive SSH or a `Nickelite` `cmd_spawn` entry, restoring `/.ssh/authorized_keys` **before** hardened `sshd_config`, `/etc/ssl/certs/ca-certificates.crt`, and `/etc/init.d/rcS`. For Tailscale node identity, **prefer re-authenticating after OTAs via an auth key in `sudo-secretspec`** (copying `tailscaled.state` to FAT32 `/mnt/onboard/.adds/` exposes the node WireGuard private key to USB hosts). Start daemons with `nohup setsid` and run `sync` before rebooting.

## 5. Secrets & Host Credential Names

- Never commit passwords, Tailscale auth keys, or `.env` files to this repository.
- Reference secret names only (e.g., `KOBO_SSH_ROOT_PASSWORD`, `KOBO_TAILSCALE_AUTHKEY`) and resolve values at runtime through `sudo-secretspec` (`sudo-secretspec run` / `sudo-secretspec get`).

## 6. Smoke Check & Pass Criteria

Run against an explicit target host (never assume a default IP):

```sh
just -f qa/Justfile qa-doctor
just -f qa/Justfile qa-connect <kobo-host> 22
```

**Pass criteria:**
- `qa-doctor` reports `ssh`, `just`, and `python3` available (`exit 0`).
- `qa-connect` outputs Linux `armv7l` kernel info (`uname -a`), `/mnt/onboard` disk status, and `6.0.279225+` from `/etc/kobo-version` or `.kobo/version` (`exit 0`), proving non-interactive stdin-piped command execution works end-to-end.
- Opening **Nickelite** -> `Paseo Picklists` renders the host URL inside Nickel's `6.0+` Chromium modal browser (`HTTP 200`, no blank white page, close button returns cleanly to Nickel).
