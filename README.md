<p align="center">
  <img src=".github/nofilter-header.svg" alt="No Filter" width="100%">
</p>

<p align="center">
  <b>Takes GTA VI's screen filters off.</b><br>
  No dark vignette round the edges, no yellow-green tint over the picture.
</p>

<p align="center">
  <a href="https://github.com/keiranross/nofilter/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/keiranross/nofilter?style=flat-square&color=2b3240&label=release"></a>
  <img alt="GTA VI 1.0.2.1" src="https://img.shields.io/badge/GTA%20VI-1.0.2.1-E81B2C?style=flat-square">
  <img alt="Built for VISE" src="https://img.shields.io/badge/built%20for-VISE-2160F0?style=flat-square">
  <img alt="One Luau script" src="https://img.shields.io/badge/Luau-one%20script-2b3240?style=flat-square">
  <img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-2b3240?style=flat-square">
</p>

---

GTA VI lays a few screen effects over the picture: a vignette that darkens the
edges and the top of the screen, and a warm yellow-green tint. No Filter holds
those effects at their neutral values every frame, so you see the game's
picture without them. It's a single Luau script for
[VISE](https://github.com/letilav0/VISE), and each effect has its own
setting at the top of the file: off, the game's, or anything in between.

## Install

You need GTA VI **1.0.2.1** on PC and
[VISE](https://github.com/letilav0/VISE) **v0.4.0** or newer.

1. Install VISE into your game folder by following its README.
2. Download `nofilter.luau` from the
   [latest release](https://github.com/keiranross/nofilter/releases/latest)
   and copy it into the `scripts` folder VISE loads Luau scripts from.
3. Start the game, or carry on playing: VISE loads the script at once.

To have the game's filters back, delete `nofilter.luau`. The script gives every
value it held back to the game when it's removed.

## Settings

At the top of `nofilter.luau`, one setting per filter. `true` takes it off,
`false` leaves the game's, and a number from `0` to `1` keeps that much of the
game's filter: `vignette = 0.5` keeps half the vignette.

| Setting | Default | What it takes off |
| :--- | :--- | :--- |
| `vignette` | `true` | the dark edges and darker top of the screen: the screen gradient and the vignette |
| `colour_filter` | `true` | the warm yellow-green tint: the colour temperature and its tint |
| `film_grain` | `false` | film grain some screen effects add |
| `lens_effects` | `false` | chromatic aberration and lens distortion some screen effects add |
| `heat_haze` | `false` | the heat shimmer over hot roads and ground in the sun |

| Setting | Default | What it does |
| :--- | :--- | :--- |
| `compare_key` | `"U"` | a keyboard key that shows the game's own filters; press it again to have yours back. `""` for none |
| `compare_notice` | `true` | a short in-game tip, "No Filter: ON" or "No Filter: OFF", when you press the compare key |

Change a value and save the file: VISE reloads the script at once and the
change shows in the next frame.

## How it works

The filters are timecycle values the game works out every frame: it takes them
from the weather, then applies its timecycle modifiers on top. The script holds
each one you switch off at its neutral value through
`VISE::_SET_TIMECYCLE_VAR_OVERRIDE`, which writes it after the game's own
modifiers, and gives it back when you switch it on again or remove the script. A filter
at part strength is held between the two: ten times a second the script reads
the game's own value and holds that fraction of it, so it still follows the
weather and the game's effects.

In normal play the game's own effects (not the weather) switch on a dynamic
screen gradient that darkens the top and the sides of the screen, and set the
colour temperature warm with a green tint. The weather's classic vignette is
often already at 0. `vignette` holds the gradient's multipliers at 1, its
dynamic parts at 0 and the vignette at 0; `colour_filter` holds the colour
temperature and its tint at 0.

## In `vise.log`

Lines start with `nofilter: `. At the start there's one line per setting (off,
at part strength, or left to the game), and two seconds later the game's own values that differ
from the ones held. Every five minutes it logs the game's own values again. The compare key logs
a line each time you press it.

## License

No Filter is free software under the [GNU General Public License v3.0](LICENSE).
