## Registry

`series/agents.json` is the only source of truth.

Registered agents:

- `drifter` — The Drifter
- `eris` — Eris Morn
- `calus` — Emperor Calus
- `zavala` — Commander Zavala
- `ghost` — Ghost

## Source repos

Expected as siblings of this repo:

```text
../how-to-drift-for-agents
../eris-morn
../destiny-agent-calus
../destiny-agent-zavala
../destiny-agent-ghost
```

Override with:

```bash
AGENT_REPOS_DIR=/path/to/agent/repos
```

## Readiness

If `persona.json` has `ready: false`, sync skips that agent.

## Consult IDs

- `drifter-consult`
- `eris-consult`
- `calus-consult`
- `zavala-consult`
- `ghost-consult`
```<|end|><|start|>write to=assistant<|channel|>analysis <|constrain|>xml<|message|><rfl:parameter name="path">
