# Starship

## How It Looks

<img width="1440" height="63" alt="Screenshot 2025-08-20 at 15 31 34" src="https://github.com/user-attachments/assets/09c2a2d2-4ae0-4b4c-acd0-b6bd51674de6" />

## Official Repository

[https://github.com/starship/starship](https://github.com/starship/starship)

## Requirements

Everything required for Starship is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

I used to stick with the default shell prompt, which worked fine but was a bit barebones. When you spend a lot of time in the terminal, small details like your prompt can really change how it feels to work.

Starship gives me a fast, minimal, and highly customizable prompt that looks good while showing useful context like the current git branch, battery status, active programming environment, or even which container I’m in.

With my config, I themed it with **Catppuccin Mocha**, keeping everything consistent with the rest of my setup. I can know if I’m in the right directory, which branch I’m on, or whether I’m about to run something in Kubernetes. It turns the prompt into a little dashboard rather than just a dollar sign.

## Setup

Before setting up Starship, I recommend copying the entire .zshrc file from my dotfiles. In that file I include the commands needed to initialize Starship properly in Zsh.

In my dotfiles the only relevant file is:

* Config file: `~/.config/starship.toml`

This file defines the prompt format, modules, and the **Catppuccin Mocha** palette. It handles sections like:

* Git status and branch information
* Programming language versions (Node.js, Python, Rust, Go, etc.)
* Environment and container context (Docker, Kubernetes, Conda, Direnv)
* System details (battery, hostname, OS, jobs)
* Prompt symbols for success/error states

If you copy my dotfiles, Starship will pick up this configuration automatically.

## Usage

There are no keybindings or extra commands to learn. Starship simply renders the prompt according to the configuration. Once installed and configured, it works out of the box every time you open a new shell.
