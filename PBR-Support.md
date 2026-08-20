# PBR Support

Skyrim's Community Shaders PBR terrain/object rendering is a separate pipeline from vanilla
texturing, driven by [PGPatcher](https://github.com/hakasapl/PGPatcher) reading
`PBRNIFPatcher/*.json` rule files to decide which meshes get converted to PBR at load time.
AutoSeasons integrates with this pipeline rather than working around it.

## How PBR detection works

For each record, AutoSeasons checks whether a matching PBR rule already exists anywhere in the
merged load order (scanning every mod's own `PBRNIFPatcher/*.json`, not just its own generated
output) for the texture it's about to use. If your seasonal variant already has PBR art and a rule
for it — whether from your own mod or another PBR texture pack — AutoSeasons reuses that
information rather than guessing.

## What AutoSeasons generates

When a seasonal duplicate needs its own PBR rule (i.e. no existing mod already provides one for
that exact texture name), AutoSeasons authors a new PBRNIFPatcher json file for it — cloning
non-slot attributes (roughness scale, subsurface, multilayer, etc.) from a matching existing rule
for the base (non-seasonal) texture where one is found, so a seasonal variant doesn't lose its
base texture's PBR tuning.

**One json file per texture, not one merged file.** This is deliberate: it keeps each generated
rule easy to find, inspect, or hand-edit for a specific texture, and avoids one mod's rule file
growing to depend on exactly what AutoSeasons happened to generate for every other texture in the
same run.

### Slot fallback

A PBR rule's normal map (`slot2`) and RMAOS/roughness-metalness-AO-subsurface map (`slot6`) are
normally read directly from the matching rule. If a rule omits one of these (this does happen —
some PBR texture packs' own rule files are incomplete for certain variants) but a file following
the conventional naming (`..._n.dds` for normal, `..._rmaos.dds` for RMAOS) genuinely exists on
disk next to the diffuse texture, AutoSeasons fills the slot from that file instead of leaving it
empty. This only ever fills in what a rule leaves blank — it never overrides a slot a rule
explicitly specifies.

## DefaultPBRLand

Community Shaders reads a TextureSet with the exact EditorID `DefaultPBRLand` as its fallback PBR
terrain material for landscape that has no LandscapeTexture assigned at all. This is a completely
separate convention from TerrainHelper's `LandscapeDefault` record (see below) — one is Community
Shaders' own PBR fallback, the other is a legacy vanilla-parallax mechanism.

AutoSeasons checks whether any mod in the load order already provides a `DefaultPBRLand`
TextureSet record. **If one already exists, AutoSeasons leaves it alone entirely** — several PBR
landscape texture packs ship their own, and AutoSeasons must never override or duplicate one.
Only if none exists does AutoSeasons create it itself, using the PBR-converted version of whatever
texture your load order's `LandscapeDefault` record considers vanilla-default (usually the game's
own default dirt texture) — and clones a matching `PBRTextureSets` json for it too, so Community
Shaders reads its real roughness/subsurface settings instead of falling back to defaults.

## TerrainHelper and vanilla parallax — not a PBR feature

[TerrainHelper](https://github.com/hakasapl/TerrainHelper) exists to unlock old-format vanilla
parallax on the `LandscapeDefault` record — a legacy mechanism with nothing to do with PBR terrain
at all. AutoSeasons only pulls TerrainHelper.esp in as a plugin master when it's actually patching
a **vanilla** landscape texture's own parallax/height slot. A PBR landscape texture's native
displacement map never triggers this — so a PBR-only modlist never ends up depending on
TerrainHelper.esp unnecessarily.

## Running PGPatcher afterward

AutoSeasons never converts meshes to PBR itself, and never writes a `.nif` file. It only writes the
plugin's texture-set references and the PBRNIFPatcher rule files that tell PGPatcher which meshes
to convert and how. **Run PGPatcher after AutoSeasons**, pointed at the same merged load order
(including AutoSeasons' own output), so it can act on the rules AutoSeasons just generated
alongside every other mod's own rules.
