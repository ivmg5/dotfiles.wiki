## How It Looks

<img width="1440" height="900" alt="Screenshot 2025-08-21 at 17 16 59" src="https://github.com/user-attachments/assets/37a2d35d-ddc0-43f1-b69f-7fd9465a6b2a" />

## Official Repository

[https://github.com/jesseduffield/lazygit](https://github.com/jesseduffield/lazygit)

## Requirements

Everything required for LazyGit is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

Working with Git from the terminal is powerful, but it can also be repetitive and error-prone. Remembering long commands, jumping between branches, staging files, and resolving conflicts often feels like more effort than it should. LazyGit makes all of that smoother.

It gives me a clean TUI (terminal user interface) where I can stage, commit, push, pull, and browse logs with just a few keystrokes. Switching branches or resolving conflicts feels much less painful because everything is visual and immediate. It’s lightweight, fast, and doesn’t try to replace Git. It just makes it easier and more enjoyable to use.

## Setup

Before setting up LazyGit, I recommend copying the entire `.zshrc` from my dotfiles. That ensures there are no conflicts and everything works as expected.

In my dotfiles, only one file is directly related to LazyGit:

* `~/Library/Application Support/lazygit/config.yml` → Defines LazyGit’s configuration and UI preferences.

## Usage

To explore all keybindings for LazyGit including commands, navigation shortcuts, and context-sensitive actions, you can consult the official documentation here:

[https://github.com/jesseduffield/lazygit/blob/master/docs/keybindings/Keybindings\_en.md](https://github.com/jesseduffield/lazygit/blob/master/docs/keybindings/Keybindings_en.md)

This file offers the full breakdown of every keybinding organized by context, from global actions and panel navigation to commit management and interactive rebasing.