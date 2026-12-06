# Fixes

A fix entry is a TOML file. It matches a program and sets settings for it. Fixes come from the signed index (`index/fixes/` in the repo) or from your own folder `fixes/local/` in the [data directory](Data-Directory).

## Which fix wins

- A local fix wins over an index fix.
- A match by `sha256` wins over a match by name.
- `windoof fixes update` loads new index fixes.

## Fields

| Field | Meaning |
|---|---|
| `id` | Unique name of the fix. |
| `revision` | Number. Raise it when stateful parts change; then the fix is applied again. |
| `notes` | Free text, shown to the user. |
| `known_broken` | `true` marks a program that does not work. |
| `min_windoof` | Lowest windoof version that may use this fix, for example `"0.7.0"`. Older windoof skips it with a note. |
| `needs_windoof_run` | Steam only: the game must start with `windoof steam run`. |
| `anticheat` | `"eac"` or `"battleye"`. A note only. |
| `[match]` | `exe = "game.exe"`, `sha256 = ["..."]`, `product = "..."` or `steam_appid = 123`. |
| `[settings]` | Same keys as `windoof.toml`, see [Settings](Settings). |
| `[[registry]]` | `key`, `name`, `type` (`REG_SZ` or `REG_DWORD`), `value`. Applied once per revision. |
| `[game_files]` | Steam only: `components = [ { name = "...", version = "..." } ]`. Puts the files of these components into the game folder. See [Steam](Steam#files-in-game-folders). |

**Stateless** parts (`gfx`, `env`, `args`, `dll_overrides`) apply on every start. **Stateful** parts (`registry`, `deps`, `windows_version`) apply once per revision and are recorded in `prefix.json`.

## Local fixes

```toml
# <data directory>/fixes/local/my-game.toml
id = "my-game"
revision = 1
notes = "Needs dxvk."

[match]
exe = "game.exe"

[settings]
gfx = "dxvk"

[[registry]]
key = 'HKEY_CURRENT_USER\Software\MyGame'
name = "Mode"
type = "REG_DWORD"
value = "1"
```

Each table (`[settings]`, `[match]`) may appear only once in a file. A duplicate table makes the file invalid and windoof skips it. Check with `windoof steam sync` or the log.

To set a DLL override for one exe only, use a registry value under AppDefaults:

```toml
[[registry]]
key = 'HKEY_CURRENT_USER\Software\Wine\AppDefaults\game.exe\DllOverrides'
name = "ddraw"
type = "REG_SZ"
value = "native,builtin"
```

## Limits for index fixes

Fixes from the index cannot run code. Local fixes have no such limits.

- `env`: only `WINEESYNC`, `WINEMSYNC`, `WINEDEBUG`, `WINE_LARGE_ADDRESS_AWARE`, `ROSETTA_ADVERTISE_AVX` and names starting with `DXVK_`, `DXMT_`, `D3DM_`, `MTL_`, `MVK_`, `SDL_`. Never `DYLD_*`, `LD_*`, `PATH`, `HOME`, `WINEDLLPATH`, `WINEPREFIX`, `WINELOADER`, `WINESERVER`.
- `dll_overrides`: only `native`, `builtin`, `native,builtin`, `builtin,native`, `disabled`. Never paths.
- Registry: no control characters, no `[` or `]` in key or name. Autostart keys (`Run`, `RunOnce`, `Winlogon`, `Image File Execution Options`, services) are refused.

## For index authors

- Fixes that use a field old windoof does not know (like `[game_files]`) go into `index/fixes/gated/` and must set `min_windoof`.
- A `game_files` component must not have `default = true`. Its version in the fix is exact.
- Never change the case of a `to` path in a later revision.
- To retire a fix with game files, first publish a revision without `[game_files]`. windoof then puts Steam's originals back.
- Details: `index/README.md` in the repo.
