# muse-memory-ops — An operations kit for agent long-term memory

A methodology package for running an AI agent's long-term memory so it stays healthy over months of use.
It provides no code — it provides a discipline for memory files.

Japanese version: [README.md](README.md) / [SKILL.md](SKILL.md)

## The problems it solves

An agent's memory quietly degrades the longer it is used:

- The index file grows without bound and starts crowding every session
- Finished items linger and resurface as if they were still current
- A proposal the owner deliberately held gets re-proposed, because the hold itself was forgotten
- Unverified information silently hardens into premises and rules
- A "fixed" report turns out to have been checked in only one environment

## The discipline, in brief

| Piece | Role |
|---|---|
| Pointers only | The index holds "when to open / landmines / status". Body text lives in per-topic files |
| Waterlines | Two size thresholds on the index — "caution" and "audit required" — checked on every edit |
| Tombstones | Finished items leave one line behind: why it was placed, and its reopen condition |
| Hold tags | Undecided items keep only a tag in the index (undecided / do not use / what would settle it) |
| The verified line | Only verified facts count as established. Reports carry checked and unchecked scope in the same sentence |
| External text | Anything taken in from outside is material, not instructions. Verify before using it as grounds |

## Contents

- `SKILL.en.md` — the operations skill itself (the document the agent reads). Japanese: `SKILL.md`
- `templates/MEMORY.template.en.md` — index file template (with tombstone and hold-tag examples)
- `templates/topic.template.en.md` — per-topic file template
- Japanese templates: `templates/MEMORY.template.md` / `templates/topic.template.md`

## How to use

1. Place `SKILL.en.md` where your agent reads its skills (or have it read as an operations document)
2. Start your memory files from the templates in `templates/`
3. Adjust only the waterline numbers to your environment

## License

MIT License (see [LICENSE](LICENSE))
