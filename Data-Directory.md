# Data directory

Default: `~/Library/Application Support/windoof/`. Set `WINDOOF_HOME` to use another folder.

| Path | What is in it |
|---|---|
| `config.toml` | Global settings, see [Settings](Settings). |
| `index/` | The last loaded signed index. |
| `fixes/local/` | Your own fix entries, see [Fixes](Fixes#local-fixes). |
| `runtimes/<id>/` | Installed Wine runtimes. |
| `runtimes/.overlays/` | Runtime plus graphics layers, combined. |
| `components/<name>/<version>/` | Graphics layers and other components. |
| `prefixes/<name>/` | One Wine prefix per program (`drive_c`, `user.reg`, `system.reg`). |
| `prefixes/<name>/prefix.json` | Runtime, components and applied fix revisions of the prefix. |
| `prefixes/steam/.windoof-gamefiles/<appid>/` | Backups of Steam's game files. |
| `apps.json` | Installed apps (name → prefix + exe). |
| `logs/<prefix>/` | Logs, the 10 newest are kept. `windoof logs <name>` shows the newest. |
| `cache/` | Downloads, by SHA-256. |

## Inside a prefix

| Windows path | Mac path (inside `prefixes/<name>/`) |
|---|---|
| `C:\` | `drive_c/` |
| `%APPDATA%` | `drive_c/users/crossover/AppData/Roaming/` |
| `%USERPROFILE%\Documents` | `drive_c/users/crossover/Documents/` |
| `HKEY_CURRENT_USER` | `user.reg` |
| `HKEY_LOCAL_MACHINE` | `system.reg` |

The user name in the prefix is `crossover` because the runtime is built from CrossOver sources.

## Quick variable for the shell

```sh
P=~/Library/Application\ Support/windoof/prefixes/steam
```
