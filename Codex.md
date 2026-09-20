## How It Looks

<img width="1440" height="900" alt="Codex CLI terminal preview" title="Codex CLI terminal preview" src="https://raw.githubusercontent.com/wiki/ivmg5/dotfiles/images/codex.png" />

## Official Repository

[https://github.com/openai/codex](https://github.com/openai/codex)

Official documentation: [Codex CLI](https://learn.chatgpt.com/docs/codex/cli), [configuration](https://learn.chatgpt.com/docs/config-file/config-basic), and [authentication](https://learn.chatgpt.com/docs/auth).

## Requirements

The Brewfile installs the official Codex cask. Authentication requires a ChatGPT account or an API key, depending on the chosen sign-in method.

## Why I Use It

Codex lets me inspect, explain, edit, and verify a codebase without leaving the terminal. It is especially useful for repository-wide work where the answer depends on files, commands, and tests rather than a single snippet.

## Setup

```zsh
brew install --cask codex
codex
```

Complete the sign-in flow on first launch. This repository intentionally does not include `~/.codex`: `auth.json` can contain credentials, while configuration and history can expose local paths and private work. Create `~/.codex/config.toml` locally only when you need personal defaults.

## Usage

Start `codex` inside the repository you want it to work on. Useful interactive commands include `/init`, `/status`, `/permissions`, `/model`, and `/review`. `codex resume` returns to an earlier session, while `codex exec "<task>"` runs a non-interactive task suitable for scripts.

Always review changes and test results before committing them, especially when the task can execute commands or modify many files.
