## How It Looks

<img width="1440" height="900" alt="Screenshot 2025-08-25 at 19 54 00" src="https://github.com/user-attachments/assets/8ff43b6b-5bac-4a2f-bbff-a8e62ee042c3" />

## Official Repository

[https://www.mycli.net/](https://www.mycli.net/)

## Requirements

Everything required for mycli is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

Working with MySQL through the standard CLI feels barebones: no syntax highlighting, no smart completions, and no safety checks. **mycli** makes the experience much better with features like:

* **Smart autocompletion** for tables, columns, and keywords.
* **Syntax highlighting** for queries.
* **Multi-line editing** so long queries are easier to write.
* **Warnings before destructive actions** like `DROP` or `DELETE`.
* **Custom prompts and themes** that make the interface clearer.

These small touches make day-to-day database work faster, safer, and far more pleasant than the default MySQL client.

## Setup

As with other tools, I recommend copying the `.zshrc` from my dotfiles first, just to ensure everything loads properly.

Then, the only file related to mycli is:

```
~/.myclirc
```

That file contains the full configuration (completions, highlighting, prompt style, etc.).

## Usage

To test that mycli was installed and is working correctly, you can try:

```bash
mycli -u root --socket /tmp/mysql.sock
```

If everything is set up, you’ll drop into an interactive MySQL shell with all the enhanced features.