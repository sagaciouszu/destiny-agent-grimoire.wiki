## Linux

### Generic Linux

All platforms:

```bash
git clone https://github.com/sagaciouszu/destiny-agent-grimoire.git
cd destiny-agent-grimoire
```

Linux:

```bash
python3 db/migrate.py
bash scripts/sync-live-agents.sh
bash mcp-server/install.sh
```

Notes:

- Use `~/.config/opencode/...` for config paths.
- `rsync` may need to be installed for older scripts, but the rewritten sync script does not require it.

### Arch Linux

```bash
sudo pacman -Syu
sudo pacman -S --needed git python python-pip curl base-devel
```

Then run the generic Linux setup above.

### Fedora

```bash
sudo dnf install -y git python3 python3-pip curl
```

Then run the generic Linux setup above.

### Debian/Ubuntu

```bash
sudo apt update
sudo apt install -y git python3 python3-venv curl
```

Then run the generic Linux setup above.

### Alpine Linux

```bash
sudo apk add git python3 py3-pip curl build-base
```

Then run the generic Linux setup above.

## macOS

### Prerequisites

```bash
brew install git python curl
```

### Setup

All platforms:

```bash
git clone https://github.com/sagaciouszu/destiny-agent-grimoire.git
cd destiny-agent-grimoire
```

macOS:

```bash
python3 db/migrate.py
bash scripts/sync-live-agents.sh
bash mcp-server/install.sh
```

### Notes

- Use `~/.config/opencode/...` for config paths.
- Python 3.10+ is required for MCP.

## Windows

### Prerequisites

- Git for Windows
- Python 3.10+
- Git Bash or PowerShell

### Setup

All platforms:

```bat
git clone https://github.com/sagaciouszu/destiny-agent-grimoire.git
cd destiny-agent-grimoire
```

Windows:

```bat
python3 db/migrate.py
bash scripts/sync-live-agents.sh
```

MCP:

```bat
cd mcp-server
python3 -m venv .venv
.venv\Scripts\pip.exe install mcp==2.3.