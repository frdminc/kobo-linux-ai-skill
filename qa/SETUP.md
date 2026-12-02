# Kobo Device Developer Setup & Onboarding (`qa/SETUP.md`)

Self-contained guide to prepare a **Firmware `6.x` (`6.0.279225+`, e.g., Clara Colour `kobo12`)** Rakuten Kobo e-reader for software development and connect it to the host Paseo picklist server and `kobuild:nickel-qt6` SDK (with legacy `4.x` notes where different).

## 0. Upgrade to `6.x`, USB Backup, & Configuration Baseline (~5 min)

1. **Upgrade Clara Colour (`kobo12`) to Firmware `6.0.279225+`:** `More > Settings > Device information > Check for updates` (or sideload the `kobo12` `6.0+` update ZIP into `.kobo/`).
   - **Data-loss warning:** On `5.18.270971` or `6.0.274403`, never roll back, factory reset, or **sign out** if sideloaded books vanished — upgrade directly forward to `6.0.279225+` per Kobo support guidance.
   - **Custom bootcount rule:** On `5.x`/`6.x` direct non-Nickel custom boots, run `bootcount-ctl reset` within 4 boots or startup displays a factory-reset prompt whose tap wipes `/mnt/onboard` and userdata.
2. Connect the Kobo to the Mac with a verified **data-capable USB-C / micro-USB cable** and tap **Connect** on the device screen.
3. Back up `.kobo` and `.adds` on `/Volumes/KOBOeReader` to a local backup directory outside this repository before changing any files (`mkdir -p ~/kobo-backups/$(date +%Y%m%d) && rsync -a /Volumes/KOBOeReader/.kobo /Volumes/KOBOeReader/.adds ~/kobo-backups/$(date +%Y%m%d)/`).
4. Record exact build info from `More > Settings > Device information` or `/Volumes/KOBOeReader/.kobo/version` (and `/etc/kobo-version` over SSH). Legacy `4.x` (`4.45.x`–`4.46.x`) uses `KoboRoot.tgz` and official [`pgaskin/NickelMenu`](https://pgaskin.net/NickelMenu/).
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
- Optional while plugged in on a trusted desk: `[DeveloperSettings] ForceWifiOn=true` keeps Wi-Fi awake between sleeps (watch battery drain; note MTK Kobos can freeze if suspended while charging in Nickel).
- **Do NOT set `FullScreenBrowser=true`** — it removes the exit button and traps Nickel inside the browser until reboot. Use `Nickelite` / `NickelMenu`'s `nickel_browser:modal:<url>` instead.
- Optional hidden diagnostics: search `devmodeon` (Annotations) in Nickel to reveal `Settings > Device information > Developer options` (`devmodeoff` hides it; note `devmodeon` opens unauthenticated telnet on `4.x` — never join untrusted Wi-Fi while active).

## 2. Enable Root SSH Access & Harden Keys (~5 min)

### Stock OpenSSH (`6.x` Clara Colour `kobo12` & MTK `4.x`)

1. With USB connected, create an empty file named `ssh-enabled` inside `/Volumes/KOBOeReader/.kobo/` (renaming `ssh-disabled` if present), safely eject, and reboot the Kobo.
2. Find the Kobo's IP (`Settings > Device information > IP address`, or your router lease) and connect interactively once from the Mac to set a `root` password (`ssh root@<kobo-ip>`). Store any fleet password in **`sudo-secretspec`** (use the `secretspec` / `sudo-secretspec` skill; never commit passwords, `.env` files, or personal IPs).
3. **Verify `6.x` version and work around `ForceCommand` + `HOME=/`:**
   - `sshd_config` enforces `ForceCommand /etc/ssh/initial_ssh_setup.sh` for `root`, so `ssh root@<ip> "cmd"`, `scp`, `sftp`, and `ssh-copy-id` fail. Pipe commands over stdin instead:
     `printf 'uname -a; cat /etc/kobo-version 2>/dev/null || cat /mnt/onboard/.kobo/version\n' | ssh root@<kobo-ip>`
   - `root`'s home in `/etc/passwd` is `/`, so `AuthorizedKeysFile .ssh/authorized_keys` resolves to **`//.ssh/authorized_keys`** (NOT `/root/.ssh/authorized_keys`). Install your public key via stdin:
     ```sh
     PUBKEY="$(cat ~/.ssh/id_ed25519.pub)"
     printf 'mkdir -p /.ssh && chmod 700 /.ssh && printf "%%s\n" %q >> /.ssh/authorized_keys && chmod 600 /.ssh/authorized_keys && sort -u /.ssh/authorized_keys -o /.ssh/authorized_keys\n' "$PUBKEY" | ssh root@<kobo-ip>
     ```
   - **Harden SSH to key-only authentication once `/.ssh/authorized_keys` is verified:** Community reports note firmware/mod states where `root` has an empty or cleared password; disable password logins in `/etc/ssh/sshd_config` (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`), verify config and effective root settings (`sshd -t` and `sshd -T`), and reload `sshd` while keeping a test shell open. Because `6.x` OTA updates replace the full `rootfs.img`, re-run SSH hardening after firmware updates.

### Legacy `4.x` KOReader Dropbear SSH (Port `2222`; unsupported on `5.x`/`6.x`)

1. On `4.x`, install [KOReader](https://github.com/koreader/koreader/wiki/Installation-on-Kobo-devices) (MobileRead `t=314220` one-click ZIP; `5.x`/`6.x` uses `koreader-kobov5-*.zip` where built-in KOReader SSH is reported unsupported).
2. Inside KOReader on `4.x`: `Tools (cog) > Network > SSH server`, configure key/port (`2222`), and enable (`sftp -P 2222` and `scp -s -P 2222`).

## 3. Install `Nickelite` (`6.x`), `NickelModManager`, & Paseo Modal Entry (~3 min)

1. **Install [`open-source-arena/Nickelite`](https://github.com/open-source-arena/Nickelite) on Firmware `6.x`:**
   - Download the release ZIP + `SHA256SUMS` matching your **exact** `.kobo/version` / `/etc/kobo-version` build (e.g., `6.0.279225`), verify SHA-256 (`shasum -a 256 -c SHA256SUMS`), and copy `Kobo.tgz` (exact filename — `6.x` ignores `KoboRoot.tgz`) into `/Volumes/KOBOeReader/.kobo/Kobo.tgz`.
   - **Critical `6.x` packaging rules:** Never unpack `Kobo.tgz` locally, never stage `.kobo/Kobo.tgz` alongside `.kobo/update.tar` (stage1 `KFMon`), and never leave backup/partial `.so` files inside `/usr/local/Kobo/imageformats/` (Qt 6 auto-loads every `.so` there; failsafe copies go one directory up in `/usr/local/Kobo/`).
   - Safely eject and reboot. Confirm a **Nickelite** tab appears on the Home screen and opens **Nickelite Settings** (configs persist under `/mnt/onboard/.adds/nm/`).
   - **Optional mod manager (`NickelModManager`):** Install [`nicoverbruggen/NickelModManager`](https://github.com/nicoverbruggen/NickelModManager) (`Kobo.tgz`) for **More > Manage Mods**, 3s Home boot-failure failsafe, and automatic mod restore across `6.x` `rootfs.img` OTA updates.
   - **Legacy `4.x`:** Copy `KoboRoot.tgz` from [`pgaskin/NickelMenu`](https://github.com/pgaskin/NickelMenu/releases) into `/Volumes/KOBOeReader/.kobo/KoboRoot.tgz` instead.
2. Expose your Mac loopback Paseo picklist service (`127.0.0.1:${PASEO_PORT}`) safely without opening an unauthenticated LAN listener — recommended: `ssh -N -R 127.0.0.1:8787:127.0.0.1:${PASEO_PORT} root@<kobo-ip>`, or Tailscale Serve / an authenticated proxy registered in `ports.yml`.
3. Reconnect USB and create `/Volumes/KOBOeReader/.adds/nm/paseo` (LF line endings):
   ```text
   menu_item :main    :Paseo Picklists :nickel_wifi:autoconnect
     chain_success                      :nickel_browser:modal:http://127.0.0.1:8787/
   menu_item :browser :Reload          :nickel_browser:modal:http://127.0.0.1:8787/
   menu_item :browser :Quit Browser    :nickel_misc:home
   ```
   - `modal:` preserves the close button without rebooting; `nickel_wifi:autoconnect` begins connecting asynchronously without waiting for DHCP (wait briefly and tap `Reload` if Wi-Fi was asleep).
   - **Failsafe uninstall:** Creating an empty file `.adds/nm/uninstall` and rebooting removes `Nickelite` / `NickelMenu` cleanly while keeping `/mnt/onboard/.adds/` configs.

## 4. Qt 6 Cross-Compilation SDK (`kobuild`) & Persistence on `6.x`

1. **Pull `kobuild` (`Docker` / `Podman`):**
   ```sh
   docker pull ghcr.io/nicoverbruggen/kobuild:nickel-qt6
   # (ghcr.io/nicoverbruggen/kobuild:qt6 is a supported compatibility alias;
   # or build locally with: CONTAINER_ENGINE=podman ./build.sh nickel-qt6)
   ```
2. **Test a `CMake` + `Ninja` build and verify ARM32 ELF output:**
   ```sh
   docker run --rm -v "$PWD:/work" -w /work ghcr.io/nicoverbruggen/kobuild:nickel-qt6 \
     sh -c 'cmake -S . -B build/nickel-qt6 -G Ninja && cmake --build build/nickel-qt6'
   file build/nickel-qt6/*.so
   # Expected: ELF 32-bit LSB shared object, ARM, EABI5
   ```
   Study active `6.x` references: [`nicoverbruggen/kobuild`](https://github.com/nicoverbruggen/kobuild), [`open-source-arena/Nickelite`](https://github.com/open-source-arena/Nickelite), [`nicoverbruggen/NickelModManager`](https://github.com/nicoverbruggen/NickelModManager), [`nicoverbruggen/kobalt`](https://github.com/nicoverbruggen/kobalt), and `KOReader` (`koreader-kobov5`).
3. **Tailscale, TLS CAs & `rootfs.img` persistence:**
   - Install `/etc/ssl/certs/ca-certificates.crt` (stock firmware ships **no root CA bundle**, breaking TLS in static Go/Rust tools and `tailscaled`).
   - `/var/*` is ephemeral `tmpfs` (reset every boot), and `6.x` OTAs replace the full `rootfs.img` (wiping `/usr/local/`, `/etc/`, `/opt/`). Keep custom binaries, configs, and scripts on `/mnt/onboard/.adds/`, keep an idempotent re-provision script on host for `/etc/init.d/rcS` / CA / `sshd_config`, start daemons with `nohup setsid`, and run `sync` before rebooting.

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
- `qa-connect` outputs Linux `armv7l` kernel info (`uname -a`), `/mnt/onboard` disk status, and `/etc/kobo-version` or `.kobo/version` (`exit 0`), proving non-interactive stdin-piped command execution works end-to-end.
- Opening **Nickelite** (or `NickelMenu` on `4.x`) -> `Paseo Picklists` renders the host URL inside Nickel's modal browser (`HTTP 200`, no blank white page, close button returns cleanly to Nickel).
