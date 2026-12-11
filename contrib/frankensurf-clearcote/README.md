# frankensurf-clearcote

An optional [Frankensurf](https://github.com/yail259/frankensurf) provider plugin for
[Clearcote](https://github.com/clearcotelabs/clearcote-browser), Clearcote Labs' anti-fingerprint
Chromium. The browser and its SDK are open source (BSD-3-Clause).

It's a separate plugin because it brings its own browser: the `clearcote` SDK downloads a Clearcote
build from the project's GitHub releases the first time it starts, and checks its SHA-256.
`pip install frankensurf` never installs it, and it never runs until you trust it.

```bash
pip install "frankensurf-clearcote @ git+https://github.com/yail259/frankensurf#subdirectory=contrib/frankensurf-clearcote"
frankensurf plugins trust provider clearcote frankensurf-clearcote
frankensurf read "https://www.example.com/search?q=lamp" --provider clearcote
```

Clearcote ships Windows x64 and Linux x64 builds; on macOS the SDK runs its Docker image instead.
It hasn't been through Frankensurf's benchmarks yet, so there are no figures here. Setup and
options: [frankensurf.dev/docs/integrations/clearcote](https://frankensurf.dev/docs/integrations/clearcote/).

`FRANKENSURF_CLEARCOTE_HEADLESS=1` runs it without a window (the default on Linux with no display);
`FRANKENSURF_CLEARCOTE_HEADED=1` always shows it. `FRANKENSURF_CLEARCOTE_FINGERPRINT=seed` keeps one
browser identity across sessions; without it Clearcote picks its own.
