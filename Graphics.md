# Graphics

## Backends

| `gfx` value | Handles | How | Notes |
|---|---|---|---|
| `auto` | everything | windoof reads the exe's imports and picks (`d3d12` → d3dmetal, `d3d10/11`/`dxgi` → dxmt, `d3d8/9` → dxvk, `ddraw` → wined3d, `vulkan-1` → vulkan, Unity games → dxmt) | Default. If a backend is not usable, windoof falls back (dxmt → dxvk → wined3d). d3dmetal has no fallback. |
| `dxmt` | Direct3D 10, 11 | DXMT → Metal | |
| `dxvk` | Direct3D 8, 9 (10, 11) | DXVK → Vulkan → KosmicKrisp → Metal | KosmicKrisp needs macOS 26. |
| `vulkan` | Vulkan games | KosmicKrisp → Metal | |
| `d3dmetal` | Direct3D 11, 12 | Apple D3DMetal from your GPTK | Import with `windoof setup-gptk`. Not in the `steam` prefix. |
| `wined3d` | everything | Wine's own Direct3D → OpenGL | Fallback. Slow, but wide support. |

## By API

| Game uses | Normal prefix (`auto`) | `steam` prefix |
|---|---|---|
| DirectDraw / Direct3D 1–7 | wined3d | wined3d; old C&C games use cnc-ddraw via a fix |
| Direct3D 8, 9 | DXVK on KosmicKrisp | DXVK on KosmicKrisp |
| Direct3D 10, 11 | DXMT | DXMT |
| Direct3D 12 | D3DMetal (needs GPTK) | not supported |
| Vulkan | KosmicKrisp | KosmicKrisp |

## Force a backend

For one program, in `windoof.toml` or a local fix:

```toml
gfx = "wined3d"
```

Once on the command line: `windoof run Game.exe --gfx dxvk`.

## Retina and resolution

- windoof does not set `RetinaMode` or DPI. Wine's defaults apply: `RetinaMode` off, `LogPixels` 96.
- A game that draws only in the top-left part of the screen, or catches the mouse in one part, often has a resolution mismatch. See [Troubleshooting](Troubleshooting#mouse-only-in-part-of-the-screen).
