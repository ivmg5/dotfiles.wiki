These are my dotfiles. Minimal where it matters, explicit where it counts. If you want control without unnecessary complexity, you might actually like this place.

## Where it works

- Built and tested on macOS with Apple Silicon
- Tuned for a 13" display
- Assumes standard `$HOME` and Homebrew at `/opt/homebrew`
- Other platforms can try their luck, backups strongly recommended

## How to use it safely

Never clone the whole repo into your home directory. That shortcut usually creates more problems than it solves, and none of them are mine.

Use this flow instead:
1. Install Zsh and copy the repository's `.zshrc` before configuring individual tools. It is the shared shell layer used throughout this wiki.
2. Open the wiki section for the tool you want.
3. It lists the exact files or folders you need.
4. Create those paths on your machine and paste in the contents from the repo.
5. Always skim the config before you drop it in. If it is about to rewrite your defaults, that is on you if you did not edit it first.

## How it’s laid out

Everything is written at `$HOME` level. Top level items here map to top level locations in your home directory. Paths are relative to `$HOME` unless stated otherwise.

- Things designed for `~/.config/...` stay in `~/.config`
- Tools that force the `~/Library/Application Support/...` path are marked so you know where to put them
- Standalone configs like `.tmux.conf`, `.wezterm.lua`, or `.gitconfig` sit directly in `$HOME`
- Some configs live inside their own folders under `$HOME`, for example `~/.sdkman/etc/config`, `~/.k9s/config.yaml`, or `~/.colima/default/colima.yaml`
- A `~/bin/` directory exists for scripts that solved edge cases no pre-made tool seemed to cover

## How it’s designed

- Consistent visuals using the Catppuccin palette wherever possible
- Configs that stay minimal and legible instead of bloated
- Defaults that make sense, with comments explaining the reasoning
- Designed to make the terminal pleasant to live in

## Why I made it

I prefer a terminal-first workflow. It is simpler, faster, and does not fill the system with junk I never wanted. If you see it here, it is because I put it here, not because some installer thought I might like it.

## What’s inside

This repository brings together the essentials of a development environment, along with small utilities that modernize traditional defaults. A few GUI applications are included where they make sense in a workflow centered on the terminal. The end result is a setup that feels cohesive, both in how it looks and in how it works.

## How to set it up

1. **Install Homebrew**
   Get Homebrew running first.

2. **Install Homebrew packages**
   Use the `Brewfile` from this repo to install the packages you actually want.

3. **Set up Zsh**
   Make sure Zsh is your login shell, then copy `.zshrc` from the repository. It is intentionally safe to load while the remaining tools are still being installed.

4. **Install manually managed tools**
   Set up the ones that need manual installation: SDKMAN!, NVM, Oh My Zsh, and Rustup. Cisco Packet Tracer also needs its official installer because Homebrew does not provide a cask for it.

5. **Install packages for each manager**
   Each manager (npm, pip, gem, nuget, luarocks, etc.) has its own list of packages. The corresponding wiki sections point you to the file in this repo that defines them.

6. **Configure environments**
   Once the managers are ready, configure your language runtimes. Create controlled environments with sdkman, pyenv, rbenv, nvm, rustup, go, dotnet, or luajit/lua to keep projects encapsulated.

7. **Configure tools**
   Finally, set up the rest. Start with wezterm, neovim, tmux, starship, atuin, fastfetch, yazi, fzf, and colima. Then configure the rest one by one. After each step, run `exec zsh` to reload your shell. This command replaces the current shell process with a new one, so changes apply immediately without opening a new terminal.

## Who should care

This setup is for people who are either starting out with the terminal and want it to feel modern and usable, or for developers who are tired of bloated dotfiles and prefer a lean configuration they can actually read and maintain.

## Things to keep in mind

- This is not an installer, it is a collection of plain files
- Copy, edit, and own them as you see fit
- Always back up your current configs before replacing them
- Nerd Fonts are already included in the Brewfile, so nothing extra to do there
- If you copy `.gitconfig`, set your own `user.name` and `user.email`
- Read the comments
