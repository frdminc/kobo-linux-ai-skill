# Kobo Device Developer Setup & Onboarding (`qa/SETUP.md`)

Self-contained guide to prepare a Rakuten Kobo e-reader for software development and connect it to the host Paseo picklist server.

## 0. Prerequisites & Safety Backup (USB First)

1. Connect the Kobo to the Mac with a verified **data-capable USB-C / micro-USB cable** and tap **Connect** on the device screen.
2. Back up `.kobo` and `.adds` on `/Volumes/KOBOeReader` to a local backup directory outside this repository before changing any files (example: `mkdir -p ~/kobo-backups/$(date +%Y%m%d) && rsync -a /Volumes/KOBOeReader/.kobo /Volumes/KOBOeReader/.adds ~/kobo-backups/$(date +%Y%m%d)/`).
3. Record device model and firmware version from `More > Settings > Device information`:
   - **Firmware `4.x` (`4.45.x`–`4.46.x`, Qt5 + `QtWebKit`):** Recommended target. Uses `KoboRoot.tgz` and official [pgaskin/NickelMenu](https://pgaskin.net/NickelMenu/). Decline optional `6.0` beta update prompts.
   - **Firmware `5.x` / `6.x` (`6.0.279225+`, Qt6 + Chromium):** Uses `update.tar` and requires the Qt6 NickelMenu fork (`Kobo.tgz`, `nicoverbruggen/NickelMenu` `fork-v1.4+`) + `koreader-kobov5` builds (note direct custom launchers must call `bootcount-ctl reset` within 4 boots or Nickel shows a factory-reset prompt whose tap wipes `/mnt/onboard` and userdata). On `5.18.270971` or `6.0.274403`, never roll back, factory reset, or sign out if sideloaded books vanished — upgrade forward to `6.0.279225+` per Kobo support guidance.
4. Always use Unix **LF** line endings in `.kobo/Kobo/Kobo eReader.conf` and `.adds/nm/*`, and **safely eject** (`diskutil eject /Volumes/KOBOeReader`) before unplugging.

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
- **Do NOT set `FullScreenBrowser=true`** — it removes the exit button and traps Nickel inside the browser until reboot. Use `NickelMenu`'s `nickel_browser:modal:<url>` instead.
- Optional hidden diagnostics: search `devmodeon` (Annotations) in Nickel to reveal `Settings > Device information > Developer options` (`devmodeoff` hides it; note `devmodeon` opens unauthenticated telnet on `4.x` — never join untrusted Wi-Fi while active).

## 2. Enable SSH Access

### Option A: Stock OpenSSH (MediaTek Kobos e.g. Clara Colour / Clara BW / Libra Colour)

1. Over USB, look in `/Volumes/KOBOeReader/.kobo/`: rename `ssh-disabled` -> `ssh-enabled`, safely eject, and reboot the Kobo.
2. Find the Kobo's IP (`Settings > Device information > IP address`, or your router lease) and connect from the Mac: `ssh root@<kobo-ip>`.
3. First login prompts to set a `root` password. Store any fleet password in **`sudo-secretspec`** (use the `secretspec` / `sudo-secretspec` skill; never commit passwords, `.env` files, or personal IPs).
4. **Stock SSH quirks you MUST account for:**
   - `sshd_config` enforces `ForceCommand /etc/ssh/initial_ssh_setup.sh` for `root`, so `ssh root@<ip> "cmd"`, `scp`, `sftp`, and `ssh-copy-id` fail. Pipe commands over stdin instead:
     `printf 'uname -a\n' | ssh root@<kobo-ip>`
   - `root`'s home in `/etc/passwd` is `/`, so `AuthorizedKeysFile .ssh/authorized_keys` resolves to **`//.ssh/authorized_keys`** (NOT `/root/.ssh/authorized_keys`). Install your public key via stdin:
     ```sh
     PUBKEY="$(cat ~/.ssh/id_ed25519.pub)"
     printf 'mkdir -p /.ssh && chmod 700 /.ssh && printf "%%s\n" %q >> /.ssh/authorized_keys && chmod 600 /.ssh/authorized_keys && sort -u /.ssh/authorized_keys -o /.ssh/authorized_keys\n' "$PUBKEY" | ssh root@<kobo-ip>
     ```
   - **Harden SSH to key-only authentication once `/.ssh/authorized_keys` is verified:** Community reports note firmware/mod states where `root` has an empty or cleared password; disable password logins in `/etc/ssh/sshd_config` (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`), verify config and effective root settings (`sshd -t` and `sshd -T`), and reload `sshd` while keeping a test shell open.

### Option B: KOReader Dropbear SSH (SFTP/SCP Channel on Port `2222`)

1. Install [KOReader](https://github.com/koreader/koreader/wiki/Installation-on-Kobo-devices) (on `4.x`, the MobileRead one-click ZIP bundles `KFMon` + `NickelMenu` + `KOReader`).
2. Inside KOReader: `Tools (cog) > Network > SSH server`, configure public key / port (`2222`), and enable. Standard `sftp -P 2222` and `scp -s -P 2222` (forcing SFTP subsystem on modern OpenSSH clients) work while KOReader is open (reported unsupported on `5.x`/`6.x`).

## 3. Install `NickelMenu` & Paseo Modal Browser Entry

1. **Firmware `4.x`:** Download `KoboRoot.tgz` from [pgaskin/NickelMenu releases](https://github.com/pgaskin/NickelMenu/releases), copy it into `/Volumes/KOBOeReader/.kobo/KoboRoot.tgz`, safely eject, and let the Kobo reboot. (Firmware `6.x` uses `Kobo.tgz` from `nicoverbruggen/NickelMenu` instead.)
2. Expose your Mac loopback Paseo picklist service (`127.0.0.1:${PASEO_PORT}`) safely without exposing an unauthenticated LAN listener — recommended: `ssh -N -R 127.0.0.1:8787:127.0.0.1:${PASEO_PORT} root@<kobo-ip>`, or Tailscale Serve / an authenticated proxy registered in `ports.yml`.
3. Reconnect USB and create `/Volumes/KOBOeReader/.adds/nm/paseo` (LF line endings):
   ```text
   menu_item :main    :Paseo Picklists :nickel_wifi:autoconnect
     chain_success                      :nickel_browser:modal:http://127.0.0.1:8787/
   menu_item :browser :Reload          :nickel_browser:modal:http://127.0.0.1:8787/
   menu_item :browser :Quit Browser    :nickel_misc:home
   ```
   - `modal:` preserves the close button on `4.23+` without rebooting.
   - `nickel_wifi:autoconnect` begins connecting asynchronously and does not wait for DHCP before opening the modal browser; wait briefly and tap `Reload` once associated (or serve a retry landing page).
   - **Failsafe uninstall:** Creating an empty file `.adds/nm/uninstall` and rebooting removes `NickelMenu` cleanly.

## 4. Tailscale & TLS CA Bundle (Remote / Persistent Access)

1. **CA bundle required:** Stock Kobo firmware ships **no root CA bundle**, so static Go/Rust HTTPS clients (including `tailscaled`) fail TLS verification unless `/etc/ssl/certs/ca-certificates.crt` is installed first.
2. **`tmpfs` pitfall:** `/var/lib`, `/var/log`, and `/var/run` reset on every reboot. Store `tailscaled` state under `/etc` or `/opt`, start boot daemons via `nohup setsid`, and run `sync` before rebooting.
3. **Easiest start:** Use KOReader's [`tailscale.koplugin`](https://github.com/victoria-riley-barnett/koreader-tailscale) (`Settings > Network > Tailscale VPN`), or install a boot-hooked static `tailscaled` (`videah/kobo-tailscale`) over SSH after testing on LAN.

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
- `qa-connect` outputs Linux `armv7l` kernel info (`uname -a`) and `Nickel` / `/mnt/onboard` disk status over SSH (`exit 0`), proving non-interactive stdin-piped command execution works end-to-end.
- Opening `Paseo Picklists` in `NickelMenu` renders the host URL inside Nickel's modal browser (`HTTP 200`, no blank white page, close button returns cleanly to Nickel).
