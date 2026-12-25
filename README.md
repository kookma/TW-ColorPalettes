# TW-Kashi

**Five light and dark color palettes for reading and note-taking in TiddlyWiki.**

Kashi (کاشی) is the Persian word for the glazed tile of Kashan — a warm, color-rich surface. This pack brings that idea to TiddlyWiki: carefully tuned palettes for long reading sessions, plus optional flat-UI styling.

- **Demo:** https://kookma.github.io/TW-Kashi
- **Code:** https://github.com/kookma/TW-Kashi
- **License:** MIT

---

## Features

- **Multiple color palettes** — light and dark variants, each tuned for a specific reading context
- **Flat UI styling** — buttons, inputs, and several interface elements restyled to look flat
- **Based on the TiddlyWiki Vanilla theme** — follows Vanilla's palette structure, so it drops into any wiki cleanly
- **Built for long sessions** — low chroma, medium contrast, warm-neutral bases where it matters

---

## Palettes

| Palette | Variants | Character |
|---|---|---|
| **Niloufar** | Light, Dark | A warm paper-white base and a low-saturation aqua accent. Low chroma, medium contrast, warm-neutral — designed for 4–8 hours of daily note-taking. |
| **Earthy Dopamine** | Light, Dark | Warm earth tones with vibrant dopamine accents. Warmth without the blue-purple gradient cliché. |
| **Modus** | Light, Dark | High contrast, WCAG AAA. For maximum legibility. |
| **Neonize** | Dark | A purple-tinted charcoal base (`#1c1d22` / `#2A2B30`) with cyan (`#00a9c7`) accents — "neon in the dark" without glare. Neon colors softened for long reading, not neon signage. |

> **Niloufar** — named for the Persian water lily. A warm-neutral reading surface with muted colors, medium contrast, and pale blue-green links.
>
> **Earthy Dopamine** — the warmth of earth tones with the vibrancy of dopamine colors.
>
> **Modus** — high contrast, WCAG AAA.
>
> **Neonize** — dark background, brighter accents, softened for comfort.

---

## Install

1. Open the [demo wiki](https://kookma.github.io/TW-Kashi).
2. Drag `$:/themes/kookma/kashi` into your own TiddlyWiki.
3. Confirm the import to add all palettes.
4. Open **Control Panel → Appearance → Theme** and select the Kashi theme.
4. Open **Control Panel → Appearance → Palette** and select a palette.

See the **ChangeLog** tiddler in the demo wiki for the latest changes.


### Client-Server installation (separate files)
* For Node.js (server version) download the utility folder from [source](https://github.com/kookma/TW-Kashi) folder and paste in your Tiddlywiki themes folder
* For local installation put the utility folder into your local plugins folder under your wiki folder

---

## Development

The pack is a TiddlyWiki theme built on the Vanilla theme's palette structure. Optional styles to flatten the UI live alongside the palettes.
