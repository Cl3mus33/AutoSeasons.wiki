# Keeping Your Load Order Aligned

This is the one gotcha worth understanding, so a resolved conflict doesn't leave you confused
later about why something still looks "wrong" in-game.

## What BOSPriority does and doesn't check

BOSPriority resolves disagreements **between `_SWAP.ini` files only**. It deliberately does *not*
check whether the mod you picked as the winner also "wins" everywhere else that matters to that
same object — its plugin's own records, its meshes, or its textures.

**Example:** You resolve a BOS conflict in favor of Mod A's rock swap. But somewhere else in your
load order, Mod B's plugin edits that same base record directly, or Mod B ships loose files that
overwrite the exact mesh or texture path Mod A's swap points to. In that case, what you actually
see in-game can end up being Mod B's version anyway — not because BOSPriority did anything wrong,
but because something *outside* the BOS system quietly took over after the swap happened.

## In practice, this is rarely a problem

BOS rules almost always target broad, vanilla base objects — not something a specific other mod
has gone out of its way to directly overwrite. Most of the time, resolving the BOS conflict is the
whole story.

## The fix, if it does come up

Keep the mods that participate in a BOS conflict in roughly the **same relative priority** in your
mod manager's load order as the choices you make in BOSPriority. In other words: if you tell
BOSPriority "Mod A wins this swap," your mod manager should generally also be letting Mod A win
that object's records/meshes/textures elsewhere. When the two systems agree, you won't run into
this at all.

If you notice a texture or mesh looking different than expected after resolving a conflict here,
this mismatch is the first thing to check — see
[Troubleshooting & FAQ](Troubleshooting-FAQ#i-resolved-a-conflict-but-the-object-still-looks-wrong-in-game).
