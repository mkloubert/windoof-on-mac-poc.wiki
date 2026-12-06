# Troubleshooting

## Symptoms

| Symptom | Cause | Fix |
|---|---|---|
| Old game says "graphics mode not supported" or shows a black screen with sound and cursor | DirectDraw game; Steam ships DDrawCompat as `ddraw.dll`, which does not work in Wine | A fix with cnc-ddraw. RA2/YR: see [Red Alert 2 and Yuri's Revenge](Game-Red-Alert-2-and-Yuris-Revenge). |
| Sound stutters or plays slowly in 32-bit games with many sounds; game runs fine | Wine's DirectSound mixer used x87 code, which Rosetta 2 runs slowly | Runtime `windoof-wine-cx26.3.0-6`: `windoof upgrade <name> --runtime windoof-wine-cx26.3.0-6`. See [Runtimes](Runtimes). |
| <a id="mouse-only-in-part-of-the-screen"></a>Mouse only reaches the top-left part of the screen after you change the resolution **in the game** | The mouse area (cursor clip) keeps the old resolution after the mode change | Set the resolution in the game's settings file before start, or change it in the game, quit and start again. Example: [Red Alert 3](Game-Red-Alert-3). |
| Game menu is half size, mouse caught in one area (cnc-ddraw games) | Menu dialogs are not scaled by plain cnc-ddraw | cnc-ddraw fork with `fixchilds=5` (in the RA2 fix). |
| `windoof upgrade` hangs with no output after the download | Autostart programs (for example `steam.exe -silent`) keep `wineserver -w` waiting | Fixed in windoof: it waits at most 20 seconds, then stops the server. Update windoof. |
| A local fix does nothing; sync says "0 with a fix" | The file is invalid, for example a table like `[settings]` twice | Check the file. Each table only once. |
| A fix is skipped with "update windoof" | The fix has `min_windoof` newer than your windoof | Build or install a newer windoof. |
| Steam window is black | Steam's browser needs `--in-process-gpu` | `windoof upgrade steam` once (adds `steam-webhelper`). |
| windoof does not place game files | Game not idle (`StateFlags` not `4`), or the file was changed by you | `windoof steam list` shows a note. See [Steam](Steam#files-in-game-folders). |

## Collect evidence before you change things

Do not guess. Look first.

| Question | Command |
|---|---|
| What did windoof and Wine say? | `windoof logs <name>` |
| Which runtime does the prefix use? | `cat ~/Library/Application\ Support/windoof/prefixes/<name>/prefix.json` |
| Is the game running, how much CPU? | `ps aux \| grep -i '\.exe'` |
| What does a process spend time on? | `sample <pid> 10` or `sudo spindump <pid> 10` (shows thread names) |
| Which displays, Retina, scaling? | `system_profiler SPDisplaysDataType \| grep -E "Resolution\|UI Looks\|Main Display"` |
| Wine Mac driver settings | `grep -A8 -i '\[Software\\\\Wine\\\\Mac Driver' "$P/user.reg"` |
| DPI | `grep -i LogPixels "$P/user.reg" "$P/system.reg"` (`0x60` = 96, default) |
| Steam game state | `grep -h StateFlags .../steamapps/appmanifest_*.acf` |

Set `P` first: see [Data Directory](Data-Directory#quick-variable-for-the-shell).

## Edit Windows text files safely

Game `.ini` files often have Windows line ends (CRLF). `sed -i` on macOS can break them. Use `perl`, and make a backup first:

```sh
cp "$F" "$F.before"
perl -pi -e 's/^Key = .*?(\r?)$/Key = value$1/' "$F"
```
