## How It Looks

<img width="1440" height="900" alt="Screenshot 2025-08-27 at 11 10 03" src="https://github.com/user-attachments/assets/594ba16b-243d-46a7-b8f7-717ac13b59f5" />

## Official Repository

[https://github.com/eth-p/bat-extras](https://github.com/eth-p/bat-extras)

## Requirements

Everything required for batgrep is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

`grep` works fine, but its output is plain and often hard to parse. Even **ripgrep**—though much faster—still gives raw text results. **batgrep** combines searching with the nice syntax highlighting and formatting of `bat`, so matches are colorful, contextual, and easier to read. It’s basically `grep` (or `ripgrep`) but with much friendlier output.

## Setup

I recommend copying the `.zshrc` from my dotfiles first. That’s where I define the alias:

```bash
alias batgrep='batgrep --smart-case --context=4 --color --paging=never --no-ignore --hidden --fixed-strings'
```

This alias ensures consistent behavior: case-insensitive search by default, 4 lines of context, always in color, with hidden files included.

Other than this alias, there are no configuration files needed for batgrep.

## Usage

Rather than duplicating all the commands here, I recommend checking the official documentation for details and examples:

👉 [https://github.com/eth-p/bat-extras/blob/master/doc/batgrep.md](https://github.com/eth-p/bat-extras/blob/master/doc/batgrep.md)