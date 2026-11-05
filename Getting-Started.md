## Clone

All platforms:

```bash
git clone https://github.com/sagaciouszu/destiny-agent-grimoire.git
cd destiny-agent-grimoire
```

## Get the database

### Download prebuilt

Linux/macOS:

```bash
curl -fsSL https://github.com/sagaciouszu/destiny-agent-grimoire/releases/latest/download/grimoire.db -o db/grimoire.db
```

Windows PowerShell:

```powershell
curl.exe -fsSL https://github.com/sagaciouszu/destiny-agent-grimoire/releases/latest/download/grimoire.db -o db/grimoire.db
```

### Build from checkout

All platforms:

```bash
python3 db/migrate.py
```

## First queries

All platforms:

```bash
python3 db/query.py stats
python3 db/query.py search "Crota" --limit 5
```

## Optional MCP setup

Linux/macOS:

```bash
bash mcp-server/install.sh
```

Windows:

```bat
cd mcp-server
python3 -m venv .venv
.venv\Scripts\pip.exe install mcp==2.3.0
```
```<|end|><|start|>write to=assistant<|channel|>analysis <|constrain|>xml<|message|><rfl:parameter name="path">
