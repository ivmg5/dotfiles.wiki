## How It Looks

<img width="1440" height="900" alt="LazyGit preview 1" title="LazyGit preview 1" src="https://github.com/user-attachments/assets/37a2d35d-ddc0-43f1-b69f-7fd9465a6b2a" />

## Official Repository

[https://github.com/jesseduffield/lazygit](https://github.com/jesseduffield/lazygit)

## Requirements

Everything required for LazyGit is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

Working with Git from the terminal is powerful, but it can also be repetitive and error-prone. Remembering long commands, jumping between branches, staging files, and resolving conflicts often feels like more effort than it should. LazyGit makes all of that smoother.

It gives me a clean TUI (terminal user interface) where I can stage, commit, push, pull, and browse logs with just a few keystrokes. Switching branches or resolving conflicts feels much less painful because everything is visual and immediate. It’s lightweight, fast, and doesn’t try to replace Git. It just makes it easier and more enjoyable to use.

## Setup

Two files are directly related to LazyGit:

* `~/Library/Application Support/lazygit/config.yml` → Defines LazyGit’s configuration and UI preferences.
* `~/.zshrc` → Defines the `lg` wrapper using LazyGit's official `LAZYGIT_NEW_DIR_FILE` integration.

Run `lg` instead of `lazygit`. If LazyGit selects another repository directory, the wrapper reads that path after exit, changes the parent shell into it, and removes the handoff file. This works because a function can change the current shell while a child process cannot.

## Usage

Use `lg` to launch the configured wrapper. Press `x` inside LazyGit to open context-sensitive commands and `?` to see keybindings for the current panel.

To explore every keybinding, including commands, navigation shortcuts, and context-sensitive actions, consult the official documentation here:

[https://github.com/jesseduffield/lazygit/blob/master/docs/keybindings/Keybindings\_en.md](https://github.com/jesseduffield/lazygit/blob/master/docs/keybindings/Keybindings_en.md)

This file offers the full breakdown of every keybinding organized by context, from global actions and panel navigation to commit management and interactive rebasing.
