## Clone

```bash
git clone https://github.com/sagaciouszu/destiny-agent-grimoire.git
cd destiny-agent-grimoire
```

## Database

```bash
python3 db/migrate.py
python3 db/query.py stats
python3 db/query.py search "Crota" --limit 5
```

## Enrichment

```bash
python3 db/enrich_lore.py
python3 db/enrich_manifest.py
python3 db/enrich_seals.py
python3 db/enrich_itemsets.py --apply
```

## Tests

```bash
bash grimoire-master-audit.sh
bash tests/agent-layout-test.sh
python3 tests/conformance.py
bash tests/test-db.sh
bash tests/query-interface-test.sh
bash tests/cutscene-verify.sh
```

## MCP

```bash
bash mcp-server/install.sh
bash mcp-server/run.sh
mcp-server\run.cmd
```

## Agents

```bash
bash scripts/sync-live-agents.sh
bash scripts/sync-live-agents.sh --dry-run
bash scripts/sync-live-agents.sh --openclaw
```

## Maintenance

```bash
bash scripts/release-stage.sh <version>
bash scripts/backup.sh
bash scripts/sync-live-agents.sh
```
```<|end|><|start|>write to=assistant<|channel|>analysis <|constrain|>xml<|message|><rfl:parameter name="path">
