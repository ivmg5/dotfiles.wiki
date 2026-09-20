## How It Looks

<img width="1440" height="900" alt="Viddy preview 1" title="Viddy preview 1" src="https://github.com/user-attachments/assets/e2ff4ed3-f771-4416-9382-4ee9787e8a9a" />

## Official Repository

[https://github.com/sachaos/viddy](https://github.com/sachaos/viddy)

## Requirements

Everything required for viddy is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

`watch` works, but it’s pretty limited. You only get the last output, no colors, and no way to scroll. **viddy** solves all that: it keeps color, lets you scroll, search, and even rewind through past outputs. Basically, it makes checking command results a lot more practical.

## Setup

There’s no separate configuration file. Just install via the Brewfile and you’re good to go.

## Usage

The idea is simple. In one terminal you run a command, and in another you run the same command with `viddy`. That way you can see it refresh automatically and interact with the output. From there, you can pause, search, or rewind as needed.

**General Functions**

* `SPACE` → Toggle time-machine mode
* `s` → Suspend/resume execution
* `b` → Toggle terminal bell
* `d` → Toggle diff highlighting
* `t` → Show/hide the title/header
* `?` → Show/hide help overlay
* `/` → Search text in the current output

**Vim-Style Navigation (Pager)**

* `j` → Next line
* `k` → Previous line
* `h` → Scroll left
* `l` → Scroll right
* `Ctrl-F` → Next page
* `Ctrl-B` → Previous page
* `g` → Go to top
* `Shift-G` → Go to bottom

**Time-Machine Mode**

* `Shift-J` → Previous snapshot
* `Shift-K` → Next snapshot
* `Shift-F` → Jump further back
* `Shift-B` → Jump forward faster
* `Shift-O` → Oldest snapshot
* `Shift-N` → Latest snapshot
