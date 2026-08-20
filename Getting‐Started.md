# Getting Started

This walks through a first run from an empty window to a finished, working output — assuming
you've never used BOSPriority (or a tool like it) before.

## 1. Launch it through your mod manager

Open BOSPriority from MO2's or Vortex's tool list (see [Installation](Installation) if you
haven't set that up yet). The main window opens with two fields near the top: **Game Location**
and **Output Location**.

## 2. Set Game Location

This is the folder that contains your `Data\` folder — usually your Skyrim install directory, or
wherever your mod manager launches the game from. **It is not your MO2 instance folder.** If
you're not sure, it's the same folder you'd point any other patcher tool (xEdit, AutoSeasons,
PGPatcher) at.

## 3. Set Output Location

Pick (or create) an empty folder for BOSPriority to write its results into. Good practice: make
this its own mod entry in your manager right away — something like **"BOSPriority Output"** — even
before you've generated anything. You'll enable it later, placed **last** in your load order so
nothing overrides it.

## 4. Click Scan Mods

BOSPriority reads every `*_SWAP.ini` it can see under `Data\` (through your mod manager's virtual
file system) and checks them against each other.

- **No conflicts found?** Great — nothing to decide. Skip to step 6.
- **Conflicts found?** Continue to step 5.

## 5. Resolve conflicts

Click **Manage Conflicts...**. This opens a table of every point where two or more `_SWAP.ini`
files disagree. See [Understanding Conflicts](Understanding-Conflicts) if the table doesn't make
sense yet, and [Resolving Conflicts](Resolving-Conflicts) for exactly how to work through it.

Once you've made your choices, close the conflicts window.

## 6. (Optional) Preview first

Tick **Preview only (dry run)** and check the log — it tells you exactly what *would* be merged,
without writing anything to disk yet. Good habit for your first run.

## 7. Click Generate

BOSPriority writes a single `AIO_SWAP.ini` into your Output Location, and empties out the original
source `_SWAP.ini` files there too (so once your output mod loads last, only the merged file is
actually read by BOS).

## 8. Enable the output mod

In your mod manager, enable the output mod (the one you set up in step 3) and place it **after**
every mod that shipped a `_SWAP.ini` it depends on — its emptied stand-in files need to load
*after* the originals to actually replace them.

That's it — BOS now reads your consolidated, conflict-free `AIO_SWAP.ini` instead of guessing by
filename.

## Running it again later

If you install a new mod that adds or changes `_SWAP.ini` files, just run BOSPriority again and
click **Scan Mods**. It remembers your previous decisions (saved as JSON in your Output Location),
so it will only ask you about genuinely new conflicts — not the ones you've already resolved.

## Next steps

- Read [Keeping Your Load Order Aligned](Keeping-Load-Order-Aligned) — one gotcha worth knowing
  about before you assume everything is fixed.
- If anything didn't go as expected, check [Troubleshooting & FAQ](Troubleshooting-FAQ).
