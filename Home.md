# BOSPriority Wiki

Welcome! This wiki covers everything you need to install, use, and troubleshoot **BOSPriority** —
a small standalone tool for Skyrim Special Edition that lets *you* decide who wins when two mods
disagree about a [Base Object Swapper](https://www.nexusmods.com/skyrimspecialedition/mods/60805)
(BOS) swap, instead of leaving it to chance.

New to BOS, mod conflicts, or Skyrim modding tools in general? Don't worry — every page here is
written assuming you've never touched this before. If you hit a term you don't recognize, check
the [Glossary](Glossary).

## In a nutshell

**Base Object Swapper (BOS)** is a plugin many texture/model-replacer mods use to say "swap this
object for that one." The catch: if **two mods** try to swap the *same* object differently, BOS
picks a winner by **alphabetical filename order** — not by what you actually want. BOSPriority
lets you see those conflicts and choose the winner yourself, once, and it sticks.

## Pages

| Page | What's in it |
|---|---|
| [Installation](Installation) | Getting BOSPriority set up in MO2 or Vortex |
| [Getting Started](Getting-Started) | Your first run, start to finish |
| [Understanding Conflicts](Understanding-Conflicts) | What a "conflict" actually is, and how the table reads |
| [Resolving Conflicts](Resolving-Conflicts) | Picking winners, excluding keys, generating your output |
| [Keeping Your Load Order Aligned](Keeping-Load-Order-Aligned) | One important gotcha to know about |
| [Command-Line Usage](Command-Line-Usage) | Running BOSPriority without the GUI |
| [Options](Options) | Language and theme settings |
| [Troubleshooting & FAQ](Troubleshooting-FAQ) | "It's not working" — start here |
| [Glossary](Glossary) | Plain-English definitions of every term used in this wiki |

## Quick links

- [Download on Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/188542)
- [Source code on GitHub](https://github.com/Cl3mus33/BOSPriority)
- [Report a bug](https://github.com/Cl3mus33/BOSPriority/issues)

## Related tools

BOSPriority is part of a small family of tools that all lean on the same approach (scan your real
`Data` folder through your mod manager, let you resolve what needs resolving, generate a clean
output) — [AutoSeasons](https://github.com/Cl3mus33/AutoSeasons) and
[AutoBlend](https://github.com/Cl3mus33/AutoBlend), both built on the same ideas pioneered by
[PGPatcher](https://github.com/hakasapl/PGPatcher).
