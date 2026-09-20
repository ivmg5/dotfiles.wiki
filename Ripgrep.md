## How It Looks

<img width="1440" height="900" alt="Ripgrep terminal preview" title="Ripgrep terminal preview" src="https://raw.githubusercontent.com/wiki/ivmg5/dotfiles/images/ripgrep.png" />

## Official Repository

[https://github.com/BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep)

## Requirements

Ripgrep is installed through the Brewfile.

## Why I Use It

Ripgrep is my default recursive text search: fast, Git-aware, Unicode-friendly, and predictable. It also powers the `fzfr` shell command and live text search inside Neovim.

## Setup

Ripgrep needs no standalone config in this repository. Copy the shared `.zshrc` for the `fzfr` integration and `.config/nvim` for editor searches.

## Usage

```zsh
rg <pattern>
rg -i <pattern>
rg --hidden --glob '!.git' <pattern>
rg -l <pattern>
fzfr
```

Ripgrep respects `.gitignore` by default. Add `--no-ignore` only when ignored files genuinely belong in the search.
