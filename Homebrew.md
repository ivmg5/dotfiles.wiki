## How It Looks

<img width="1440" height="900" alt="Homebrew terminal preview" title="Homebrew terminal preview" src="https://raw.githubusercontent.com/wiki/ivmg5/dotfiles/images/homebrew.png" />

## Official Repository

[https://github.com/Homebrew/brew](https://github.com/Homebrew/brew)

## Requirements

Install Homebrew using the command published at [brew.sh](https://brew.sh). This setup targets Apple Silicon and expects Homebrew under `/opt/homebrew`.

## Why I Use It

Homebrew is the base layer of this setup. One readable file records the command-line tools, applications, fonts, taps, and Mac App Store packages I want on a machine.

## Setup

Copy `.config/managers/Brewfile` from the repository, then install everything it declares:

```zsh
brew bundle install --file="$HOME/.config/managers/Brewfile"
```

The file includes Windows App, Codex, WezTerm, the language managers, and the GPG tools used elsewhere in this wiki. Cisco Packet Tracer has no Homebrew cask, so it still needs to be downloaded and installed manually from Cisco.

## Usage

```zsh
brew bundle check --file="$HOME/.config/managers/Brewfile"
brew bundle cleanup --file="$HOME/.config/managers/Brewfile" --dry-run
brew update
brew upgrade
```

Run cleanup with `--dry-run` first. It shows what Homebrew considers extra without removing anything.
