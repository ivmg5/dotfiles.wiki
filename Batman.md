## How It Looks

<img width="1440" height="900" alt="Batman colorized manual preview" title="Batman colorized manual preview" src="https://raw.githubusercontent.com/wiki/ivmg5/dotfiles/images/batman.png" />

## Official Repository

[https://github.com/eth-p/bat-extras](https://github.com/eth-p/bat-extras)

## Requirements

The Brewfile installs both `bat` and `bat-extras`, which provides `batman`.

## Why I Use It

Batman renders manual pages through bat, so headings, flags, and examples are easier to scan while preserving the familiar `man` workflow.

## Setup

The shared `.zshrc` evaluates `batman --export-env`, making regular `man` calls use the same colorized renderer. The Bat page documents the theme and pager settings it inherits.

## Usage

```zsh
batman <command>
man <command>
```

Use `MANPAGER=less man <command>` temporarily if a manual page behaves better in the traditional pager.
