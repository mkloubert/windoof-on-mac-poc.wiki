# Runtimes

A runtime is a Wine build. windoof downloads it from the signed index and checks its SHA-256.

## Current runtimes

| ID | Based on | Notes |
|---|---|---|
| `windoof-wine-cx26.3.0-6` | CrossOver 26.3 sources (Wine 11.0), x86_64, needs Rosetta 2 | **Default.** 32-bit DirectSound mixer uses SSE2. Fixes stuttering sound in 32-bit games with many sounds (Yuri's Revenge). |
| `windoof-wine-cx26.3.0-1` … `-5-vk` | same | Older builds, kept for existing prefixes. |
| `gcenx-wine-devel-11.21` | Gcenx wine-devel 11.21 | First runtime, kept for existing prefixes. |

Builds come from [windoof-wine](https://github.com/mkloubert/windoof-wine) (GitHub Actions). Its patches are in `patches/` there.

## Prefixes are frozen

A prefix keeps its runtime until you upgrade it:

```sh
windoof upgrade <name> --runtime windoof-wine-cx26.3.0-6 --components
windoof upgrade steam --runtime windoof-wine-cx26.3.0-6
windoof upgrade <name> --rollback        # undo the last upgrade
```

The runtime of a prefix is in `prefixes/<name>/prefix.json` (`runtime`).

## Commands

| Command | Meaning |
|---|---|
| `windoof runtime list` | Installed and available runtimes. |
| `windoof runtime install <id>` | Download a runtime. |
| `windoof runtime use <id>` | Default for new prefixes. |
| `windoof runtime rm <id>` | Remove a runtime. |
| `--runtime path:/some/wine` | Use your own Wine build (not checked against the index). |

## Rosetta 2

The runtimes are x86_64 builds and need Rosetta 2. Rosetta runs old x87 floating point code slowly. This is why the DirectSound mixer is built with SSE2.
