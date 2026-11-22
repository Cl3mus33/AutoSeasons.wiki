# Installation

## Requirements

- Skyrim SE, Skyrim GOG, Skyrim VR, or Enderal SE.
- [Seasons of Skyrim](https://www.nexusmods.com/skyrimspecialedition/mods/62861) — AutoSeasons only
  *generates* the plugin and ini data this mod reads at runtime. Without it installed and active,
  running AutoSeasons has no visible effect in-game.
- A merged view of your load order that AutoSeasons can scan: Mod Organizer 2's virtual `Data`
  folder, Vortex's deployed `Data` folder, or a plain `Data` folder if you don't use a mod manager.
- No GPU is needed (versions before 1.3.0 required one).

## Steps

1. Download the latest release and install it like any other mod:
   - **Mod Organizer 2**: install it as a regular mod (drag the archive in, or "Install from
     Archive"). It will get its own entry in your mod list.
   - **Vortex**: extract it into its own mod folder and deploy it normally.
2. Launch `AutoSeasons.exe`, so that it sees the merged load order:
   - **Mod Organizer 2**: just double-click `AutoSeasons.exe` (or run it from anywhere) and choose
     your instance and profile in the **Mod Organizer 2 Instance** section of the launcher.
     AutoSeasons then starts itself inside MO2, so it does **not** need to be added to MO2's
     tool list (running it from the tool list still works, and then you leave the choice on
     "None").
   - **Vortex**: run it through Vortex's dashboard.
   - **No mod manager**: run it directly against your `Data` folder.
3. On first launch, point it at:
   - **Mod Organizer 2 Instance**: your instance and profile. This fills in the game directory
     and an output directory (`mods\AutoSeasons Output`) for you.
   - **Game directory**: your Skyrim install / merged load order path (filled in for you when
     you pick an MO2 instance).
   - **Output directory**: where the generated plugin, ini files, and (if applicable) PBR json
     files should be written — this becomes its own mod entry. Keep that mod disabled while
     generating.
4. Run a generation (see [Using AutoSeasons](Using-AutoSeasons) for what each option does).
5. Enable the generated plugin (`AutoSeasons.esp` by default) in your mod manager, positioned
   after the mods it draws its seasonal art from.
6. If your modlist uses Community Shaders' PBR or Complex Material (CM), run
   [PGPatcher](https://github.com/hakasapl/PGPatcher) afterward (and after AutoBlend too, if you
   use it) pointed at your full load order including AutoSeasons' own output — that's the step
   that actually converts meshes to PBR/CM. See [PBR and Complex Material Support](PBR-Support).

## Updating

Re-running AutoSeasons after installing new mods or updating existing ones is safe — a fresh run
clears its own previous output first, then regenerates from scratch against your current load
order. It never modifies files outside its own output folder, so nothing you didn't install
through AutoSeasons itself is at risk.

## Uninstalling

Disable/remove the AutoSeasons mod entry (its generated output) from your mod manager like any
other mod. AutoSeasons itself doesn't touch your save files or any other mod's files, so removing
it is as safe as removing any patch mod.
