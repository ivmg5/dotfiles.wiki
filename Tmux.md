## How It Looks

<img width="1440" height="900" alt="Tmux preview 1" title="Tmux preview 1" src="https://github.com/user-attachments/assets/06d33891-f0e4-42b4-a83a-4df14a5d659d" />
<img width="1440" height="900" alt="Tmux preview 2" title="Tmux preview 2" src="https://github.com/user-attachments/assets/5aaa25a3-adf5-4ad4-a4f9-4d5cc52e73b1" />
<img width="1440" height="900" alt="Tmux preview 3" title="Tmux preview 3" src="https://github.com/user-attachments/assets/86c15e9e-ebae-4faf-b688-7abb3f5b6e3e" />
<img width="1440" height="900" alt="Tmux preview 4" title="Tmux preview 4" src="https://github.com/user-attachments/assets/625b7056-a48d-41e1-8879-b93c4b04fcaa" />
<img width="1440" height="900" alt="Tmux preview 5" title="Tmux preview 5" src="https://github.com/user-attachments/assets/6e93774d-8e3b-4a01-8819-269771626610" />


## Official Repository

[https://github.com/tmux/tmux](https://github.com/tmux/tmux)

## Requirements

Everything required for Tmux is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

WezTerm’s native pane management works, but it quickly gets clunky once you’re juggling multiple layouts. Tmux gives me consistent, reliable control: panes, windows, and sessions that I can move between fluidly and restore automatically.

With plugins like tmux-resurrect, tmux-continuum, and tmux-yank, I get persistence, automation, and clipboard integration out of the box. Add the Catppuccin theme on top, and I have a clean, functional environment that makes multitasking in the terminal much easier.

## Setup

In my dotfiles, Tmux is already configured with Catppuccin and a set of plugins:

* Main config file: `~/.tmux.conf`
* Catppuccin theme: `~/.config/tmux/plugins/catppuccin/tmux/`

  * `catppuccin.tmux`: loads the theme and options
  * `catppuccin_options_tmux.conf`: default Catppuccin options
  * `catppuccin_tmux.conf`: integrates theme with status line, panes, windows, and menus

Plugins included (handled via `tpm`):

* `tmux-resurrect` and `tmux-continuum` → automatic session restore
* `tmux-yank`, `tmux-open` → copy/paste and quick URL opening
* `tmux-pain-control`, `tmux-sessionist` → easier pane and session management
* `tmux-logging` → real-time pane logging
* `joshmedeski/tmux-nerd-font-window-name` → prettier window names

## Usage

**Commands**

* `tmux new-session` → create a new session
* `tmux new-session -s 0` → create a session named `0`
* `tmux new-session -s mysession` → create a new session with a specific name
* `tmux list-keys` → list all key bindings
* `tmux list-keys -Tprefix -N` → list combinations from the prefix table
* `tmux attach` → reattach to a session
* `tmux attach -t mysession` → attach to a specific session
* `tmux ls` → list active sessions
* `tmux kill-session -a` → kill every session except the current one
* `tmux kill-server` → completely kill tmux
* `tmux show -s` → show server options
* `tmux show -g` → show global session options
* `tmux show -wg` → show global window options
* `tmux show -g status` → view a specific option

**Keyblindings**

* `Ctrl + b` → Prefix key
* `Ctrl + o` → Rotate panes clockwise

**Default Prefix**

The default prefix key is **Ctrl + b**. After pressing it:

* `?` → Show key help

  * Navigate with arrow keys (↑ ↓ Ctrl+↑ Ctrl+↓)
  * Quit with `q`
* `c` → Create a new window (next available index, becomes active)
* `:` → Command prompt

  * Appears in place of the status line, at the bottom
  * You can type any tmux command here, same as from the terminal
* `d` → Detach (leave tmux but keep everything running)
* `%` → Split current pane horizontally (left/right)
* `"` → Split current pane vertically (top/bottom)
* `0–9` → Switch to window by index
* `n` → Next window
* `p` → Previous window
* `l` → Last window used
* `'` (single quote) → Prompt for window index to switch directly
* `↑ ↓ ← →` → Move to adjacent pane in that direction
* `q` → Show pane numbers briefly; press a number to jump (e.g. `q 1`)
* `o` → Switch to next pane in numeric order
* `s` → Tree mode: show only sessions (select current one)
* `w` → Tree mode: show sessions and expand to see windows
* `D` → Enter client mode
* `&` → Kill the current window (asks for confirmation)
* `x` → Kill only the active pane (asks for confirmation)
* `$` → Rename the current session
* `,` → Rename the current window
* `m` → Mark or unmark the current pane
* `M` → Clear all marked panes
* `{` → Swap with the pane above
* `}` → Swap with the pane below
* `Ctrl + z` → Suspend the tmux client
* `!` → Break the current pane out of the window
* `#` → List all paste buffers
* `;` → Move to the previously active pane
* `( / )` → Switch session: ( → previous session, ) → next session
* `t` → Show the time
* `~` → Show previous messages from tmux
* `.` → Prompt for a new index to move the current window
* `Ctrl + ←/→/↑/↓` → Resize pane (small steps)
* `Option + ←/→/↑/↓` → Resize pane (large steps)
* `z` → Zoom/unzoom the active pane to fill the window
* `Space` → Cycle through layouts
* `Option + 1` → even-horizontal: panes split horizontally, equal size
* `Option + 2` → even-vertical: panes split vertically, equal size
* `Option + 3` → main-horizontal: large main pane on top, others below
* `Option + 4` → main-vertical: large main pane on left, others on right
* `Option + 5` → tiled: grid layout
* `[` → Enter copy mode
* `]` → Paste the last copied text
* `=` → Enter buffer mode
* `f` → Prompt for text search
* `Ctrl + s` → Save current state with tmux-resurrect
* `Ctrl + r` → Restore the last saved state with tmux-resurrect
* `y` → Copy the current line to clipboard
* `Y` → Copy the current pane’s working directory
* `h j k l` → Move to left / down / up / right pane
* `H J K L` → Resize current pane 5 cells left / down / up / right
* `|` → Split current pane vertically (left/right)
* `-` → Split current pane horizontally (top/bottom)
* `\` → Split full width into two (left/right)
* `_` → Split full height into two (top/bottom)
* `<` → Move the current window one position to the left
* `>` → Move the current window one position to the right
* `g` → Prompt to switch to an existing session (with partial autocomplete)
* `S` → Switch to the last active session
* `C` → Create a new session (asks for name)
* `X` → Kill the current session without disconnecting tmux (improved over default kill-session)
* `@` → Promote the current pane to a new session
* `Ctrl + @` → Promote the current window to a new session
* **Join marked panes to the current session:**

  * Mark a pane with prefix + `m`. Then:

    * `t h o t -` → join horizontally
    * `t v o t |` or `t v o t %` → join vertically
    * `t f o t @` → join fullscreen
* `P` → Start or stop live logging of the pane (e.g. `tmux-<session>-<window>-<pane>-<timestamp>.log`)
* `Option + p` → Save everything visible as a textual screenshot (e.g. `tmux-screen-capture-...`)
* `Option + P` → Save ALL history since pane creation (e.g. `tmux-history-...`)
* `Option + c` → Clear everything that has passed through the pane

**Command Prompt**

* `:kill-session` → Kill the current session (all windows and panes)
* `:detach-client -a` → Detach all clients except the current one
* `:setb -b buffer0 -n mybuffer` → Rename buffer
* `:setb -b foo bar` → Create buffer with content
* `:loadb -b buffername ~/file.txt` → Load buffer from file
* `:saveb -b buffer0 ~/output.txt` → Save buffer to file
* `:set -g mouse on` → Enable mouse

  * Left click on pane → Makes it active
  * Left click on window name → Switch to that window
  * Drag pane border → Resize pane
  * Select text → Copies text when mouse is released
  * Right click on a pane → Context menu with actions
  * Right click on window/session name → Context menu for that window/session
* `:source ~/.tmux.conf` → Reload configuration manually

**Tree Mode**

Top: tree of sessions, windows, panes.
Bottom: preview of the selected item.

* `Enter` → Switch to selected item (pane, window, or session)
* `↑ ↓` → Move between items
* `→` → Expand item (session → windows → panes)
* `←` → Collapse item
* `x` → Kill selected item
* `X` → Kill all tagged items
* `t` → Tag or untag an item
* `T` → Remove all tags
* `Ctrl + t` → Tag all
* `:` → Run command on tagged item(s)
* `< >` → Scroll preview
* `Ctrl + S` → Search by name
* `n` → Repeat last search
* `O` → Change sort order
* `r` → Reverse sort order
* `v` → Toggle preview visibility
* `q` → Quit tree mode
* `0–9` and `Option + a … z` → Direct item shortcuts

**Client Mode**

Top: list of clients with name, session, terminal size, last use date.
Bottom: preview of the status line.

* `Enter` or `d` → Disconnect selected client
* `D` → Disconnect all tagged clients
* `x` → Disconnect and kill the client’s shell
* `X` → Same as `x` but for all tagged clients

**Copy Mode**

* `Space` → Start selection
* `Enter` → Copy and exit
* `q` → Quit without copying
* `0 / $` → Jump to beginning / end of line
* `? / /` → Search backward / forward
* `Option + f / Option + b` → Page navigation
* `h j k l` → Move across lines and columns
* `n / N` → Repeat search forward / backward
* `v` → Block selection
* `o` → Open in browser
* `Ctrl + o` → Open in editor
* `S` → Search in Google

**Buffer Mode**

* `Enter / p` → Paste selected buffer
* `P` → Paste all tagged buffers
* `d` → Delete selected buffer
* `D` → Delete tagged buffers
