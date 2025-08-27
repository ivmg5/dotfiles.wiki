## How It Looks

<img width="1440" height="900" alt="Screenshot 2025-08-27 at 10 23 20" src="https://github.com/user-attachments/assets/c5225466-0f79-4cf2-9a5f-3a9e1e4925ce" />

## Official Repository

[https://github.com/sharkdp/bat](https://github.com/sharkdp/bat)

## Requirements

Everything required for bat is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

`cat` is simple and works, but it doesn’t provide much beyond showing raw text. **bat** takes it to the next level with syntax highlighting, line numbers, paging, and theming support. This makes reading files—especially code—much easier and more pleasant. It basically feels like `cat`, but with superpowers.

## Setup

I recommend copying the `.zshrc` from my dotfiles first.

The folder related to bat in my dotfiles is:

```
~/.config/bat
```

Inside it you’ll find:

* `config` → Configures the theme (`Catppuccin Mocha`) and disables paging.
* `themes/` → A subfolder containing four custom theme files (`.tmTheme`), including Catppuccin Mocha. These themes define the look and colors for highlighted output.

With those files in place, bat automatically applies the chosen theme and style.

## Usage

Some basic commands to get started:

```bash
bat <filename>        # Show a single file
bat <path>/*.rs       # Show multiple files at once
bat -A <file>         # Show and highlight non-printable characters
```