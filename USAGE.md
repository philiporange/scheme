# scheme usage reference

`scheme` is a single bash script that rewrites the `colorscheme` line and the `set background=` line in your Neovim `init.vim`, so you can switch themes from the shell.

## Quick Start

```bash
sudo ./INSTALL
scheme zenburn --dark
```

This sets `colorscheme zenburn` and `set background=dark` in `~/.config/nvim/init.vim`. The script prints nothing on success and always exits with status 0.

## Installation

Prerequisites:

- bash
- GNU `sed` (the script calls `sed -i` with no backup suffix, which is the GNU form)
- an existing `~/.config/nvim/init.vim`
- root privileges for the installer

Install:

```bash
sudo ./INSTALL
```

The installer:

1. Exits with "Please run as root" (status 1) if not run as root.
2. If `/usr/local/bin/scheme` already exists, copies it to `/usr/local/bin/scheme.bak` and prints a message.
3. Copies `scheme.sh` to `/usr/local/bin/scheme`, prints `Installed scheme.sh to /usr/local/bin/scheme`, makes it executable, and prints `Installation completed successfully.`

You can also run `./scheme.sh` directly without installing.

## Command reference

```
scheme [COLORSCHEME] [--light | --dark]
```

| Argument | Meaning |
|---|---|
| `COLORSCHEME` | Any argument that is not `--light` or `--dark`. The first such argument is used as the colorscheme name; further ones are ignored. |
| `--light` | Sets the background to `light`. |
| `--dark` | Sets the background to `dark`. |

Arguments can appear in any order. If both `--light` and `--dark` are given, the last one wins. With no arguments the script changes nothing.

## Behaviour

- The target file is `~/.config/nvim/init.vim`. It is built from the variables `CONFIG_PATH` (`~/.config/nvim`) and `INIT_FILE` (`init.vim`) at the top of the script, with `~` expanded to `$HOME`. To use another location, edit those two variables.
- If a colorscheme was given, every line matching `^\s*colorscheme\s\+.*` (optional leading whitespace, the word `colorscheme`, then anything) is replaced with `colorscheme <name>`. Leading whitespace is dropped.
- If a background flag was given, every line matching `^\s*set\s\+background=.*` is replaced with `set background=<light|dark>`.
- Lines are only replaced, never added. If `init.vim` has no `colorscheme` or `set background=` line, nothing changes for that setting.
- The edit is in place, with no backup of `init.vim`.

## Examples

Change only the colorscheme:

```bash
scheme gruvbox
```

Change only the background:

```bash
scheme --light
```

Change both, in either order:

```bash
scheme zenburn --dark
scheme --dark zenburn
```

Example `init.vim` lines the script can rewrite:

```vim
colorscheme desert
set background=dark
```

After `scheme gruvbox --light`:

```vim
colorscheme gruvbox
set background=light
```

## Configuration

There are no environment variables or config files. The only settings are the two variables at the top of `scheme.sh`:

| Variable | Default | Purpose |
|---|---|---|
| `CONFIG_PATH` | `~/.config/nvim` | Directory containing the Neovim config. |
| `INIT_FILE` | `init.vim` | Config file name. |

For the installed copy, edit `/usr/local/bin/scheme`.

## Known issues

- `sed -i` is called without a suffix argument, which works on GNU sed but fails on BSD sed (the default on macOS).
- The colorscheme name is placed into a sed substitution unescaped and unquoted, so names containing `/`, `&` or `\` break the command or produce wrong output.
- The init file path is not quoted in the `sed` calls, so a `$HOME` containing spaces will fail.
- If `init.vim` does not exist, `sed` prints an error but the script still exits with status 0.
- Only the first non-flag argument is used; extra ones are silently ignored.
- An init file using Lua (`init.lua`) is not supported.

## Troubleshooting

- "Please run as root": run the installer with `sudo ./INSTALL`.
- `sed: can't read ...: No such file or directory`: `init.vim` is not at the configured path. Create it or edit `CONFIG_PATH` and `INIT_FILE`.
- Nothing changes after running `scheme`: `init.vim` has no line starting with `colorscheme` or `set background=` (after optional whitespace); add one first.
