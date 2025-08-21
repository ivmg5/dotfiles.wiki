# LazyDocker

## How It Looks

<img width="1440" height="900" alt="Screenshot 2025-08-21 at 15 33 34" src="https://github.com/user-attachments/assets/606c560e-6631-4798-9a95-3a4fc14be6dc" />

## Official Repository

[https://github.com/jesseduffield/lazydocker](https://github.com/jesseduffield/lazydocker)

## Requirements

Everything required for LazyDocker is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

Managing Docker containers, images, and networks with plain CLI commands can get tedious. You often end up typing long commands, scanning long outputs, and switching between multiple tools. LazyDocker fixes this with a clean TUI (terminal user interface) that brings all the important information into one place.

With it, I can quickly browse running containers, view logs in real time, inspect services, and manage images and volumes without memorizing complex commands. It’s lightweight, fast, and doesn’t try to replace Docker. It just makes it easier and more enjoyable to work with.

## Setup

Before setting up LazyDocker, I recommend copying the entire `.zshrc` from my dotfiles. That ensures there are no conflicts and everything works as expected.

In my dotfiles, only one file is directly related to LazyDocker:

* `~/Library/Application Support/lazydocker/config.yml` → Defines LazyDocker’s configuration and UI preferences.

## Usage

**Command**

* `lazydocker`: Start LazyDocker

**Project**

* `e` → Edit LazyDocker configuration
* `o` → Open LazyDocker configuration
* `m` → View logs
* `Enter` → Focus main panel
* `[` → Previous tab
* `]` → Next tab

**Containers**

* `d` → Delete
* `e` → Toggle hidden/stopped containers
* `p` → Pause
* `s` → Stop
* `r` → Restart
* `a` → Attach
* `m` → View logs
* `E` → Execute shell
* `c` → Run custom command
* `b` → Bulk commands
* `w` → Open in browser (first port is http)
* `Enter` → Focus main panel
* `[` → Previous tab
* `]` → Next tab
* `/` → Filter list

**Services**

* `u` → Up service
* `d` → Delete containers
* `s` → Stop
* `p` → Pause
* `r` → Restart
* `S` → Start
* `a` → Attach
* `m` → View logs
* `U` → Up project
* `D` → Bring down project
* `R` → Restart options
* `c` → Run custom command
* `b` → Bulk commands
* `E` → Execute shell
* `w` → Open in browser (first port is http)
* `Enter` → Focus main panel
* `[` → Previous tab
* `]` → Next tab
* `/` → Filter list

**Images**

* `c` → Run custom command
* `d` → Clean image
* `b` → Bulk commands
* `Enter` → Focus main panel
* `[` → Previous tab
* `]` → Next tab
* `/` → Filter list

**Volumes**

* `c` → Run custom command
* `d` → Clean volume
* `b` → Bulk commands
* `Enter` → Focus main panel
* `[` → Previous tab
* `]` → Next tab
* `/` → Filter list

**Networks**

* `c` → Run custom command
* `d` → Clean network
* `b` → Bulk commands
* `Enter` → Focus main panel
* `[` → Previous tab
* `]` → Next tab
* `/` → Filter list

**Startup**

* `Esc` → Back
* `q` → Quit

**Global**

* `+` → Next screen mode (normal / half / fullscreen)
* `_` → Previous screen mode
* `1` → Focus projects panel
* `2` → Focus services panel
* `3` → Focus containers panel
* `4` → Focus images panel
* `5` → Focus volumes panel
* `6` → Focus networks panel