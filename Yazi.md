## How It Looks

<img width="1440" height="900" alt="Screenshot 2025-08-22 at 11 54 35" src="https://github.com/user-attachments/assets/6e87ea53-f18e-4913-9ea9-35dd0d04b9c0" />
<img width="1440" height="900" alt="Screenshot 2025-08-22 at 11 58 18" src="https://github.com/user-attachments/assets/ef1bcc3f-b1e1-4761-93d7-f0853e5e65fe" />
<img width="1440" height="900" alt="Screenshot 2025-08-22 at 12 40 45" src="https://github.com/user-attachments/assets/1e72e151-c1e5-404d-8e3b-8f057b409430" />
<img width="1440" height="900" alt="Screenshot 2025-08-22 at 14 00 59" src="https://github.com/user-attachments/assets/fbfea723-ebfc-470b-9602-c6fd7f67f588" />

## Official Repository

[https://github.com/sxyazi/yazi](https://github.com/sxyazi/yazi)

## Requirements

Everything required for Yazi is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

For me, Yazi is basically like having **Finder inside the terminal**, but faster, lighter, and more beautiful. The interface feels fluid, navigation is instant, and the Catppuccin Mocha theme keeps it consistent with the rest of my setup.

What makes Yazi stand out is its flexibility. I can browse, preview, search, and manage files without ever leaving the terminal. It even supports tabs, plugins, and a task manager, which turns it into a complete file manager.

In short, it replaces the need to switch back to a GUI file browser. It’s more agile, efficient, and looks way better.

## Setup

Before setting up Yazi, I recommend copying my entire `.zshrc` from the dotfiles.
That file defines a function so that when you exit Yazi from a directory, your shell automatically moves to that directory making the transition seamless.

In my dotfiles, Yazi is already configured with multiple files:

* **Core configs:**

  * `yazi/yazi.toml` → Manager ratios, sorting, preview width, input options, and git fetchers.
  * `yazi/theme.toml` → Theme definition (Catppuccin Mocha).
  * `yazi/flavors/catppuccin-mocha.yazi/flavor.toml` → Full Catppuccin Mocha color scheme.

* **Plugins and setup (via `init.lua`):**

  * `full-border` → Rounded borders for a polished look.
  * `git` → Git status integration.
  * `yatline` + `yatline-catppuccin` → A status line styled with Catppuccin.

* **Custom plugins I wrote:**

  * `confirm-quit` → Asks for confirmation before quitting if multiple tabs are open.
  * `folder-rules` → Sorting rules depending on directory.
  * `smart-switch` → Quickly switch or create numbered tabs.
  * `smart-tab` → Create a new tab and jump straight into the hovered directory.

* **Extra configs:**

  * `yazi/keymap.toml` → Keymap overrides and custom bindings.
  * `yazi/package.toml` → Plugin dependencies.

With all this in place, installing Yazi and copying my dotfiles gives you a fully themed, plugin-powered setup out of the box.

## Usage

Yazi is keyboard-driven. Here are the keybindings I use:

**Navigation & basics:**

* `yazi` → Enter Yazi
* `q` → Quit Yazi
* `Q` → Quit without changing directory
* `F1` → Open help menu
* `k` / `↑` → Move cursor up
* `j` / `↓` → Move cursor down
* `l` / `→` → Enter directory
* `h` / `←` → Go to parent directory
* `gg` → Jump to start
* `G` → Jump to end

**Search & preview:**

* `z` → Search with fzf
* `Z` → Search with zoxide
* `K` / `J` → Scroll preview up/down (5 lines)

**Selection:**

* `Space` → Toggle single selection
* `v` → Enable selection mode
* `V` → Disable selection mode
* `Ctrl + a` → Select all
* `Ctrl + r` → Invert selection
* `Esc` → Cancel selection

**File operations:**

* `o` / `Enter` → Open file
* `O` / `Shift + Enter` → Open file interactively
* `Tab` → Show file info
* `y` → Yank (copy)
* `x` → Cut
* `p` → Paste
* `P` → Paste overwriting
* `Y` / `X` → Cancel yank
* `d` → Send to trash
* `D` → Delete permanently
* `a` → Create file or folder (`/` at end for folder)
* `r` → Rename
* `.` → Toggle hidden files
* `;` → Run shell command
* `:` → Run blocking command
* `-` → Create absolute symlink
* `_` → Create relative symlink
* `Ctrl + -` → Create hardlink

**Copying paths:**

* `cc` → Copy full file path
* `cd` → Copy directory path
* `cf` → Copy filename
* `cn` → Copy filename without extension

**Searching & filtering:**

* `f` → Filter files

  * `/` → Next result
  * `?` → Previous result
  * `n` → Jump to next match
  * `N` → Jump to previous match
* `s` → Search by filename (fd)
* `S` → Search by content (ripgrep)
* `Ctrl + s` → Cancel search

**Tabs:**

* `t` → New tab in current directory
* `1...9` → Switch to tab N
* `[` / `]` → Previous / next tab
* `{` / `}` → Swap tab
* `Ctrl + c` → Close tab

**Metadata display:**

* `ms` → Show size
* `mp` → Show permissions
* `mb` → Show creation date
* `mm` → Show modification date
* `mo` → Show owner
* `mn` → Hide metadata

**Quick jumps:**

* `gh` → Go to home
* `gc` → Go to `~/.config`
* `gd` → Go to `~/Downloads`
* `g + Space` → Interactive directory selector
* `gf` → Follow symlink

**Other:**

* `w` → Open task manager
* `!` → Suspend Yazi and drop into your shell (in current dir, return with `exit`)

**Sorting (prefix `,`):**

* `m` / `M` → Modified time
* `b` / `B` → Creation time
* `e` / `E` → Extension
* `a` / `A` → Alphabetical
* `n` / `N` → Natural sort
* `s` / `S` → Size
* `r` → Random
