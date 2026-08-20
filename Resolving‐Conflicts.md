# Resolving Conflicts

This page assumes you already know what a conflict is — if not, read
[Understanding Conflicts](Understanding-Conflicts) first.

## Resolving one conflict at a time

1. Open **Manage Conflicts...** after scanning.
2. (Optional) Use the **type filter** to narrow the table down — handy if you'd rather work
   through, say, all `Tree` conflicts before moving to `Static` ones.
3. Select a row to see its candidate files.
4. Either:
   - Pick the file whose rule should win, **or**
   - Check **Exclude this key** to drop it from the output entirely.
5. Repeat for each row. Rows you've already decided are marked so you can track your progress.

## Resolving many conflicts at once with Set Priority by Type

If you have a general preference — like "ModPack X should always win over vanilla texture
replacers when they disagree" — you don't have to click through every row individually.

1. Click **Set Priority by Type...**.
2. Rank your source `_SWAP.ini` files from highest to lowest priority — either **globally** (one
   ranking applied everywhere) or **per record type** (different rankings for, say, `Static` vs
   `Tree` conflicts, if your preference isn't the same for both).
3. Apply it. Every conflict that ranking can resolve is decided in one pass; anything it can't
   (say, a key involving a file you didn't rank) is left for you to handle manually.

This is the fastest way to get through a large conflict list, and you can still open individual
rows afterward to override specific decisions.

## Previewing before you commit

Tick **Preview only (dry run)** before clicking **Generate**. BOSPriority logs exactly what it
*would* write — the merged `AIO_SWAP.ini` contents and which source files would be emptied —
without touching anything on disk. Use this to sanity-check your decisions, especially the first
few times.

## Generating your output

Once you're happy with your decisions, click **Generate**. BOSPriority:

1. Runs a completeness check — if any key wouldn't make it into the final output for any reason,
   it **aborts and writes nothing**, rather than risk shipping a half-finished merge.
2. Writes one consolidated `AIO_SWAP.ini` to your Output Location.
3. Writes emptied stand-in copies of every original source `_SWAP.ini` there too, so that once
   your output mod loads *after* every source mod, only `AIO_SWAP.ini` is actually read by BOS.

Then enable the output mod in your manager, placed after every source mod it depends on (see
[Getting Started](Getting-Started) step 8 if you skipped straight here).

## Your decisions are remembered

Every choice you make is saved as a JSON file in your Output Location
(`BOSPriority_decisions.json`). Running BOSPriority again later — after installing a new mod, say
— only asks about conflicts it hasn't seen a decision for yet. Don't delete this file unless you
want to be asked about everything again from scratch.

## Next: don't forget your mod manager's load order too

Resolving a BOS conflict here doesn't automatically mean that mod "wins" everywhere else in your
setup. Read [Keeping Your Load Order Aligned](Keeping-Load-Order-Aligned) next.
