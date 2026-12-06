# Commands

| Command | What it does |
|---|---|
| `windoof doctor` | Checks the system for what windoof needs (Rosetta, GPTK, innoextract, Steam setup). |
| `windoof setup-gptk [path]` | Imports D3DMetal from a Game Porting Toolkit you provide. windoof never downloads it. |
| `windoof run <exe\|name> [-- args]` | Starts a Windows program. Flags: `--gfx`, `--prefix`, `--runtime`. |
| `windoof install [setup] --name <name>` | Runs a setup program in its own prefix and registers the app. GOG offline installers are unpacked with `innoextract` (`--run-installer` runs them in Wine instead, `--exe` picks the exe). |
| `windoof list` | Lists prefixes and installed apps. |
| `windoof rm <name>` | Removes a prefix with its apps and logs. Asks first. |
| `windoof shell <name> [winecfg\|regedit\|cmd\|explorer]` | Opens a Wine tool in a prefix. |
| `windoof kill <name>` | Stops all Wine processes of a prefix. |
| `windoof logs <name>` | Shows the newest log of a prefix. |
| `windoof deps <name> <verb>...` | Installs dependencies (for example `vcrun2022`, `d3dx9`) into a prefix. |
| `windoof upgrade <name>` | Upgrades runtime, components or fixes of a prefix, with a backup. `--runtime <id>`, `--components`, `--fixes`, `--rollback`. |
| `windoof runtime list\|install\|use\|rm` | Manages Wine runtimes. `use` sets the default for new prefixes. |
| `windoof fixes update` | Loads the newest signed index and fix database. |
| `windoof steam setup` | Creates the `steam` prefix and installs Windows Steam. Run again to repair. |
| `windoof steam open` | Starts Steam. |
| `windoof steam list` | Installed games with AppID, fix revision, how to start, notes. |
| `windoof steam run <appid\|name> [-- args]` | Starts a game directly, with all fixes. |
| `windoof steam sync` | Applies fixes and game files of all installed games now. |
| `windoof steam stop` | Quits Steam. Works offline. |

See also: [Steam](Steam), [Runtimes](Runtimes), [Troubleshooting](Troubleshooting).
