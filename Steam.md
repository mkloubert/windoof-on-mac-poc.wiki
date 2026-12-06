# Steam

windoof runs Windows Steam in one shared prefix named `steam`.

## Quick reference

| Task | Command |
|---|---|
| Install or repair Steam | `windoof steam setup` |
| Start Steam | `windoof steam open` or the app **Steam (windoof)** |
| See games, fixes, notes | `windoof steam list` |
| Apply fixes now | `windoof steam sync` |
| Start a game with all fixes | `windoof steam run <appid\|name>` |
| Quit Steam | `windoof steam stop` |
| New runtime for Steam | `windoof upgrade steam --runtime windoof-wine-cx26.3.0-6` |
| Undo the last fix change | `windoof upgrade steam --rollback` |

## Graphics in the `steam` prefix

One fixed profile for all games: Direct3D 10/11 → DXMT, Direct3D 8/9 → DXVK, Vulkan → KosmicKrisp. `gfx = "d3dmetal"` is not supported here. See [Graphics](Graphics).

## How fixes reach Steam games

- Fixes match by `[match] steam_appid`.
- Before Steam starts and every few seconds while it runs, windoof checks installed games and applies their fixes once per revision.
- Games that are still downloading or updating are skipped.
- `windoof steam list`, column FIX: `<fix id> r<applied>/<index>`. `r0` means not applied yet.
- Fixes with `env` or `args` need `windoof steam run`. The START column says so.

## Files in game folders

Some fixes put files into the game folder (for example `ddraw.dll`). Needs windoof 0.7.0.

- Steam's original file is saved in `prefixes/steam/.windoof-gamefiles/<appid>/orig/`. It comes back when the fix no longer needs the file.
- After "Verify integrity" or a game update, the next sync puts windoof's file back.
- A file you changed yourself is left alone. `steam list` shows a note. Delete the file to get windoof's version back.
- windoof only places files when the game is fully installed and idle (`StateFlags` = `4` in the appmanifest).

Check `StateFlags`:

```sh
grep -h StateFlags ~/Library/Application\ Support/windoof/prefixes/steam/drive_c/Program\ Files\ \(x86\)/Steam/steamapps/appmanifest_*.acf
```

## Useful paths

| What | Path (inside the data directory) |
|---|---|
| Steam install | `prefixes/steam/drive_c/Program Files (x86)/Steam/` |
| Games | `.../Steam/steamapps/common/<game>/` |
| App manifests | `.../Steam/steamapps/appmanifest_<appid>.acf` |
| Save games and settings of many games | `prefixes/steam/drive_c/users/crossover/AppData/Roaming/` and `.../Documents/` |
| Game file backups | `prefixes/steam/.windoof-gamefiles/<appid>/` |

## Do not

- Do not put `windoof.toml` into a game folder. Use a [local fix](Fixes#local-fixes).
- `windoof rm steam` deletes Steam with **all** games and local saves.
