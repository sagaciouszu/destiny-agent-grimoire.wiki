## Interface

```bash
python3 db/query.py search|character|item|verify|book|transcript|find-item|record|list|activity|event|lore|seal|seals|coverage|stats
```

## Common options

- `--limit`
- `--offset`
- `--json`
- `--full`
- `--activity`
- `--season`
- `--event`
- `--expansion`
- `--class`

## Examples

```bash
python3 db/query.py search "Crota" --limit 5
python3 db/query.py search "hive sword logic" --limit 10
python3 db/query.py character "Eris Morn" --limit 20
python3 db/query.py item bad-juju
python3 db/query.py find-item "Bad Juju"
python3 db/query.py verify "If you believe your weapon wants to end all existence, then so it will." --speaker "Toland the Shattered" --exact
python3 db/query.py transcript "Contact - Io" --speaker "Drifter" --limit 20
python3 db/query.py book "Crota"
python3 db/query.py record "Remembrance"
python3 db/query.py stats
```

## Quote safety

Always run `verify` before quoting canon. Exit code 1 means the line is not canon.
```<|end|><|start|>write to=assistant<|channel|>analysis <|constrain|>xml<|message|><rfl:parameter name="path">
