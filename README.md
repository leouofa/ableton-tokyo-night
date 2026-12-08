# ableton-tokyo-night

Ableton Live 12 theme: [Tokyo Night](https://github.com/folke/tokyonight.nvim) (Night variant) applied to Live's
factory **Classic Medium Dark** theme.

`Tokyo Night.ask` is a recolour of `Classic Medium Dark.ask`: the XML structure, schema header, alpha channels,
blend factors and HSL tuning values are untouched — only the `Value="#…"` colour attributes changed.

## Install (macOS)

> **Tested on macOS only.** Built and verified against Ableton Live 12 on macOS.
> The install steps below have not been tested on Windows.

1. Open **Finder → Applications**, right-click **Ableton Live 12**, and choose **Show Package Contents**.
2. Navigate to `Contents/App-Resources/Themes/`.
3. Drop `Tokyo Night.ask` into that folder.
4. Reopen Live 12, press <kbd>Cmd</kbd> + <kbd>,</kbd> (Settings) → **Theme / Display**, and select
   **Tokyo Night** from the Theme dropdown.

If Finder refuses to copy into the bundle (for example when the app is owned by an admin account), use:

```sh
sudo cp "Tokyo Night.ask" "/Applications/Ableton Live 12 Suite.app/Contents/App-Resources/Themes/"
```

> **Note:** files inside the app bundle are replaced when Ableton updates or reinstalls Live — repeat step 3
> afterwards.

## Palette

| role | colour |
|---|---|
| Desktop / app background | `#1a1b26` |
| Surface areas, clip slots | `#16161e` |
| Controls (buttons, knobs) | `#24283b` |
| Panels, browser bar, prefs | `#292e42` |
| Detail view / tree headers | `#343b58` |
| Foreground text | `#c0caf5` |
| Primary / on / chosen / progress | `#7aa2f7` |
| Selection | `#7dcfff` on `#16161e` |
| Range, threshold, alternative | `#7dcfff` |
| Play | `#9ece6a` |
| Record, armed, automation, velocity | `#f7768e` |
| Alert, learn key, orange VU | `#ff9e64` |
| Learn MIDI, scale awareness | `#bb9af7` |
| Disabled / secondary text | `#737aa2` |
| Comment-level text | `#565f89` |

**Clips 1–16:** `#e0af68 #d9bc7a #c3e88d #a9c97e #9ece6a #7fd88f #7dcfff #4a7fb5 #bb9af7 #f7768e #db4b4b #ff9e64 #ffc777 #ffe6b3 #dbe3ff #8b93ba`

**Operators 1–4:** `#e0af68 #73daca #7aa2f7 #ff9e64`
**Zones:** key `#bcdb9c`/`#6fa05a`, velocity `#f9aebb`/`#f7768e`, selector `#b7c8f5`/`#4d6fd0`
**VU meters:** green `#9ece6a` → yellow `#e0af68` → red `#f7768e`; phones purple→cyan; sends yellow→blue; GR blue→orange.

## How it was mapped

1. **Neutral ramp** — the source's ~30 greys are mapped onto Tokyo Night's surface ladder *in order*, so the
   original contrast hierarchy (dark arrangement, lighter device panel) survives.
2. **Accents by role** — amber "active" becomes Tokyo blue, cyan ranges stay cyan, record/automation red becomes
   `#f7768e`, play green becomes `#9ece6a`, learn purple `#bb9af7`.
3. **Verification** — output parses as XML, has the same 276 elements/attributes as the source, keeps the 6/8-digit
   alpha shape of every value, and the text pairs that matter were contrast-checked (ControlForeground/ControlBackground
   9.0:1, ClipText on all 16 clips ≥ 4.3:1, selection 11.3:1).

## Tuning

If the device panel feels too light, change `DetailViewBackground`/`TreeColumnHeadBackground`/`SurfaceHighlight`
from `#343b58` to `#2f334d`. `ControlBackground` (`#24283b`) and `SurfaceBackground` (`#292e42`) are the other
easy comfort knobs. Clip saturation is controlled by `ClipBlendFactor` (left at the factory `0.758`).
