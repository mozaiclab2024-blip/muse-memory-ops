# MEMORY.md (index file template)

<!-- Operating rules:
  - This file holds pointers only: when to open, landmines, status. Body text goes to topics/.
  - An entry over roughly 400 bytes is a migration candidate.
  - Waterlines: caution at 16,000 bytes, audit required at 18,000 bytes. Check the size on every edit.
  - Finished items leave a tombstone (why it was placed + reopen condition).
  - Held items keep only a hold tag (undecided / do not use / what would settle it).
-->

## Pointers

- When working on <topic A>, open topics/<topic-a>.md. Landmine: <what must not be done>. Status: <one line>.
- For <topic B>, topics/<topic-b>.md is the source of truth. Status: <one line>.

## Tombstones

- <finished item name> (why it was placed: <why it earned a place in the index>. Reopen condition: <what event would bring it back>)

## Hold tags

- <held item name>: undecided / do not use as a basis for decisions / settles when <condition> arrives. Substance lives in topics/<topic>.md.

## Landmines (always-on cautions)

- <a caution that applies everywhere, kept short and with its reason>
