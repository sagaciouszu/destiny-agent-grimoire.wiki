## Sync agents

All platforms:

```bash
bash scripts/sync-live-agents.sh
```

### Dry run

All platforms:

```bash
bash scripts/sync-live-agents.sh --dry-run
```

### OpenClaw target

All platforms:

```bash
bash scripts/sync-live-agents.sh --openclaw
```

## Environment variables

- `AGENT_REPOS_DIR`
- `SERIES_MANIFEST`
- `OPENCODE_AGENTS`
- `OPENCLAW_ROOT`
- `NO_RELOAD=1`

## Default destination

```text
~/.config/opencode/agents
```

## Agent setup example: Eris Morn

Linux/macOS:

```bash
cd eris-morn
bash setup.sh /path/to/destiny-agent-grimoire --no-mcp
```

Windows:

```bat
cd eris-morn
bash setup.sh path\to\destiny-agent-grimoire --no-mcp
```

If `ln -s` fails on Windows, create a junction:

```bat
mklink /J lore path\to\destiny-agent-grimoire
```

## Agent layout

Each ready agent gets:

- `agents/<id>.md`
- `agents/<id>-consult.md`
- `agents/<id>/`

Non-primary Markdown files are marked `disabled: true`.
```<|end|><|start|>write to=assistant<|channel|>analysis <|constrain|>xml<|message|><rfl:parameter name="path">
