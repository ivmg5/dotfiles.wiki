## Official Repository

[https://github.com/dandavison/delta](https://github.com/dandavison/delta)

## Requirements

Everything required for delta is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

Reading raw `git diff` output can be overwhelming—plain text, no clear separation, and hard to follow changes in big files. **delta** improves this by adding syntax highlighting, line numbers, side-by-side views, and color themes that make diffs much easier to scan. It’s a small addition that makes a huge difference when reviewing changes in the terminal.

## Setup

Copy `.gitconfig`, which already contains the Delta configuration.

One thing to note: my `.gitconfig` intentionally leaves out user identity. You’ll need to add it yourself in a local config file:

```
# ~/.gitconfig.local
[user]
  name = <name>
  email = <email>
```

This way, your global identity stays separate from the shared config in the dotfiles.

It’s also worth checking LazyGit’s wiki, since it has integration to use delta for diffs inside LazyGit.

## Usage

There are no keymaps or extra commands to remember. Once installed and configured, delta automatically takes over when you run commands like:

```bash
git diff
git show
```

You’ll just see cleaner, more readable output. No extra effort required.
