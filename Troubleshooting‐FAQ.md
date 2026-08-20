# Troubleshooting & FAQ

Can't find your issue here? [Open an issue on GitHub](https://github.com/Cl3mus33/BOSPriority/issues)
or leave a comment on the [Nexus Mods page](https://www.nexusmods.com/skyrimspecialedition/mods/188542?tab=posts).

## BOSPriority finds no SWAP.ini files

By far the most common cause: BOSPriority was launched by **double-clicking the .exe in File
Explorer** instead of through your mod manager. When launched that way, it only sees your game's
real, unmodified `Data\` folder — not your installed mods. Launch it from MO2's or Vortex's tool
list instead. See [Installation](Installation#why-it-has-to-run-through-your-mod-manager) for why.

If you *are* launching it correctly and still see nothing, double-check that **Game Location**
actually points to the folder that contains `Data\` (not your MO2 instance folder, not the `Data\`
folder itself), and that you actually have mods installed that ship `*_SWAP.ini` files.

## It's asking me about conflicts I already resolved

Your decisions are saved as `BOSPriority_decisions.json` inside your **Output Location**. If
you're being re-asked about everything:

- Make sure you're pointing at the same Output Location as last time.
- Check that folder/file wasn't deleted, moved, or excluded by your mod manager.
- If you deliberately want a clean slate, deleting that file is exactly how you reset all
  decisions — just know it means starting over.

## A conflict I expected to see isn't showing up

BOSPriority only flags a key when **two or more** installed `_SWAP.ini` files actually disagree
about it. If you expected a conflict and don't see one, check:

- Both mods you expect to conflict are actually installed and enabled.
- Both really do define a rule for the *same* key (a near-identical but not exact key won't
  count).
- You haven't already excluded that key in a previous run (check your existing decisions, or
  clear them — see above).

## Generate did nothing / aborted without writing any output

This is BOSPriority's **completeness check** working as intended: if any key wouldn't make it into
the final merged file for any reason, it aborts and writes nothing rather than ship a half-applied
result. Check the log output from your last run (or a fresh dry run) for the specific key it
flagged, and make sure every conflict — including ones covering multiple locations — has an actual
decision (winner or exclude).

## I resolved a conflict but the object still looks wrong in-game

This is almost always the [load order alignment](Keeping-Load-Order-Aligned) gotcha: BOSPriority
resolved the `_SWAP.ini` disagreement correctly, but something else in your load order (another
plugin editing the same record, or another mod's loose files overwriting the same mesh/texture
path) is overriding the result afterward. Check that the mod you picked as the winner is also
winning in your mod manager's overall priority order for that object's other files.

## Can I undo a single decision without resetting everything?

Yes — reopen **Manage Conflicts...** and change your choice for that specific row, then generate
again. You don't need to delete your entire decisions file to fix one call you want to revisit.

## The theme didn't fully switch to Dark

A few controls staying light even after switching to the Dark theme is a known limitation of
Windows' own dark-mode support (still experimental) combined with wxWidgets, the UI toolkit
BOSPriority is built with — not something BOSPriority controls directly. See [Options](Options)
for more detail. Make sure you let it restart when prompted; a stale, non-restarted window can
also look half-themed.

## Is it safe? Does it touch my save or the running game?

BOSPriority only reads and writes files on disk (your installed mods' `_SWAP.ini` files and its
own output folder). It never touches a running game process or your save files.

## Does it work with LE / VR / Enderal, or only Skyrim SE?

BOSPriority targets Skyrim Special Edition. If you need this for another version, check the
[GitHub issues](https://github.com/Cl3mus33/BOSPriority/issues) to see if it's already been
requested before opening a new one.

## What's the difference between BOSPriority and the BOS AIO Patcher xEdit script?

They solve different problems. BOSPriority manages **existing** `_SWAP.ini` files and their
conflicts. It does not generate new BOS entries from ESPs/plugins — that's what the separate
`BOS AIO Patcher.pas` xEdit script is for. If you're looking to *create* BOS swap rules from
plugin data rather than resolve conflicts between rules that already exist, that script is the
tool you want instead.

## Nexus shows "some files not scanned" / my antivirus flagged the .exe

Standalone `.exe` tools without a huge existing install base sometimes get flagged by heuristic
antivirus scanners or take longer for Nexus's automated scanner to clear — this is common for
small open-source utilities and not unique to BOSPriority. The source code is public and GPLv3 on
[GitHub](https://github.com/Cl3mus33/BOSPriority) if you'd like to verify or build it yourself; see
[Command-Line Usage](Command-Line-Usage) and the repository's build instructions.
