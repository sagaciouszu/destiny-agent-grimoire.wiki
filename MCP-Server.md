## Install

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

## Run

Linux/macOS:

```bash
bash mcp-server/run.sh
```

Windows:

```bat
mcp-server\run.cmd
```

## OpenCode config

Config file location:

- Linux/macOS: `~/.config/opencode/opencode.json`
- Windows: `~/.config/opencode/opencode.json`

Config:

```json
{
  "mcp": {
    "servers": {
      "grimoire": {
        "type": "local",
        "command": [
          "mcp-server/run.cmd"
        ]
      }
    }
  }
}
```

On Linux/macOS, use `mcp-server/run.sh` instead of `run.cmd`.

## Notes

- MCP is a stdio process and must remain running while OpenCode uses it.
- OpenCode normally launches and manages it automatically.
```<|end|><|start|>write to=assistant<|channel|>analysis <|constrain|>xml<|message|><rfl:parameter name="path">
