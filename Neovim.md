## How It Looks

<img width="1440" height="900" alt="Neovim dashboard preview" title="Neovim dashboard preview" src="https://raw.githubusercontent.com/wiki/ivmg5/dotfiles/images/neovim.png" />

## Official Repository

[https://github.com/neovim/neovim](https://github.com/neovim/neovim)

## Requirements

Neovim and its command-line dependencies are installed through the Brewfile. Its Node, Python, Ruby, and Lua providers come from the package lists documented on their respective wiki pages.

## Why I Use It

Neovim is the center of this setup: editor, language client, debugger, test runner, database browser, terminal, and project navigator. The configuration stays split into small Lua modules so every behavior has an obvious home.

## Setup

Copy `.config/nvim`, including `lazy-lock.json`, and create the persistent undo directory expected by the options:

```zsh
mkdir -p "$HOME/.undodir"
nvim
```

The first launch bootstraps lazy.nvim and installs the locked plugin set. Before using every provider, finish the NVM, Pyenv, Rbenv, and LuaRocks setup described in this wiki. The dedicated pyenv environment must be named `nvim`.

## Usage

Space is the leader key. Press it and which-key shows the available groups, including:

- `Space s` — search files, text, buffers, and recent files
- `Space e` — file explorer
- `Space b` — buffers
- `Space n` — code navigation
- `Space l` — code actions
- `Space d` — debugging
- `Space r` — tests
- `Space t` — terminal
- `Space u` — undo history
- `Space w` — windows

The exact mappings live in `.config/nvim/lua/core/keymaps.lua`; that file is the source of truth when a binding changes.
