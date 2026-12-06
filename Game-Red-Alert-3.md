# Command & Conquer: Red Alert 3

**Store:** Steam
**Graphics:** Direct3D 9 → DXVK → KosmicKrisp (the `steam` profile)
**Status:** works. Set the resolution before you start the game.

## What windoof does by itself

Nothing special. No fix is needed.

## What you do yourself: the resolution

If you change the resolution **in the running game** (for example from 800x600 to 1920x1080), the picture is right, but the mouse only reaches the top-left part of the screen. The mouse area keeps the old size.

Fix: write the resolution into `Options.ini` while the game is closed, then start the game.

```sh
P=~/Library/Application\ Support/windoof/prefixes/steam
O="$P/drive_c/users/crossover/AppData/Roaming/Red Alert 3/Profiles/<profile>/Options.ini"
cp "$O" "$O.before-res"
perl -pi -e 's/^Resolution = \d+ \d+/Resolution = 1920 1080/' "$O"
grep Resolution "$O"
```

- `<profile>` is the name of your RA3 profile.
- Use `perl`, not `sed`: the file has Windows line ends.
- Changing the resolution in the game, then quitting and starting again, should also work. The game writes `Options.ini` when it quits. Not tested yet.

## Checked and ruled out

With the mouse problem: main display 1920x1080 without Retina scaling, `RetinaMode` not set, `LogPixels` 96. So Retina and DPI were not the cause.

## Tested with

windoof 0.7.0 (dev), runtime `windoof-wine-cx26.3.0-6`, external 1920x1080 display, December 2026.
