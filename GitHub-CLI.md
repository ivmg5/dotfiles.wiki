## How It Looks

<img width="1440" height="900" alt="GitHub CLI terminal preview" title="GitHub CLI terminal preview" src="https://raw.githubusercontent.com/wiki/ivmg5/dotfiles/images/github-cli.png" />

## Official Repository

[https://github.com/cli/cli](https://github.com/cli/cli)

## Requirements

GitHub CLI is installed through the Brewfile. It needs a GitHub account for authenticated operations.

## Why I Use It

GitHub CLI keeps common repository work close to Git: authentication, pull requests, issues, releases, workflow runs, and API calls are all available without switching context to a browser.

## Setup

Copy `.config/gh/config.yml`, then authenticate on the target machine:

```zsh
gh auth login
gh auth status
```

Only the preference file is tracked. `.config/gh/hosts.yml` contains authentication data and is deliberately ignored. The shared `.zshrc` generates completions at startup.

## Usage

```zsh
gh repo view --web
gh pr status
gh pr create
gh issue list
gh run list
gh api <endpoint>
```
