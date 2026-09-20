## How It Looks

<img width="1440" height="900" alt="Duf preview 1" title="Duf preview 1" src="https://github.com/user-attachments/assets/ee68dba9-8477-461f-92c4-d316b18d82d2" />

## Official Repository

[https://github.com/muesli/duf](https://github.com/muesli/duf)

## Requirements

Everything required for duf is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

The default `df` command shows disk usage, but the output is hard to read: plain columns, no color, and not very intuitive. **duf** makes it much nicer. It adds colors, a clean table layout, sorting options, and a more human-friendly way of displaying sizes. It’s basically `df`, but easier to understand at a glance.

## Setup

There’s no config file needed. In my setup, I added an alias:

```bash
alias duf='duf --all --sort usage'
```

This way, it automatically shows **all mounted filesystems** and sorts them by usage, so the biggest space consumers are always at the top. Nothing else is required—the alias makes it work out of the box.

## Usage

Simply run:

```bash
duf
```

That’s it. You’ll get a clear, colorful overview of your disk usage.