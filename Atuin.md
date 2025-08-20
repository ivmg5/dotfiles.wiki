# Atuin

## How It Looks

<img width="1440" height="900" alt="Screenshot 2025-08-20 at 14 44 57" src="https://github.com/user-attachments/assets/07e67c43-c0a0-49e1-8802-9a60df0cb449" />
<img width="1440" height="900" alt="Screenshot 2025-08-20 at 14 50 03" src="https://github.com/user-attachments/assets/1cf4bf9f-2bd8-4225-b585-5fd0e6b8390e" />

## Official Repository

[https://github.com/atuinsh/atuin](https://github.com/atuinsh/atuin)

## Requirements

Everything required for Atuin is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

I used to rely on plain `.zsh_history`, and finding an old command felt like digging through a text file. At some point I tried `zsh-history-substring-search`: you type a few letters and use the arrow key to jump to the last match. It works, but there’s no interface and you don’t get much context.

Then I switched to Atuin. It saves every command in a SQLite database with details like when and where I ran it and whether it worked. The search UI looks clean and makes it easy to spot the right command without scrolling forever. The real win is that if I log in on another machine, my history comes with me. And when I’m curious, I can even open the Inspector or check stats about how I use my shell.

This makes Atuin a great fit if you spend a lot of time in the terminal, jump between machines, or just want a nicer way to recall what you’ve done. For me, it simply turns shell history from a hassle into a tool I actually enjoy using.

## Setup

Before setting up Atuin, I recommend copying the entire `.zshrc` from my dotfiles. In that file I include the commands that disable the default `zsh_history`, leaving Atuin as the only source of command history.

In my dotfiles, Atuin is already configured and themed:

* Config file: `~/.config/atuin/config.toml`
* Themes:

  * `~/.config/atuin/themes/catppuccin-mocha-blue.toml`
  * `~/.config/atuin/themes/catppuccin-mocha-yellow.toml`

The `config.toml` sets up things like ignoring failed commands, pressing Enter to accept, enabling sync, and defining the default theme. The themes are integrated with **Catppuccin Mocha**.

## Usage

**Commands:**

* `atuin register -u <YOUR_USERNAME> -e <YOUR EMAIL>`: Register
* `atuin key`: Get your API key
* `atuin sync`: Sync history
* `atuin sync -f`: Force sync
* `atuin login -u <USERNAME>`: Log in
* `atuin import zsh`: Import classic Zsh history
* `atuin dotfiles alias set NAME 'COMMAND'`: Create an alias
* `atuin dotfiles alias delete NAME`: Delete an alias
* `atuin dotfiles alias list`: List aliases
* `atuin dotfiles var set NAME 'value'`: Create a variable
* `atuin dotfiles var delete NAME`: Delete a variable
* `atuin dotfiles var list`: List variables
* `atuin doctor`: Run diagnostics
* `atuin info`: Show Atuin’s file locations
* `atuin history list`: List full history
* `atuin history prune`: Permanently delete entries matching `history_filter`
* `atuin search`: Search your history with powerful filters
* `atuin stats`: Show a statistical summary of your commands
* `atuin account delete`: Delete account
* `atuin logout`: Log out

**Keybindings:**

* ↑ → Replaces traditional history search
* `Ctrl + R` → Enhanced reverse search with context filters

  * Type search term
  * `Enter` → Execute selected command
  * `Tab` → Insert command into line without executing

**Inside Atuin:**

* `Ctrl + R` repeatedly → Cycle through search contexts (all hosts, this machine, this directory, this session)
* `Ctrl + S` → Switch search mode
* `Option + 1` … `Option + 9` → Select item by number
* `Ctrl + C`, `Ctrl + D`, `Esc` → Cancel and exit
* `Ctrl + Y` → Copy item to clipboard
* `Ctrl + ← / Option + B` → Move one word back
* `Ctrl + → / Option + F` → Move one word forward
* `Ctrl + W / Ctrl + U` → Delete word / full line
* `Ctrl + O` → Open inspector

**Inside the Inspector:**

* `Esc` → Exit to shell
* `Ctrl + O` → Return to search
* `Ctrl + D` → Delete item from history