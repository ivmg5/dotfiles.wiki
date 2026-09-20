## Official Repository

[https://github.com/junegunn/fzf](https://github.com/junegunn/fzf)

## Requirements

Everything required for fzf is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

My first encounter with fuzzy finding was through **Telescope** in Neovim. With it, I could quickly search across files or even inside their content. That experience showed me how powerful it is to have instant, interactive search.

Later I discovered **fzf**, and realized I could bring that same power to my entire shell. With a few tweaks, it went beyond simple file finding—I built two commands that I use daily:

* **`fzff`** → A file finder with live previews. It lets me jump into any file or folder instantly, opening code in Neovim or documents with the right app.
* **`fzfr`** → A ripgrep-powered searcher. It shows every text match across the project with context, color highlighting, and previews, so I can open the exact line in Neovim in one keystroke.

On top of that, fzf integrates seamlessly with **command autocompletion**. Instead of relying on the default shell completion, I can preview directories, filter processes, pick SSH hosts, and even inspect environment variables. All with the same fuzzy UI. This flexibility makes fzf feel less like a plugin and more like a universal search layer for my terminal.

## Setup

All configuration, custom commands, and keybindings for fzf live in the shared `.zshrc`. No additional file is required.

## Usage

**Inside the Finder**

* `↓` → Move down in the list
* `↑` → Move up in the list
* `ENTER` → Select the current item
* `CTRL-C` → Cancel without selecting
* `CTRL-A` → Jump to the beginning
* `CTRL-E` → Jump to the end
* `CTRL-W` → Delete previous word
* `CTRL-U` → Delete everything before the cursor
* `CTRL-Y` → Paste the last deleted text

**Command Autocompletion**

* `cd **<TAB>` → Navigate directories with previews
* `rmdir **<TAB>` / `pushd <TAB>` → Same as `cd`, but for directory management
* `kill **<TAB>` → Fuzzy-search processes by name or PID
* `ssh **<TAB>` / `telnet <TAB>` → Pick a host with live DNS info
* `export **<TAB>` / `unset <TAB>` → Browse environment variables and inspect values
* `unalias **<TAB>` → List and remove aliases
* `Default fallback` → If no special case applies, it uses a generic fuzzy preview

**Custom Commands**

* **`fzff`** → File finder with preview.

  * Lists files and folders
  * Previews code with syntax highlighting, or directories as a tree
  * Smart open: launches files in Neovim or system apps depending on type

* **`fzfr`** → Ripgrep + fzf integration.

  * Searches text across the project
  * Shows file, line, and highlighted match
  * Preview opens with **bat**, highlighting the current line
  * Enter jumps straight into Neovim at the right line
