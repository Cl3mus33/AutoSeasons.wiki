# Installation

BOSPriority installs like any other Skyrim mod — through your mod manager, **not** by running the
`.exe` from wherever you downloaded it. This matters more than it sounds like it should; see
[why](#why-it-has-to-run-through-your-mod-manager) below.

## Mod Organizer 2

1. Download the archive from [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/188542)
   or grab a release from [GitHub](https://github.com/Cl3mus33/BOSPriority/releases).
2. Install it in MO2 like any regular mod (drag the archive into MO2, or use "Install Mod" and
   point it at the archive).
3. Add `BOSPriority.exe` to MO2's **executables list** so it launches *through* MO2:
   - Click the gears/executables icon in MO2's toolbar (or **Tools → Executables**).
   - Click **+ Add from file...** and browse to `BOSPriority.exe` inside the mod you just
     installed (MO2 will show you the path under its `mods\` folder).
   - Save, then select "BOSPriority" from MO2's run dropdown whenever you want to launch it.
4. You should see an empty `BP.ini` at the root of the installed mod. That's expected — it's just
   there so MO2 has a file to "see" and recognize the mod folder by, since otherwise the mod is
   just a loose `.exe` with nothing under `Data\`.

## Vortex

1. Download the archive from [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/188542).
2. Let Vortex install it like any other mod, or extract it into a mod folder yourself if you
   manage mods manually.
3. Enable the mod in Vortex's dashboard.
4. Launch `BOSPriority.exe` **from Vortex's dashboard/tool list**, not by double-clicking it in
   File Explorer.

## Why it has to run through your mod manager

Your mod manager doesn't just copy files into your Skyrim folder — it uses something called
**USVFS** (a "virtual file system") to make Windows *believe*, only for the game and the
processes the manager launches, that every installed mod already lives in `Data\`, merged
together in the right order. That merged view is exactly what BOSPriority needs to see to find
every `*_SWAP.ini` you actually have installed.

If you double-click `BOSPriority.exe` straight from Explorer, none of that applies — Windows shows
it your **real, unmodified** game folder, which for most setups means it'll see few or none of
your `_SWAP.ini` files at all. This isn't a bug, and it isn't unique to BOSPriority — it's true of
xEdit, AutoSeasons, and basically every tool in this family. Always launch it from MO2's or
Vortex's tool list.

## Verifying it worked

Once installed and launched correctly, BOSPriority's window should open with a **Game Location**
field. If you point it at your game folder and click **Scan Mods**, it should report finding your
installed `*_SWAP.ini` files (see [Getting Started](Getting-Started)). If it reports finding
nothing at all and you know you have BOS-compatible mods installed, double-check you launched it
*through* your mod manager and not directly — see
[Troubleshooting & FAQ](Troubleshooting-FAQ#bospriority-finds-no-swapini-files) for more.
