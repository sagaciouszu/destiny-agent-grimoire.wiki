# Agent Series

## Registry

`series/agents.json` is the only source of truth. It holds the agent id, display
name, source repository, entry file, summary and consult scope.

| Id | Agent | Source repository | Consult scope |
|---|---|---|---|
| Id | Agent | Source repository | Consult scope |
|---|---|---|---|
| `drifter` | The Drifter | `destiny-agent-drifter` | Gambit, the Nine, Dark Age history, the Drifter's own past. |
| `eris` | Eris Morn | `destiny-agent-eris-morn` | Hive, the Moon, Savathun, the Witness, occult and ritual lore. |
| `calus` | Emperor Calus | `destiny-agent-calus` | Calus, the Cabal, the Leviathan, the Menagerie, Opulence, the Witness and the end. |
| `zavala` | Commander Zavala | `destiny-agent-zavala` | Zavala, the Vanguard, the Last City, the Red War, Caiatl and the coalition. |
| `ghost` | Ghost | `destiny-agent-ghost` | Ghost, the Light, resurrection, the Traveler, the City and the Guardian. |
| `mara-sov` | Mara Sov | `destiny-agent-mara-sov` | Mara Sov, the Awoken, the Dreaming City, the Ascendant Plane, Riven, Savathun, Xivu Arath, the Curse and the Distributary. |
| `saint-14` | Saint-14 | `destiny-agent-saint-14` | Saint-14, the Vanguard, Twilight Gap, the Infinite Forest, Osiris, the Eliksni, the Trials, the City. |
| `petra-venj` | Petra Venj | `destiny-agent-petra-venj` | Petra Venj, the Awoken, the Reef, the Dreaming City, Riven, the Techeuns, Crow, Mara Sov, the Blind Well, Wayfinding. |
| `osiris` | Osiris | `destiny-agent-osiris` | Osiris, the Vex, the Infinite Forest, Mercury, Savathûn, Ikora Rey, Sagira, the Witness and the Final Shape. |
| `ikora` | Ikora Rey | `destiny-agent-ikora` | Ikora Rey, the Hidden, the Hive, Savathûn, Osiris, the Witness and the Final Shape. |
| `crow` | Crow | `destiny-agent-crow` | Crow, the Scorn, Fikrul, Mara Sov, the Tangled Shore, the Guardian. |
| `sloane` | Sloane | `destiny-agent-sloane` | Sloane, Titan, the Hive, the Taken, Zavala, Saint-14. |

## Source repositories

By default the sync script expects the agent repos beside this archive:

```text
../
  destiny-agent-grimoire/
  destiny-agent-drifter/
  destiny-agent-eris-morn/
  destiny-agent-calus/
  destiny-agent-zavala/
  destiny-agent-ghost/
  destiny-agent-mara-sov/
  destiny-agent-saint-14/
  destiny-agent-petra-venj/
  destiny-agent-osiris/
  destiny-agent-ikora/
  destiny-agent-crow/
  destiny-agent-sloane/
```

Override the parent directory with `AGENT_REPOS_DIR`.

## Readiness

Each agent has a `persona.json`. If `ready` is `false`, sync skips that agent
without deleting an existing deployment.

## Consult IDs

- `drifter-consult`
- `eris-consult`
- `calus-consult`
- `zavala-consult`
- `ghost-consult`
- `mara-sov-consult`
- `saint-14-consult`
- `petra-venj-consult`
- `osiris-consult`
- `ikora-consult`
- `crow-consult`
- `sloane-consult`

Consult agents are read-only. They answer questions in character and must verify
quotes before using them.

## How to run one

```bash
cd destiny-agent-eris-morn
bash setup.sh ../destiny-agent-grimoire
```

Then choose the agent in your runtime. See [Agent Setup](Agent-Setup.md) for
OpenCode and OpenClaw deployment, destinations and environment variables.

## How to use them together

The primary agent answers in its own voice. A `<id>-consult` copy answers
questions from a peer persona when you need a second perspective. Consult copies
are read-only: they do not edit files, run commands or delegate again.

## Sync

```bash
bash scripts/sync-live-agents.sh
bash scripts/sync-live-agents.sh --dry-run
bash scripts/sync-live-agents.sh --openclaw
```

See [Agent Setup](Agent-Setup.md) for environment variables and destinations.
