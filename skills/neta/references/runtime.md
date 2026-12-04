# Local Workspace Integration (Runtime)

Use `neta runtime` (not `local`). It never falls back to the Home Space—the target must be a local-Runtime-capable Space (or create one on `up` with `-n --name "<Name>"`). `--harness` accepts `pi`, `codex`, `claude`, `workbuddy`, `cursor`, and `antigravity` (repeatable).

Connecting grants Space collaborators command execution under the current OS user; always confirm the project directory, target Space, and permission scope with the user beforehand.

```bash
# Connect and start in the background (pass --no-display when screen sharing is not needed)
neta runtime up <projectDir> --space <localSpaceId> --harness <claude|codex|cursor|antigravity|pi|workbuddy> --no-display -d --json

# Check status and diagnostic logs
neta runtime status --space <localSpaceId> --json
neta runtime logs --space <localSpaceId> --limit 20 --json

# Import earlier local conversations (preview with --dry-run first; prefer scoping to --session <id>)
neta runtime import <projectDir> --space <localSpaceId> --harness <claude|codex|…> --session <id> --dry-run --json

# Pause native session sync / stop the local Runtime (retains uploaded data)
neta runtime detach --space <localSpaceId> --json
neta runtime down --space <localSpaceId>
```

Note: Do not pass `--yes` without explicit user consent (it auto-authorizes local execution, native session sync, and screen sharing). Exit code `2` from `runtime up` means background connection is still in progress—check `status` / `logs` instead of spawning duplicates.
