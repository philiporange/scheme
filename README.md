# scheme

A bash script to update the `colorscheme` and `set background` settings in a Neovim `init.vim` configuration file from the command line.

## Prerequisites

- Neovim configured with an `init.vim` file (default: `~/.config/nvim/init.vim`).
- Bash.
- GNU `sed` (`sed -i` without a backup suffix).
- Root (`sudo`) privileges to run the installation script.

## Installation

Install `scheme` to `/usr/local/bin/scheme`:

```bash
sudo ./INSTALL
```

You can also run `./scheme.sh` directly without installing.

## Quick Start

Change the colorscheme:

```bash
scheme zenburn
```

Change the background (`--light` or `--dark`):

```bash
scheme --dark
scheme --light
```

Change both at once (in either order):

```bash
scheme zenburn --dark
```

## Components

- `scheme.sh` — Main script that parses arguments and updates existing `colorscheme` and `set background=` lines in `~/.config/nvim/init.vim` in place. Edit `CONFIG_PATH` and `INIT_FILE` at the top of the script to target a different path.
- `INSTALL` — Installs `scheme.sh` to `/usr/local/bin/scheme`, backing up any existing installation to `/usr/local/bin/scheme.bak`.

See `USAGE.md` for full command reference, behaviour details, and troubleshooting.
