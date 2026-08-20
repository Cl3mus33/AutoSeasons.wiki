# Glossary

Plain-English definitions of every term used across this wiki.

**BOS (Base Object Swapper)**
An SKSE plugin (by fenix31415/Powerofthree) that lets mods swap one object for another at
runtime, controlled by `*_SWAP.ini` files, without editing the game's plugin files directly.
[Nexus page](https://www.nexusmods.com/skyrimspecialedition/mods/60805).

**`_SWAP.ini` file**
A text file a mod ships that tells BOS which objects to swap for which. Lives directly under your
game's `Data\` folder.

**Conflict**
When two or more `_SWAP.ini` files define different swap rules for the *same* object. See
[Understanding Conflicts](Understanding-Conflicts).

**Key**
The specific object identifier a `_SWAP.ini` rule applies to — the thing being swapped *from*.

**Record type**
The category Skyrim's engine sorts an object into — `Static`, `Tree`, `MovableStatic`, and so on.
BOSPriority reads this from the plugin a swap references, so you can filter conflicts by it.

**AIO_SWAP.ini**
The single consolidated file BOSPriority generates after you resolve your conflicts — "AIO"
stands for "All In One." Once your output mod loads last, this becomes the only `_SWAP.ini` BOS
actually reads.

**Game Location**
The folder that contains your `Data\` folder — your Skyrim install directory, or wherever your mod
manager launches the game from. Not the same thing as your MO2 instance folder.

**Output Location**
The (usually empty, dedicated) folder you point BOSPriority at to write its generated files into.

**Mod manager**
Software (Mod Organizer 2, Vortex) that installs, organizes, and orders your mods, and controls
what the game (and tools like BOSPriority) actually see on disk via a virtual file system.

**MO2 (Mod Organizer 2)**
A popular mod manager for Skyrim and other Bethesda games. Uses USVFS (see below) to keep mods
isolated from your actual game folder until you launch something through it.

**Vortex**
Nexus Mods' own official mod manager.

**USVFS (virtual file system)**
The technology MO2 and Vortex use to make Windows show a *merged* view of every installed mod at
the real `Data\` path — but only to processes launched *through* the manager. This is why tools
like BOSPriority have to be run from your manager's tool list rather than double-clicked directly.

**Load order**
The order in which your installed mods and their plugins are applied. Mods later in the load
order generally override earlier ones for anything they both touch.

**Plugin / ESP**
A Skyrim mod's data file (`.esp`, `.esl`, `.esm`) containing the actual game records it adds or
changes.

**Decisions file (`BOSPriority_decisions.json`)**
The file BOSPriority saves your per-conflict choices to, inside your Output Location. Read again
on future runs so you're not re-asked about conflicts you've already resolved.

**Dry run**
Running BOSPriority with "Preview only" ticked (or `--dry-run` on the command line): it logs
exactly what it would do without writing anything to disk.
