# Command & Conquer: Red Alert 2 and Yuri's Revenge

**Steam AppID:** 2229850 (both games in one app)
**Status:** works with the index fix: full screen, menus, mouse, sound.

## What windoof does by itself

Fix `cnc-red-alert-2-yuris-revenge` (in `index/fixes/gated/`, needs **windoof 0.7.0**):

- Puts the component `cnc-ddraw-ra2` into the game folder: `ddraw.dll` and `ddraw.ini`. Steam's own `ddraw.dll` (DDrawCompat) is saved and comes back if the fix is removed.
- Sets `ddraw = native,builtin` for `game.exe` and `gamemd.exe` (AppDefaults).

`cnc-ddraw-ra2` is the fork [robnadin/cnc-ddraw-ra2](https://github.com/robnadin/cnc-ddraw-ra2) (MIT, commit `7f9fef1`). It adds `fixchilds=5` and `async_child_setup`, so the menus are scaled to full screen and the mouse reaches everything. It is mirrored in [windoof-wine releases](https://github.com/mkloubert/windoof-wine/releases) (`cncddraw-ra2-7f9fef1-1`).

## What you do yourself

- Use runtime `windoof-wine-cx26.3.0-6` for clean sound: `windoof upgrade steam --runtime windoof-wine-cx26.3.0-6`.
- Choose the resolution in the game (for example 1024x768). cnc-ddraw scales it to the screen.

## Important `ddraw.ini` values

| Section | Key | Value | Why |
|---|---|---|---|
| `[ddraw]` | `renderer` | `opengl` | Works on macOS. |
| `[ddraw]` | `fullscreen`, `windowed` | `true`, `true` | Borderless full screen. |
| `[ddraw]` | `maintas`, `boxing` | `true`, `false` | Keep aspect ratio, no integer boxing. |
| `[game]`, `[gamemd]` | `fixchilds` | `5` | Scale the menu dialogs (fork only). |
| `[gamemd]` | `async_child_setup` | `true` | Yuri's Revenge menu (fork only). |
| `[game]`, `[gamemd]` | `maxfps` | `60` | |

If you change `ddraw.ini` yourself, windoof leaves it alone. Delete it to get windoof's version back at the next sync.

## Known problems and their history

| Symptom | Cause | Fix |
|---|---|---|
| RA2: "graphics mode not supported"; YR: black screen with sound | Steam's `ddraw.dll` is DDrawCompat | cnc-ddraw |
| YR menu frozen on the first frame | Steam's DDrawCompat and wrong overrides | cnc-ddraw with `native,builtin` per exe |
| Sound stutters in battle | x87 DirectSound mixer under Rosetta 2 | runtime `-6` (SSE2 mixer) |
| Menu half size, mouse caught in one area | plain cnc-ddraw does not scale menu dialogs | fork with `fixchilds=5` |

## Not tested yet

- Loading a save game in Yuri's Revenge.
- Red Alert 2 (not Yuri's Revenge) with the fork.

## Tested with

windoof 0.7.0 (dev), runtime `windoof-wine-cx26.3.0-6`, macOS 26, December 2026.
