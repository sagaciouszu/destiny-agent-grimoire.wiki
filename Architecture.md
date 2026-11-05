## Data flow

1. `source/` contains ingested markdown.
2. `db/migrate.py` builds `db/grimoire.db`.
3. `db/query.py` reads the database.
4. Agents and MCP use the database.

## Major directories

- `db/` — schema, migration, query CLI
- `source/` — ingested markdown
- `compendium/` — character quote index
- `archive/` — raw scraper output
- `scripts/` — ingestion and maintenance
- `tests/` — audits and conformance
- `series/` — agent registry
- `mcp-server/` — MCP adapter

## Agent deployment

- `series/agents.json` is the source of truth.
- Sync deploys agents into `~/.config/opencode/agents`.
- Each agent gets a primary file and a read-only consult file.
