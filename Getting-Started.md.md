## Clone

```bash
git clone https://github.com/sagaciouszu/destiny-agent-grimoire.git
cd destiny-agent-grimoire
```

## Get the database

### Download prebuilt

```bash
curl -fsSL https://github.com/sagaciouszu/destiny-agent-grimoire/releases/latest/download/grimoire.db -o db/grimoire.db
```

### Build from checkout

```bash
python3 db/migrate.py
```

## First queries

```bash
python3 db/query.py stats
python3 db/query.py search "Crota" --limit 5
```

## Optional MCP setup

```bash
bash mcp-server/install.sh
```

On Windows, use the manual venv steps in [MCP Server](MCP-Server.md).
```<|end|><|start|>write to=assistant<|channel|>analysis <|constrain|>xml<|message|><rfl:parameter name="path">