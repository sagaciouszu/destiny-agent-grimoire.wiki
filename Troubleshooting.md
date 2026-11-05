## Database missing

All platforms:

```bash
python3 db/migrate.py
```

## Agent not appearing in OpenCode

1. Restart OpenCode.
2. Re-run:

```bash
bash scripts/sync-live-agents.sh
```

3. Verify files exist:

```text
~/.config/opencode/agents/eris.md
```

## MCP not connecting

Linux/macOS:

```bash
mcp-server/run.sh
```

Windows:

```bat
mcp-server\run.cmd
```

Verify OpenCode config:

```text
~/.config/opencode/opencode.json
```

## Lore directory left behind

Delete it manually and re-run sync.
```<|end|><|start|>write to=assistant<|channel|>analysis <|constrain|>xml<|message|><rfl:parameter name="path">
