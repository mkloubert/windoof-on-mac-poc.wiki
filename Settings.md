# Settings

## Where settings come from

Later layers win:

1. windoof defaults
2. `[defaults]` in `config.toml`
3. the fix entry (from the index or `fixes/local/`)
4. `windoof.toml` of the program
5. command line flags (`--gfx`, `--runtime`, ...)

## `windoof.toml` (one program)

Put it next to the `.exe`. For an installed app, put it in `prefixes/<name>/`. Do **not** put it into a Steam game folder: Steam may delete it. Use a [local fix](Fixes#local-fixes) for Steam games.

| Key | Values | Meaning |
|---|---|---|
| `gfx` | `auto`, `d3dmetal`, `dxmt`, `dxvk`, `wined3d`, `vulkan` | Graphics backend. See [Graphics](Graphics). Unknown values are an error. |
| `runtime` | runtime ID or `path:/...` | Wine runtime for a new prefix. |
| `windows_version` | `win10`, `win11`, `win7`, ... | Set once when it differs from the prefix. New prefixes start with `win10`. |
| `args` | list of strings | Extra start arguments for the program. |
| `deps` | list of verbs | Installed once into the prefix. |
| `[env]` | name = value | Environment variables. |
| `[dll_overrides]` | dll = mode | Wine DLL overrides. |

```toml
gfx = "dxvk"
windows_version = "win10"
args = ["-windowed"]
deps = ["vcrun2022"]

[env]
DXVK_HUD = "fps"

[dll_overrides]
d3d9 = "native,builtin"
```

Your own files (`windoof.toml`, `config.toml`) may set any `env` and `dll_overrides`. Fix entries from the index have limits, see [Fixes](Fixes#limits-for-index-fixes).

## `config.toml` (global)

In the [data directory](Data-Directory).

| Key | Meaning |
|---|---|
| `default_runtime` | Runtime for new prefixes (`windoof runtime use <id>` sets it). |
| `index_url` | Where the signed index is loaded from. |
| `[defaults]` | Same keys as `windoof.toml`, for all programs. |

## Environment variables

| Variable | Meaning |
|---|---|
| `WINDOOF_HOME` | Use another data directory. |
| `WINDOOF_INDEX_URL` | Load the index from another URL. |
| `WINDOOF_INDEX_PUBKEY` | Public key for the index signature, if the binary has none built in. |
