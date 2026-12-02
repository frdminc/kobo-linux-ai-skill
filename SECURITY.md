# Security Policy

## Reporting a Vulnerability

Please report security vulnerabilities privately through GitHub Private Vulnerability Reporting:

- [Open a private security advisory](https://github.com/frdminc/kobo-linux-ai-skill/security/advisories/new)

Please do **not** open public issues for suspected security vulnerabilities, SSH/Tailscale exposure flaws, XSS or prompt-injection bugs in the e-ink picklist front-end, or credential boundary bypasses.

## Scope & Trust Boundaries

- **No committed secrets or device addresses:** Device passwords, Tailscale auth keys, SSH private keys, and personal LAN/Tailscale IPs must never be committed to this repository. Resolve device credentials only through [`sudo-secretspec`](https://github.com/frdminc/sudo-secretspec) at runtime.
- **Kobo SSH hardening:** Harden stock OpenSSH to key-only authentication (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`) in `/etc/ssh/sshd_config` after verifying `/.ssh/authorized_keys` login, and never leave `devmodeon` unauthenticated telnet active on untrusted networks.
- **Picklist web UI boundary:** Render untrusted agent prompts, branch names, and PR metadata as HTML-escaped inert data; keep interactive decisions behind an explicit `POST` **Submit** button with an idempotent `requestId`/`decisionRevision` token; expose loopback host services (`127.0.0.1`) to Kobo only via a reverse SSH tunnel, Tailscale Serve, or an authenticated proxy.
