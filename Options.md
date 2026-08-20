# Options

Found in the **Options** tab of the main window.

## Language

BOSPriority supports English, Deutsch, Español, Français, Italiano, and Português (Brasil).
Switching language rebuilds the window immediately — no restart needed.

Translations live in the `BOSPriority_translations/` folder next to the `.exe`, one JSON file per
language. If a translation is missing or incomplete for a given piece of text, that specific
string simply falls back to English rather than showing blank or broken text.

## Theme

Choose **System**, **Light**, or **Dark**.

Changing the theme **restarts BOSPriority.** This isn't a bug — it's a real Windows limitation:
once dark-mode rendering is switched on for a running process, Windows can't reliably switch it
back off again within that same process. Restarting with a clean process is the only way to
guarantee "Light" comes back fully light instead of half-dark. Your settings and any unsaved
conflict decisions in progress are preserved across the restart.

Note that Windows' own native dark-mode support (used by wxWidgets, the toolkit BOSPriority is
built with) is still considered experimental by Microsoft — the title bar reliably follows the
theme, but don't be surprised if the occasional control doesn't repaint dark. This is a
Windows/toolkit limitation, not something BOSPriority controls directly.
