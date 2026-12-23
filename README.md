# Arrakis

A warm, spice-and-sandstone theme for [Omarchy](https://omarchy.org/), inspired by the desert planet Arrakis and the look of Denis Villeneuve's *Dune* films. Deep umber panels, spice-orange accents, sand-gold highlights, four cinematic wallpapers, and two animated background intros.

![Arrakis desktop preview](preview.png)

## Install

With Omarchy:

```bash
omarchy theme install https://github.com/kvorschk/omarchy-arrakis-theme.git
```

This installs the theme as `arrakis` and applies it. To install manually:

```bash
git clone https://github.com/kvorschk/omarchy-arrakis-theme.git ~/.config/omarchy/themes/arrakis
omarchy theme set Arrakis
```

The matching icon set lives at [kvorschk/omarchy-arrakis-icons](https://github.com/kvorschk/omarchy-arrakis-icons):

```bash
omarchy icons install https://github.com/kvorschk/omarchy-arrakis-icons.git
omarchy icons set Arrakis
```

## What's included

- `colors.toml` — the complete dark palette, with all stock Omarchy keys plus three Arrakis-tuned icon roles: `icon_main`, `icon_main_end`, and `icon_mark`.
- `backgrounds/` — four wallpapers:
  - `1-worm-stampede.jpg` — 2160×1139
  - `2-worm-encounter.jpg` — 1920×1080
  - `3-desert-walk.jpg` — 1920×1080
  - `4-lone-wanderer.jpg` — 3840×2160
- `backgrounds/intros/` — two one-shot intro videos:
  - `1-worm-stampede.mp4` — 8.0 s, 2560×1440, 24 fps, silent H.264 (≈8.2 MB)
  - `2-worm-encounter.mp4` — 8.0 s, 2560×1440, 24 fps, silent H.264 (≈27 MB)
- `preview.png` — desktop preview generated with `omarchy agent look theme`.
- `docs/wallpapers.jpg` and `docs/intros.jpg` — contact sheets used in this README.
- `LICENSE` and `LICENSES/Omarchy-MIT.txt` — license texts.

### Wallpapers

![The four Arrakis wallpapers](docs/wallpapers.jpg)

### Background intros

![Frames from the two Arrakis intros](docs/intros.jpg)

## Background intros

Omarchy plays a matching intro when you apply the theme, switch to a wallpaper that has an intro, or start the desktop. A short crossfade at the end of each intro settles into the matching still so the handoff is seamless.

- **Worm Stampede** — three dusty plumes burst open, three eyeless sandworms rise with concentric circular maws, and tiny figures sprint across the foreground. The final 1.25 s dissolves into the original wallpaper.
- **Worm Encounter** — a crater and billowing dust plume fill the left side while the armored woman backs away; a sandworm rises behind her and settles into the final circular-maw composition. The final 0.58 s dissolves into the original wallpaper.

Intros are enabled by default. Check or toggle them with:

```bash
omarchy theme bg intro status
omarchy theme bg intro enable
```

Cycle through the four wallpapers with:

```bash
omarchy theme bg next
```

Setting the wallpaper that is already active is a no-op, so the intro does not replay until the background actually changes or the desktop starts again. Intros play once (they are not continuous loops).

## Palette

| Token | Hex | Role |
|---|---|---|
| `background` | `#1a120d` | Warm umber-black base |
| `dark_background` | `#120c09` | Recessed surfaces |
| `darker_background` | `#0b0706` | Deepest shadows |
| `lighter_background` | `#2d2018` | Raised surfaces |
| `foreground` | `#ecdcc4` | Parchment body text |
| `light_foreground` | `#d8c4a8` | Secondary text |
| `bright_foreground` | `#fbf1e2` | Brightest text |
| `accent` | `#ee9b52` | Spice orange |
| `selection` | `#4a2f20` | Selected text background |
| `muted` | `#978370` | Muted text |
| `orange` | `#f09a54` | Spice highlight |
| `yellow` | `#e8b45e` | Sand gold |
| `red` | `#e06c5a` | Terracotta red |
| `green` | `#a3b06f` | Desert sage |
| `cyan` | `#7fb0aa` | Dusty teal |
| `blue` | `#8aa6c9` | Twilight blue |
| `magenta` | `#c58ca0` | Dusty rose |
| `brown` | `#ad7a55` | Sandstone brown |
| `icon_main` | `#f09b54` | Icon base / gradient start |
| `icon_main_end` | `#f7c56f` | Icon gradient end |
| `icon_mark` | `#f5c66f` | Icon highlight / mark |

Bright ANSI variants are included in `colors.toml`. The `icon_*` keys are optional Omarchy icon-palette roles used by the matching Arrakis icon set; they are understood by `omarchy-theme-icon-palette`.

## Credits

### Contributors

- **Ryan Wolfe** ([@kvorschk](https://github.com/kvorschk)) — concept and creative direction, theme and icon review and approval, intro review and release approval, December 2026.
- **OpenCode** (AI coding agent; DeepSeek V4.1 Flash) — palette design and validation, wallpaper sourcing and preparation, theme implementation, icon-set design and implementation, Krea API intro generation and prompts, local post-production, testing, documentation, and repository packaging — developed with Ryan Wolfe in December 2026.

### Omarchy

- **Omarchy** by Basecamp / 37signals and contributors — [omarchy.org](https://omarchy.org/) · [github.com/omacom/omarchy](https://github.com/omacom/omarchy).
- Copyright © David Heinemeier Hansson and Omarchy contributors; MIT License. The full MIT notice is preserved at [LICENSES/Omarchy-MIT.txt](LICENSES/Omarchy-MIT.txt).
- This theme follows Omarchy's theme format, stock `colors.toml` key set, icon-palette role conventions, and background-intro naming rules. Desktop previews were generated with `omarchy agent look theme`. The theme was validated with Omarchy's theme checker.

### Wallpapers

All four wallpapers were sourced from [Wallhaven](https://wallhaven.cc/) and are redistributed here with credit to their uploaders and original creators.

| # | Title | File | Wallhaven uploader | Wallhaven source | Original / credit |
|---|---|---|---|---|---|
| 1 | Worm Stampede | `1-worm-stampede.jpg` | [MemphisRains](https://wallhaven.cc/user/MemphisRains) | [wallhaven.cc/w/1pm7ow](https://wallhaven.cc/w/1pm7ow) | *Dune: Part Two* still; the uploader links the [IMDb media viewer](https://www.imdb.com/title/tt15239678/mediaviewer/rm1996966657/) as the source. |
| 2 | Worm Encounter | `2-worm-encounter.jpg` | [sannukas0016](https://wallhaven.cc/user/sannukas0016) | [wallhaven.cc/w/1j3zvw](https://wallhaven.cc/w/1j3zvw) | Original artwork **“Sandworm Sci-Fi 2D”** by **Mark Kent**; the uploader links [Mark Kent's CGSociety gallery](http://markkent.cgsociety.org/art/sandworm-sci-fi-2d-1339273). |
| 3 | Desert Walk | `3-desert-walk.jpg` | Uploader account since deleted | [wallhaven.cc/w/rde2gq](https://wallhaven.cc/w/rde2gq) | *Dune: Part Two* still featuring Paul Atreides. |
| 4 | Lone Wanderer | `4-lone-wanderer.jpg` | [THEALLSTAR](https://wallhaven.cc/user/THEALLSTAR) | [wallhaven.cc/w/rr1qyq](https://wallhaven.cc/w/rr1qyq) | *Dune: Part Two* desert / silhouette still. |

### Animated background intros

Both intros were produced with the [Krea AI](https://www.krea.ai/) API, using paid API credit, then edited locally with [ffmpeg](https://ffmpeg.org/).

| Intro | Opening frame | Animation | Local post-production |
|---|---|---|---|
| **Worm Stampede** (`1-worm-stampede.mp4`) | Google **Nano Banana 3** via the Krea AI API (`/generate/image/google/nano-banana-3`) | **Kling 4.5 Preview** (Kling AI / Kuaishou) via the Krea AI API (`/generate/video/kling/kling-4-5-preview`): 480p draft, then 1080p final from that draft, 8 seconds, 16:9, with start and end frames | Upscale/crop to 2560×1440, 1.25 s crossfade into the original *Worm Stampede* still, silent 24 fps H.264 encode, audio removed |
| **Worm Encounter** (`2-worm-encounter.mp4`) | Google **Nano Banana 3** via the Krea AI API (`/generate/image/google/nano-banana-3`) | Google **Veo 3.1 Fast** via the Krea AI API (`/generate/video/google/veo-3.1-fast`): 8 seconds, 1080p, 16:9, no generated audio, with start and end frames | Upscale to 2560×1440, 0.58 s crossfade into the original *Worm Encounter* still, 24 fps H.264 encode, audio removed |

- **Prompts and direction:** Ryan Wolfe with OpenCode, written for this project. Start frames were created by editing the original wallpapers into an earlier moment of the same shot; the original wallpaper was used as the end frame in both videos.
- **Krea AI** — API platform, job billing, and model access: [krea.ai](https://www.krea.ai/) · [API documentation](https://www.krea.ai/docs/developers/introduction).
- **Google** — Nano Banana 3 (opening frames) and Veo 3.1 Fast (Worm Encounter animation). Google and the model names are trademarks of Google LLC.
- **Kling AI / Kuaishou** — Kling 4.5 Preview (Worm Stampede animation). Kling and its model names are trademarks of their respective owners.
- **ffmpeg** — scaling, crossfades, trimming, audio removal, and H.264 encoding: [ffmpeg.org](https://ffmpeg.org/).
- **ImageMagick** — contact sheets in `docs/`: [imagemagick.org](https://imagemagick.org/).
- **Development-only generations not included in this release:** Google Veo 3.1 Fast (two stampede evaluations) and Kling 4.0 Flash via Krea AI were also tested while choosing the final Worm Stampede take. No files from those generations are distributed here.

### Third-party notices

- *Dune*, *Arrakis*, and all related names, characters, images, film stills, and marks are the property of their respective rights holders, including Legendary Entertainment and Warner Bros. Entertainment. This is an **unofficial fan-made theme** and is not affiliated with, sponsored by, or endorsed by the filmmakers, studios, or rights holders.
- Third-party wallpapers, film stills, artwork, AI model names, and trademarks remain the property of their original owners and are credited above. They are **not relicensed by the GPL**: the GPL-2.0 license below covers the original theme configuration, palette, documentation, and local edits in this repository. If you plan to redistribute the wallpapers or intro videos elsewhere, verify that your intended use is permitted by the relevant rights holders and by Krea's and the model providers' terms.
- The matching icon set's credits and licensing are documented in [kvorschk/omarchy-arrakis-icons](https://github.com/kvorschk/omarchy-arrakis-icons).

## License

Original work in this repository — the theme configuration, palette, documentation, contact sheets, and local intro edits — is licensed under the **GNU General Public License, version 2 only** (`GPL-2.0-only`). See [LICENSE](LICENSE) for the full text.

Omarchy-derived material remains available under Omarchy's MIT License; its notice is reproduced in [LICENSES/Omarchy-MIT.txt](LICENSES/Omarchy-MIT.txt). Third-party assets remain subject to the notices in [Credits](#credits).
