## How It Looks

<img width="1440" height="748" alt="Screenshot 2025-08-25 at 15 46 36" src="https://github.com/user-attachments/assets/124f493e-eb69-4ac1-9d1e-3c2ca99de43e" />

<img width="1440" height="900" alt="Screenshot 2025-08-25 at 15 46 57" src="https://github.com/user-attachments/assets/5d7d9c8e-857f-4576-b27a-2070fdbc4762" />

## Official Repository

[https://github.com/dandavison/delta](https://github.com/dandavison/delta)

## Requirements

Everything required for delta is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

Reading raw `git diff` output can be overwhelming—plain text, no clear separation, and hard to follow changes in big files. **delta** improves this by adding syntax highlighting, line numbers, side-by-side views, and color themes that make diffs much easier to scan. It’s a small addition that makes a huge difference when reviewing changes in the terminal.

## Setup

Before configuring delta, I recommend copying the `.zshrc` file from my dotfiles. After that, copy my `.gitconfig`, which already contains the delta configuration.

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