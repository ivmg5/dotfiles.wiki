## How It Looks

<img width="1440" height="900" alt="NVM, Node.js, and npm terminal preview" title="NVM, Node.js, and npm terminal preview" src="https://raw.githubusercontent.com/wiki/ivmg5/dotfiles/images/nvm.png" />

## Official Repository

[https://github.com/nvm-sh/nvm](https://github.com/nvm-sh/nvm)

## Requirements

NVM is installed with its [official install script](https://github.com/nvm-sh/nvm#installing-and-updating), not with Homebrew. If Homebrew already manages Node, unlink it first with `brew unlink node` so NVM controls the active runtime.

## Why I Use It

NVM keeps Node.js versions isolated and makes project-specific versions predictable through `.nvmrc`. It also lets me keep a stable LTS release as the default without tying Node upgrades to Homebrew.

## Setup

Copy `.config/managers/global-npm.txt` from the repository. The shared `.zshrc` loads NVM, enables its completions, and automatically switches versions when a directory contains `.nvmrc`.

```zsh
nvm install --lts
nvm alias default 'lts/*'
nvm use default
xargs npm install --global < "$HOME/.config/managers/global-npm.txt"
```

If the packages already exist under an older Node version, `nvm reinstall-packages <old-version>` migrates them.

## Usage

```zsh
nvm ls
nvm install --lts
nvm use --lts
node --version
npm --version
```

Add a version such as `lts/*` or `22` to `.nvmrc`; entering that project will activate it automatically.
