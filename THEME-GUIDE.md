# Using Holographic Void 2

## Install and find your settings

Put the theme folder in Etterna's `Themes/` directory. `ThemeInfo.ini` should be directly inside that folder. Select **Holographic Void 2** in Etterna. Paths below are relative to Etterna's data directory, where `Songs/`, `Themes/`, and `Save/` live.

| Settings | Location |
| --- | --- |
| Theme-wide options | `Save/Holographic Void 2_settings/themeConfig.lua` |
| Theme-wide colors | `Save/Holographic Void 2_settings/colorConfig.lua` |
| Per-profile gameplay HUD toggles, positions, and sizes | `Save/LocalProfiles/<profile>/Holographic Void 2_settings/playerConfig.lua` |

Keep the original Holographic Void in its own theme folder. HV2 uses the separate `Holographic Void 2_settings` folders. If you edit a save file manually, close Etterna before editing. Back up any settings you want to keep.

## Song Select and gameplay

| Action | Control |
| --- | --- |
| Chart Preview | Press **Space** with the tabs closed. Press **Esc** to exit Preview. |
| Profile, Scores, Playlists, Search, Tags, Goals | Press **Ctrl+1** through **Ctrl+6**, respectively, or use the on-screen controls. |
| Select a random eligible song | Press **Ctrl+7**. |
| Favorite or permanently mirror the current song | Press **Ctrl+F** or **Ctrl+M**, respectively. |
| Change the music rate | Use the mapped **Effect Up** and **Effect Down** buttons. |

Search by song title with plain text. Use `pack=Pack Name`, `artist=Name`, or `author=Charter` to search a specific field. You can combine fields, for example `pack=Pack Name; title=Song Title`. Press **Enter** to apply the query. **Instant Search** in Theme Options can apply it as you type.

To open **Player Options**, press Start/Enter again when prompted after choosing a chart. The first page has speed, rate, noteskin, scroll direction, Practice, and **Customize Gameplay**. Use **Quick Theme Options** at the bottom to get to the per-profile HUD controls, including the judgment counter, error bar, NPS, leaderboard, and target tracker. Use the individual HUD switches to build a compact layout.

The target tracker shows your live **Wife-point** lead or deficit. For example, `+4.00 (93.00%)` means you have four more Wife points than a 93% pace has earned so far. In **PB** mode the pace is your finished personal best for the current chart and rate. **PB Replay** compares your cumulative points with the saved replay at the same spot in the chart. If the replay comparison is unavailable, the tracker uses the fixed PB percentage. Without an eligible PB, it uses your configured target.

## Scores and Evaluation

Click a local row in **Scores** to open Evaluation, or use its replay button to watch a saved replay. In Evaluation, **Up/Down** cycles hand highlights and the mapped **Effect Up/Down** buttons change the analysis judge. The original score remains available in the score list.

Scroll over the offset plot to zoom vertically. In **Point** mode, hover to see tap statistics through the cursor and click to fit the hit offsets. In **Slice** mode, the statistics cover the highlighted time range. **Trend** cycles the plotted metric and includes **Off**. The Xs at the bottom mark mine hits using your configured Miss color. The tap statistics use the recorded tap events.

Evaluation's percentage comes from Wife scoring. Its point line shows the earned and possible Wife points when the score data supports the displayed percentage. A saved J4 percentage can appear with a dash for points if the saved or reconstructed points cannot reproduce it. Live target tracking uses the engine's current-play points, which are available during play.

## Set up your colors

1. Copy [colorConfig.example.lua](colorConfig.example.lua) to `Save/Holographic Void 2_settings/colorConfig.lua`. Create that directory if needed.
2. Edit the copy in a plain-text editor. Keep the outer `return { ... }`. Use quoted hex strings. `#RRGGBB` sets an opaque color, and `#RRGGBBAA` adds alpha, where `FF` is opaque and `00` is transparent.
3. Restart Etterna after saving to rebuild every screen with the new palette. HV2 reads this file and leaves your edits intact.

A minimal example follows. Each group can be set independently.

```lua
return {
    accent = "#D9B1FF",
    palettes = { judgment = "Classic" },
    msdScale = "Holographic",

    overrides = {
        judgment = { Miss = "#E0A0A0" },
    },
    syncToAccent = {
        clearType = { Clear = true },
    },
}
```

- `accent` is the shared highlight color, used by elements such as the selected song title, expanded pack headings, and the offset plot's slice highlight. The default is `#5ABAFF`. HV2 derives a dim accent at 60% of its HSV brightness. Dedicated grade, judgment, difficulty, and clear-type colors use their own palettes.
- `palettes` sets `Holographic`, `Classic`, or `Custom` separately for `grades`, `judgment`, `difficulty`, and `clearType`. An omitted selection uses `Holographic`.
- `overrides` works with any of the three palettes. Use the group and key names in the tables below. They are case-sensitive. You can also override `goalTracker`, `lifeBar`, and `radar`. For grade keys with punctuation, use Lua's bracket syntax, for example `["AA:"] = "#A5D4B0"`.
- `syncToAccent` uses the same group and key names, with a value of `true`. For an individual color, HV2 uses the accent link first, then a valid hex override, then its palette default. Remove a link or set it to `false` to use the element's own color again. Its hex override can stay in the file.
- `msdScale` sets the rating colors. `Holographic` interpolates between the anchors below, `Classic` uses the older Til Death-style gradient, `None` uses white, `Monochrome` darkens as the rating rises, and `Accent` uses your current accent.
- Mine Xs use the resolved `judgment.Miss` color, including accent links and overrides. Their opacity is reduced for the plot and reduced further for the dimmed hand. Miss bars also use the palette's Miss hue with their own plot opacity.

## Carry over an older palette

If the new file is absent, HV2 can read its own legacy colors from `themeConfig.lua` and `Holographic Void_customColors.lua` or `HVCustomColors.lua` in the **HV2** settings folder. When `colorConfig.lua` exists, its missing or invalid entries use built-in defaults. A file with invalid Lua uses the built-in palette. Restore the example or correct the syntax, then restart.

To carry over colors from original Holographic Void, copy the values you want into the new HV2 file using this mapping.

| Old setting | New field |
| --- | --- |
| `HV_AccentColor` | `accent` |
| `HV_MSDColorScaleV3` | `msdScale` |
| `HV_GradeColorStyle` | `palettes.grades` |
| `HV_JudgmentColorStyle` | `palettes.judgment` |
| `HV_DifficultyColorStyle` | `palettes.difficulty` |
| `HV_ClearTypeColorStyle` | `palettes.clearType` |
| Custom color groups such as `judgment` and `goalTracker` | `overrides.judgment` and `overrides.goalTracker` |
| `__syncToAccent` | `syncToAccent` |

## Default color reference

The old reference is Holographic Void **2.6.1**. The current reference is HV2 with `colorConfig.lua` set to its defaults. Both start with accent `#5ABAFF`, the Holographic palettes for grades, judgments, difficulty and clear types, and the Holographic MSD scale. Unless listed under **Older keys**, the palette values below apply to both versions.

HV2's **Custom** defaults match the Holographic values in these tables, with separate intermediate grade shades listed under **Grades**. You can use any listed hex value as an override. These are the configurable color defaults and rating anchors. Plain backgrounds, text neutrals, and other fixed rendering colors live in the theme code.

### Grades

| Key | Holographic | Classic |
| --- | --- | --- |
| `AAAAA` | `#FFFFFF` | `#FFFFFF` |
| `AAAA` | `#80C0CF` | `#66CCFF` |
| `AAA` | `#CFD198` | `#EEBB00` |
| `AA` | `#A0CFAB` | `#66CC66` |
| `A` | `#CF9898` | `#DA5757` |
| `B` | `#98B8CF` | `#5B78BB` |
| `C` | `#B898CF` | `#C97BFF` |
| `D` | `#CF98B8` | `#8C6239` |
| `F` | `#606060` | `#CDCDCD` |
| `None` | `#454545` | `#666666` |

Both versions group intermediate grades under their main tier in Holographic and Classic by default. The Custom palette has these intermediate defaults. HV2 also accepts individual intermediate overrides when a built-in palette is selected.

| Intermediate key | Custom |
| --- | --- |
| `AAAA:` | `#85C5D2` |
| `AAAA.` | `#8ACAD6` |
| `AAA:` | `#D4D59D` |
| `AAA.` | `#D9D9A2` |
| `AA:` | `#A5D4B0` |
| `AA.` | `#AAD9B5` |
| `A:` | `#D49D9D` |
| `A.` | `#D9A2A2` |

### Judgments

| Key | Holographic | Classic |
| --- | --- | --- |
| `W1` (Marvelous) | `#F1FFFF` | `#99CCFF` |
| `W2` (Perfect) | `#FFFFB7` | `#F2CB30` |
| `W3` (Great) | `#A0E0A0` | `#14CC8F` |
| `W4` (Good) | `#A0C8E0` | `#1AB2FF` |
| `W5` (Bad) | `#C8A0E0` | `#FF1AB3` |
| `Miss` | `#E0A0A0` | `#CC2929` |
| `Held` (Hold OK) | `#8FBB84FF` | `#F2CB30` |
| `LetGo` (Hold NG) | `#E0A0A0` | `#CC2929` |

### Difficulty

| Key | Holographic | Classic |
| --- | --- | --- |
| `Beginner` | `#98B8CF` | `#66CCFF` |
| `Easy` | `#A0CFAB` | `#099948` |
| `Medium` | `#CFD198` | `#DDAA00` |
| `Hard` | `#CF9898` | `#FF6666` |
| `Challenge` | `#B898CF` | `#C97BFF` |
| `Edit` | `#8C8C8C` | `#666666` |

### Clear types

| Key | Holographic | Classic |
| --- | --- | --- |
| `MFC` | `#E0F8FF` | `#66CCFF` |
| `WF` | `#E0E0E0` | `#DDDDDD` |
| `SDP` | `#CFD198` | `#CC8800` |
| `PFC` | `#CFD198` | `#EEAA00` |
| `BF` | `#B898CF` | `#999999` |
| `SDG` | `#A0CFAB` | `#448844` |
| `FC` | `#A0CFAB` | `#66CC66` |
| `MF` | `#CF9898` | `#CC6666` |
| `SDCB` | `#80C0CF` | `#33BBFF` |
| `Clear` | `#5ABAFF` | `#33AAFF` |
| `Failed` | `#CF9898` | `#E61E25` |
| `Invalid` | `#454545` | `#E61E25` |
| `NoPlay` | `#252525` | `#666666` |
| `None` | `#252525` | `#666666` |

### Goal tracker

| Key | Default |
| --- | --- |
| `Positive` | `#A0CFAB` |
| `Negative` | `#CF9898` |

### Life bar

These are the configured life-bar slots. The displayed life difficulty text uses the accent. The current gameplay metrics hide the stock life meter.

| Key | Default |
| --- | --- |
| `L1` | `#A0CFAB` |
| `L2` | `#A0CFAB` |
| `L3` | `#5ABAFF` |
| `L4` | `#5ABAFF` |
| `L5` | `#CFD198` |
| `L6` | `#E0B080` |
| `L7` | `#CF9898` |
| `Danger` | `#FF4444` |

### Radar

| Key | Default |
| --- | --- |
| `Power` | `#E0B080` |
| `Chaos` | `#B898CF` |
| `Hell` | `#CF9898` |
| `Mach` | `#80C0CF` |
| `Freeze` | `#CFD198` |
| `Earth` | `#A0CFAB` |

### Holographic MSD anchors

The scale interpolates between adjacent rows and holds the last color above 40 MSD.

| MSD | Color |
| --- | --- |
| 0 | `#80C0CF` |
| 10 | `#A0CFAB` |
| 15 | `#CFD198` |
| 20 | `#E0B080` |
| 25 | `#CF9898` |
| 30 | `#CF98B8` |
| 35 | `#B898CF` |
| 40 | `#5C4B7A` |

### Older keys

These Holographic Void 2.6.1 entries were retired in HV2. Their old Holographic and Custom defaults match.

| Group | Key | Old Holographic and Custom | Old Classic |
| --- | --- | --- | --- |
| `judgment` | `Ridiculous` | `#FFD7FF` | `#FF66CC` |
| `clearType` | `RFC` | `#FFD7FF` | `#FF66CC` |
| `clearType` | `RF` | `#E8C8F8` | `#DD66FF` |
| `clearType` | `SDM` | `#D8C0F0` | `#BB66FF` |
| `clearType` | `NGFC` | `#80C0CF` | `#33BBFF` |

### Built-in UI neutrals

These base values are shared by both versions. They are stored as normalized RGBA in the theme code.

| Keys | RGBA |
| --- | --- |
| `Black` | `0,0,0,1` |
| `BG1` | `0.04,0.04,0.04,1` |
| `BG2` | `0.08,0.08,0.08,1` |
| `BG3` | `0.12,0.12,0.12,1` |
| `Border` | `0.18,0.18,0.18,1` |
| `Separator` | `0.22,0.22,0.22,1` |
| `TextDim` | `0.45,0.45,0.45,1` |
| `TextSub` | `0.65,0.65,0.65,1` |
| `Text` | `0.85,0.85,0.85,1` |
| `TextBright`, `White` | `1,1,1,1` |
| `Overlay50` | `0,0,0,0.5` |
| `Overlay75` | `0,0,0,0.75` |
| `Overlay90` | `0,0,0,0.9` |

Current sources are [the color tables](Scripts/02%20Colors.lua) and [the config loader](Scripts/05%20ColorConfig.lua). The older values come from the [Holographic Void 2.6.1 color tables](https://github.com/amagurenuchi/Holographic-Void/blob/v2.6.1/Scripts/02%20Colors.lua) and [custom color defaults](https://github.com/amagurenuchi/Holographic-Void/blob/v2.6.1/Scripts/05%20CustomColors.lua).
