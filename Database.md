## Build

```bash
python3 db/migrate.py
```

## Enrichment

```bash
python3 db/enrich_lore.py
python3 db/enrich_manifest.py
python3 db/enrich_seals.py
python3 db/enrich_itemsets.py --apply
```

## Integrity

```bash
bash tests/test-db.sh
```

## Stats

```bash
python3 db/query.py stats
```

## Notes

- Database is a build artifact and is not shipped in git.
- Optional enrichment is not required for basic search.
- `lore_entries` may be `0` until `db/enrich_lore.py` is run.
```<|end|><|start|>write to=assistant<|channel|>analysis <|constrain|>xml<|message|><rfl:parameter name="path">
