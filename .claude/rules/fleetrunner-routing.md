# Background Job Routing Rule (FleetRunner)

- Never write `*.plist` files directly into `~/Library/LaunchAgents` or `/Library/LaunchDaemons`, and never run `launchctl bootstrap` or `launchctl load` to install ad-hoc background tasks.
- Route every scheduled, interval, calendar, watch-path, or continuous background job through the `fleetrunner` MCP server (`propose_job`, `import_plist`, `edit_schedule`, `request_owner_approval`).
- Never place plaintext API keys or tokens in job `env` dictionaries; bind secrets by macOS Keychain account name via `envKeychain`.
