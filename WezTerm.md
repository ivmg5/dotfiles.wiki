## How It Looks

```console
┌ 1: dotfiles ───────────────────────── CPU · RAM · 12:34 ┐
│                                                        │
│  A GPU-accelerated terminal with a Catppuccin UI.      │
│                                                        │
└────────────────────────────────────────────────────────┘
```

## Official Repository

[https://github.com/wez/wezterm](https://github.com/wez/wezterm)

## Requirements

WezTerm and the fallback fonts are installed through the Brewfile.

## Why I Use It

WezTerm is fast, scriptable in Lua, and consistent with the rest of this terminal-first setup. The configuration adds a useful tab line, large scrollback, a visible scrollbar, sensible typography, and a restrained Catppuccin theme.

## Setup

Copy `.wezterm.lua` to your home directory. The initial rows, columns, padding, and font size are tuned for my 13-inch display, so those are the first values to adjust on another screen.

## Usage

- Right-click `+` — Launcher Menu
- `Control-Shift-P` — Command Palette
- `Control-Shift-L` — Debug Overlay
- `Control-Shift-F` — Search Overlay
- `Control-Shift-Space` — Quick Select Mode
- `Control-Shift-X` — Copy Mode
- `Control-Shift-U` — Character Select Mode

The scrollbar is enabled, and the tab bar shows the workspace, active path, CPU, memory, clock, battery, and hostname.
