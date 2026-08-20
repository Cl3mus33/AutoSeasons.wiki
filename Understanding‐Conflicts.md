# Understanding Conflicts

## What counts as a "conflict"?

A BOS `_SWAP.ini` file is a list of entries, each one basically saying:

> "Whenever the game would place **object A**, place **object B** instead."

Each of those entries has a **key** — the thing being swapped *from*. A **conflict** is when two
(or more) different `_SWAP.ini` files, from two different mods, both have an entry for the *same*
key, but tell BOS to swap it for something *different*.

**Example:** Mod "RockTexturesA" has a rule swapping vanilla rock `Rock01` for its own retextured
version. Mod "RockTexturesB" also has a rule for `Rock01`, swapping it for *its* retextured
version instead. BOS has to pick one — and left to itself, it picks whichever file's name sorts
last alphabetically, which has nothing to do with which mod you actually want to win.

If only **one** mod has a rule for a given key, there's nothing to resolve — BOSPriority includes
it in the output automatically and never asks you about it. You'll only ever be asked about keys
where there's a genuine disagreement.

## Reading the conflicts table

Open it via **Manage Conflicts...** after a scan. Each row is one conflicting key. Columns
include:

- **Key** — the object being swapped, as identified in the source `_SWAP.ini` files.
- **Type** — the *resolved record type* (see below).
- **Candidates** — the mods/files that have a rule for this key; select a row to see them.

## What "record type" means, and why it's there

Every object in Skyrim's data is a record of some type — `Static` (a rock, a table), `Tree`,
`MovableStatic` (something with physics, like a barrel), and so on. BOSPriority looks up the
*actual* type of each swap target directly from the plugin it references, and shows it in the
table so you can **filter** — for example, to review all your tree-related conflicts in one pass
without wading through unrelated rock or furniture swaps.

## One row can cover more than one location

If the same object is swapped differently in several separate places (say, the same generic prop
appears — and conflicts — in three different towns), BOSPriority groups all of those under a
**single row**, because they share the same key. Picking a winner for that row resolves every
location it covers at once — you don't have to repeat the same decision three times.

## What you can do with a conflict

- **Pick a winner** — choose which file's rule applies.
- **Exclude the key** — drop it from the output entirely (neither candidate's rule is applied for
  that key; whatever the game would normally show for that object is left alone).

See [Resolving Conflicts](Resolving-Conflicts) for exactly how.
