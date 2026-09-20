## How It Looks

<img width="1440" height="900" alt="Dust preview 1" title="Dust preview 1" src="https://github.com/user-attachments/assets/9ee206f9-5322-4be0-8b06-e7b435a00f73" />

## Official Repository

[https://github.com/bootandy/dust](https://github.com/bootandy/dust)

## Requirements

Everything required for dust is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

`du` works, but the output can be noisy and hard to scan. **dust** gives a clearer, colorized view with size bars and shows the biggest directories/files first. It “smartly” recurses to highlight where space actually goes (no need to fiddle with `-h`/`-d`), and it keeps the output to a terminal-friendly length. In short, it’s like `du`, just more readable at a glance.

## Setup

There’s no separate configuration file. Just install via the Brewfile and you’re good to go.

## Usage

I recommend simply running `dust` so the shell **alias** kicks in (see below). You can also run `dust <path>` if you want a specific directory.

**Alias used:**

```bash
alias dust='dust -C -r --skip-total'
```

**What it does (briefly):**

* `-C` / `--force-colors` → Always print colors.
* `-r` / `--reverse` → Print the tree “upside down,” putting the biggest items at the top.
* `--skip-total` → Hide the final “total” row for a cleaner view.

That’s it. Type `dust` and read the output like a quick, color bar chart of your disk usage.