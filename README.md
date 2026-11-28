# ppgmod — People Playground mod manager (Steam / Proton)

A small CLI (Python 3, stdlib + `7z`/`unrar`) that installs People Playground
mods into the Steam version running under Proton. No GUI, no game restart
required to manage files.

## Install

```bash
git clone https://github.com/Enigmancrack/ppgmod
chmod +x ppgmod/ppgmod
ln -sf "$PWD/ppgmod/ppgmod" ~/.local/bin/ppgmod   # optional
```

The mods directory defaults to
`~/.local/share/Steam/steamapps/common/People Playground/Mods`.
Override with `PPGMOD_DIR` (a trailing slash is fine).

## Commands

```bash
ppgmod install ~/Downloads/some_mod.rar        # .rar, .zip, .7z, .tar.gz/.tgz/.tar.xz, or a folder
ppgmod install ~/Downloads/mod.zip --force     # reinstall over an existing one
ppgmod install ~/Downloads/mod.rar --name "My mod"   # force the folder name
ppgmod list                                    # installed mods (+ duplicate Name warning)
ppgmod disable "Active Humans"                 # Active: false
ppgmod enable  "Active Humans"                 # Active: true
ppgmod remove  "Active Humans" --force         # move to Mods/.trash (never delete)
ppgmod doctor                                  # strict check of the game patch + compiler + config
ppgmod path                                    # print the mods directory
```

Without `--force`, `remove` asks in a terminal and refuses in non-interactive
mode. `enable`/`disable`/`remove` match the exact folder name first, then `Name`
from `mod.json`. With duplicate `Name` values, pass the folder name.

## What `install` does

1. Extracts the archive: ZIP (`zipfile`), TAR/TGZ/TXZ (`tarfile`), everything
   else via `7z`, falling back to `unrar`. On failure it prints the real reason
   (rc + stderr).
2. Finds the **least nested `mod.json`** — handles double folders such as
   `active_humans_/active_humans_/mod.json`.
3. Copies only the mod root into a staging folder `Mods/.ppgmod-new-*` and drops
   junk (`.vs`, `obj`, `bin`, `.git`, `__MACOSX`, `*.sln`, `*.csproj`, …).
4. Swaps the target folder only after a successful copy. The old version goes to
   `Mods/.trash/<name>-<timestamp>` — it is never deleted outright.
5. Sets `Active: true`, validates `mod.json` and reports missing scripts.
6. If a mod with the same `Name` already exists in a different folder (e.g.
   `Active Humans` vs `Active Humans!`), it refuses without `--force`; with
   `--force` it reinstalls **into that existing folder** instead of creating a
   duplicate.
7. Refuses to install a folder into itself / across the source (`source and
   target overlap`).
8. The game compiles the mod on its next start.

## `doctor`

Strict, exit code 1 on any problem:

| file | expected value |
|---|---|
| `People Playground_Data/Managed/Assembly-CSharp.dll` | md5 `e9c91e1739c6345b834610957da4e07d` |
| `ppgModCompiler/PPGModCompiler.dll` | md5 `66cea1dcb04a24d385cf722e3036731c` |
| `ppgModCompiler/PPGModCompiler.exe` | must exist |
| `ppgModCompiler/config.json` | exactly `{"Hostname":"127.0.0.1","Port":32513,"ShutdownWhenGameNotFound":true}` |

It also warns about duplicate `Name` values between folders. After a game update,
files overwritten by Steam show up as `UNKNOWN` — re-apply your patch then.

## Compatibility

People Playground 1.27.18 (buildid 25467926). Public builds after the September
2026 malware incident disable local script mods on purpose ("Safe Mode"). This
manager only manages files; it does not patch the game and it does not ship game
binaries. If your build does not load local script mods, this tool cannot change
that.

## Why not just copy folders?

Because mod archives on the Workshop and elsewhere are inconsistent: nested
folders, junk build output, duplicate `Name` values, and a `mod.json` that does
not match the folder. `ppgmod` normalises all of that and keeps a trash folder
instead of destroying the previous version.

## Licence

MIT.
