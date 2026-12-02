# Contributing to `frdminc/kobo-linux-ai-skill`

Contributions to the Kobo Linux AI skill, documentation, QA harness, and future Paseo picklist web interface are welcome via pull requests.

## Workflow & Standards

1. **Branch & PRs:** Fork the repository, create a topic branch off `main`, keep changes focused, and open a PR against `main`.
2. **Strict Firmware `6.0+` Policy (`6.0.279225+` ONLY — `< 6.0` prohibited):** Do not add, build, test, package, or maintain fallbacks for deprecated `< 6.0` firmware (`KoboRoot.tgz`, Qt 5 / `NickelTC` / `kobuild:nickel-qt5`, Qt 5 `NickelMenu`, `kobopatch`, Dropbear `:2222`, or `QtWebKit` ES5 caps). Native UI hooks/plugins must target Qt 6 (provenance-audited `@sha256:` digest-pinned `kobuild` `nickel-qt6`, `:ro` source mount), package via `.kobo/Kobo.tgz`, keep `/usr/local/Kobo/imageformats/` free of backup/partial `.so` files (failsafes belong in `/usr/local/Kobo/`), and store persistent files under `/mnt/onboard/.adds/`. Baseline web UI views on server-rendered HTML + `<form method="POST">` targeting `6.0+` Chromium WebEngine with stark `#000`/`#fff` high-contrast styling.
3. **E-ink consent invariants:** Never auto-submit picklist choices on tap, never execute unescaped agent/PR text as HTML or script, and never collect secrets through web forms.
4. **Device & QA hygiene:** Keep [`qa/Justfile`](qa/Justfile) parameterized by explicit target host on stock SSH port `22`; never commit personal IP addresses, Tailscale hostnames, passwords, `.env` files, or local `/Users/<name>` paths.
5. **Local checks before opening a PR:**
   - Run `just -f qa/Justfile qa-doctor`.
   - Verify `CLAUDE.md` symlinks to `AGENTS.md`, `AGENTS.md` stays at or under 200 lines, and all relative Markdown links resolve cleanly (the `.github/workflows/lint.yml` check runs the same validations in CI).
