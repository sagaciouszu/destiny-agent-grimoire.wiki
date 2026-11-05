# Home

Welcome to the **Destiny Agent Grimoire** wiki.

This wiki documents setup, database usage, query commands, agent deployment, MCP integration, testing, and Windows-specific notes.

## Pages

- [Getting Started](Getting-Started.md)
- [Architecture](Architecture.md)
- [Database](Database.md)
- [Query CLI](Query-CLI.md)
- [MCP Server](MCP-Server.md)
- [Agent Series](Agent-Series.md)
- [Agent Setup](Agent-Setup.md)
- [Windows Notes](Windows.md)
- [Testing](Testing.md)
- [Troubleshooting](Troubleshooting.md)
- [Command Reference](Reference-Commands.md)

## Core Principle

The database is the runtime source of truth. Do not parse `source/` markdown at runtime.
```<|end|><|start|>write to=assistant<|channel|>analysis <|constrain|>xml<|message|><rfl:parameter name="path">
C:\Users\Storey\Documents\Default Project\destiny-agent-grimoire\wiki\Getting-Started.md