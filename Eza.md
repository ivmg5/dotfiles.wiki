## How It Looks

<img width="400" height="471" alt="Screenshot 2025-08-27 at 11 14 40" src="https://github.com/user-attachments/assets/46ace64d-ab15-4ca4-af6f-89f20e5c6534" />

## Official Repository

[https://github.com/eza-community/eza](https://github.com/eza-community/eza)

## Requirements

Everything required for eza is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

`ls` is minimal, but also pretty outdated: no colors by default, no icons, and not very flexible when it comes to displaying extra info. **eza** is a modern replacement that adds:

* **Colors and icons** to quickly distinguish file types.
* **Tree view support** for visualizing directory structures.
* **Better sorting and filtering options**.
* **More readable output**, with optional extras like file sizes, metadata, and permissions.

It makes browsing files in the terminal much more intuitive and pleasant compared to the classic `ls`.

## Setup

I recommend copying the `.zshrc` from my dotfiles first. That’s where I define the alias:

```bash
alias eza='eza -T -L=10 -F --colour=always --colour-scale=all --color-scale-mode=fixed --icons=always --all -l --no-permissions --no-user --no-time --no-filesize'
```

This alias ensures consistent output: tree view up to 10 levels deep, always colored, with icons, all files visible, and a clean format without clutter.

Other than this alias, there are no configuration files needed for eza.

## Usage

Normally, you just run:

```bash
eza
```

The alias already applies all the flags for a polished output.

If you want to explore further, you can check the official repo for all available options and extra features.