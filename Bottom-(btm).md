# Bottom (btm)

## How It Looks

<img width="1440" height="900" alt="Screenshot 2025-08-21 at 14 29 29" src="https://github.com/user-attachments/assets/a1d8b2eb-27e5-4fde-a161-862b443d069a" />

## Official Repository

[https://github.com/ClementTsang/bottom](https://github.com/ClementTsang/bottom)

## Requirements

Everything required for **bottom (btm)** is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

I used to rely on the built-in `top` command—solid, reliable, and universally available across Unix-like systems, but its interface feels plain, lacks colors, and doesn’t offer much interactivity.

That’s why I switched to **bottom**: it’s lightweight, cross-platform, and brings a much richer terminal experience, widgets, colors, zoomable charts, and real-time resource views.

## Setup

Before setting up Bottom, I recommend copying the entire `.zshrc` file from my dotfiles.  

In my dotfiles, Bottom involves the following configuration file:

* `Library/Application Support/bottom/bottom.toml`

This file defines the flags and styles I use to customize Bottom.

## Usage

### Commands:

* `btm` — Start Bottom
* `btm -h` — Quick flag overview
* `btm --help` — Detailed information
* `btm --enable_cache_memory` — Explicitly include cache memory usage

### Inside Bottom:

* `?` — Open help menu
* `e` — Expand/collapse current widget
* `q`, `Ctrl+c` — Quit
* `Esc` — Close dialogs/search/widgets
* `Ctrl+r` — Reset interface and clear collected data
* `f` — Freeze/unfreeze updates
* `Ctrl+Up`, `Shift+Up`, `K`, `W` — Select widget above
* `Ctrl+Down`, `Shift+Down`, `J`, `S` — Select widget below
* `Ctrl+Left`, `Shift+Left`, `H`, `A` — Select widget left
* `Ctrl+Right`, `Shift+Right`, `L`, `D` — Select widget right

### Inside a Widget:

* `Up`, `k` — Move up
* `Down`, `j` — Move down
* `Left`, `h` — Move left
* `Right`, `l` — Move right
* `g g` — Go to the first element
* `G` — Go to the last element
* `Ctrl+u` — Scroll up half a page
* `Ctrl+d` — Scroll down half a page

### Basic Mode:

* `Up`, `Down` — Navigate rows
* `H`, `K` — Move across pages (Processes, Disks, Temperature)
* `%` — Toggle memory display between percentage and total (memory section only)

### In CPU, RAM & Network Graphs:

* `+` — Zoom in (narrower time range)
* `-` — Zoom out (wider time range)
* `=` — Reset zoom to default range

### In Disks:

Sort by…

* `d` — Disk name
* `m` — Mount point
* `u` — Used space
* `n` — Free space
* `t` — Total space
* `p` — Percentage used
* `r` — Read per second
* `w` — Write per second

### In Temperature:

Sort by…

* `t` — Temperature
* `s` — Sensor name

### In Processes:

* `d d`, `F9` — Kill selected process
* `P` — View full command
* `Tab` — Group by name
* `t`, `F5` — Toggle tree mode
* `s`, `F6`, `Del` — Open sorting menu
* `%` — Toggle memory values vs percentages
* `I` — Invert sort order
* `Ctrl+f`, `/` — Open search subwidget
* `c` — Sort by CPU
* `m` — Sort by Memory
* `p` — Sort by PID
* `n` — Sort by Name

### Inside the search subwidget (Processes):

* `Option+c`, `F1` — Toggle case sensitivity
* `Option+w`, `F2` — Exact word match
* `Option+r`, `F3` — Toggle regex mode
