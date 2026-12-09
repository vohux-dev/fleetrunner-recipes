# FleetRunner Recipes & AI Agent Guardrails (`vohux-dev/fleetrunner-recipes`)

Curated, Touch ID-governed `launchd` background job recipes, declarative hardware/mount preconditions, and `envKeychain` patterns for **Claude Code**, **Cursor**, **OpenAI Codex**, and **Google Antigravity** using [FleetRunner](https://vohux.com/fleetrunner) (`v2.0.0`, Developer ID signed & Apple notarized DMG: [FleetRunner-2.0.0.dmg](https://downloads.vohux.com/fleetrunner/FleetRunner-2.0.0.dmg) or `brew install --cask medlars/tap/fleetrunner`).

## Why Route Agent Jobs Through FleetRunner?

- **Zero silent `~/Library/LaunchAgents/*.plist` sprawl:** AI coding agents call `propose_job` or `import_plist` instead of writing raw plists, or install directly from the in-app **1-Click Recipes Gallery** (`Cmd+Shift+R`).
- **Physical Touch ID (`LAContext`) signing:** Every job's exact `argv` and SHA-256 hash are bound into an Ed25519 ledger (`request_owner_approval`) before it can ever run.
- **Zero plaintext secrets on disk:** Credentials bind by macOS Keychain account name via `envKeychain`.
- **Smart Hardware & Environment Preconditions (`v2.0`):** Gate backups and sync jobs on `requiresMount`, `requiresNetwork`, `requiresACPower`, `minBatteryPercent`, and `preventIdleSleep`, with `onSuccess` / `onFailure` job chaining.

## Recipes

| Recipe | Schedule / Trigger | Key Pattern | File |
| :--- | :--- | :--- | :--- |
| **Restic / NAS Encrypted Backup** | Daily `02:15` | `requiresMount` + `requiresACPower` + `preventIdleSleep` + `envKeychain` | [`recipes/restic-nas-backup.json`](recipes/restic-nas-backup.json) |
| **Homebrew Weekly Maintenance** | Sun `04:00` | `requiresNetwork` + `requiresACPower` + low-priority I/O | [`recipes/homebrew-maintenance.json`](recipes/homebrew-maintenance.json) |
| **Local Ollama Warm-Up** | Every 30 minutes | `requiresACPower` Apple Silicon local LLM probe | [`recipes/ollama-local-warmup.json`](recipes/ollama-local-warmup.json) |
| **AI Morning Digest** | Daily `07:30` | `envKeychain` + `requiresNetwork` + failure webhook | [`recipes/ai-morning-digest.json`](recipes/ai-morning-digest.json) |
| **Git Mirror & Backup** | Every 6 hours | Clean exit codes, non-interactive SSH | [`recipes/git-backup.json`](recipes/git-backup.json) |
| **Log Rotation & Prune** | Daily `03:15` | Bounded stderr/stdout cleanup | [`recipes/log-rotation.json`](recipes/log-rotation.json) |
| **Nightly Health Check** | Daily `02:00` | Read-only endpoint & disk probe | [`recipes/nightly-health-check.json`](recipes/nightly-health-check.json) |
| **Watch-Path Sync** | `watchPaths` trigger | Debounced local sync without polling | [`recipes/watch-path-sync.json`](recipes/watch-path-sync.json) |
| **Keychain Secret Binding** | Daily `08:30` | `envKeychain` zero-plaintext injection | [`recipes/keychain-secret-binding.json`](recipes/keychain-secret-binding.json) |
| **Load Governor & Crash Breaker** | Every 15 minutes | Nice/QoS cap + auto-quarantine on loop | [`recipes/load-governor-crash-breaker.json`](recipes/load-governor-crash-breaker.json) |
| **Nightly VerdictUI SARIF Audit** | Daily `02:30` | Deterministic UI verification + SARIF 2.1.0 output | [`recipes/verdictui-nightly-ui-audit.json`](recipes/verdictui-nightly-ui-audit.json) |

## Drop-In Claude Code / Agent Routing Rule

Copy [`.claude/rules/fleetrunner-routing.md`](.claude/rules/fleetrunner-routing.md) into your project's `.claude/rules/` directory to quarantine all agent-created background tasks behind FleetRunner Touch ID approval.
