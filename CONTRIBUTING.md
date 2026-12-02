# Contributing to `frdminc/kobo-linux-ai-skill`

Contributions to the Kobo Linux AI skill, documentation, QA harness, and future Paseo picklist web interface are welcome via pull requests.

## Workflow & Standards

1. **Branch & PRs:** Fork the repository, create a topic branch off `main`, keep changes focused, and open a PR against `main`.
2. **Firmware `6.x` primary & `4.x` browser safety:** Native UI hooks/plugins must target Qt 6 (`kobuild:nickel-qt6` / `kobuild:qt6`), package via `.kobo/Kobo.tgz`, keep `/usr/local/Kobo/imageformats/` free of backup/partial `.so` files (failsafes belong in `/usr/local/Kobo/`), and keep persistent files under `/mnt/onboard/.adds/`. Keep web UI views functional in server-rendered HTML + `<form method="POST">` with optional strict ES5 JavaScript (`var`, `function`, `XMLHttpRequest`) and stark `#000`/`#fff` high-contrast styling for both `6.x` Chromium and legacy `4.x` `QtWebKit`.
3. **E-ink consent invariants:** Never auto-submit picklist choices on tap, never execute unescaped agent/PR text as HTML or script, and never collect secrets through web forms.
4. **Device & QA hygiene:** Keep [`qa/Justfile`](qa/Justfile) parameterized by explicit target host and port; never commit personal IP addresses, Tailscale hostnames, passwords, `.env` files, or local `/Users/<name>` paths.
5. **Local checks before opening a PR:**
   - Run `just -f qa/Justfile qa-doctor`.
   - Verify `CLAUDE.md` symlinks to `AGENTS.md`, `AGENTS.md` stays at or under 200 lines, and all relative Markdown links resolve cleanly (the `.github/workflows/lint.yml` check runs the same validations in CI).
