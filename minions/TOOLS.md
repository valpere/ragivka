# Minions

Agent-only helpers. Nothing (hooks, CI, services) may depend on them.

- `minions/fr rounds <pr>` — runs the three /fix-review Ollama cloud rounds on a PR diff and prints findings plus `RUN_DIR`.
- `minions/fr log <pr> <run-dir> <confirmed> <escalated> <dismissed> <added>` — appends round and arbiter rows to the fix-review telemetry.
