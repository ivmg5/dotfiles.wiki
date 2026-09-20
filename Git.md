## How It Looks

<img width="1440" height="900" alt="Git terminal preview" title="Git terminal preview" src="https://raw.githubusercontent.com/wiki/ivmg5/dotfiles/images/git.png" />

## Official Repository

[https://github.com/git/git](https://github.com/git/git)

## Requirements

Git and Git Delta are installed through the Brewfile. The GPG page covers optional commit signing.

## Why I Use It

Git is the history behind every project and every dotfile here. My shared configuration keeps branch naming, merge conflicts, and diff rendering consistent while leaving personal identity outside the repository.

## Setup

Copy `.gitconfig`. Then create `~/.gitconfig.local` with machine-specific identity:

```gitconfig
[user]
  name = Your Name
  email = you@example.com
```

The tracked file includes that local file and configures Delta as the pager. Add signing settings locally after completing the GPG setup.

## Usage

```zsh
git status
git add -p
git commit
git log --oneline --graph --decorate
git diff
```

The default branch is `main`, and merge conflicts use the `zdiff3` style for additional context.
