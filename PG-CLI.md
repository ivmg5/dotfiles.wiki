## How It Looks

<img width="1440" height="900" alt="Screenshot 2025-08-25 at 20 35 30" src="https://github.com/user-attachments/assets/fc5667b0-18a6-463f-a82e-078484cd0520" />

## Official Repository

[https://www.pgcli.com/](https://www.pgcli.com/)

## Requirements

Everything required for pgcli is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

Working with PostgreSQL through the default `psql` client gets the job done, but it lacks quality-of-life features. **pgcli** improves the experience with:

* **Smart autocompletion** that understands tables, columns, and keywords.
* **Syntax highlighting** that makes queries easier to read and debug.
* **Multi-line editing** with psql-style mode for writing longer queries.
* **Warnings before destructive commands** like `DROP`, `DELETE`, or `TRUNCATE`.
* **Better formatting and styling** for results, including pretty table outputs.
* **Custom prompts and themes** for a cleaner, more modern feel.

It feels like using `psql` with a productivity boost, making database work faster and less error-prone.

## Setup

As with other tools, I recommend copying the `.zshrc` from my dotfiles first to avoid any issues.

Then, the only file related to pgcli is:

```
~/.config/pgcli/config
```

That file handles all the configuration for pgcli (completions, highlighting, prompt style, table formats, etc.).

## Usage

You don’t need extra arguments to get started. Just run:

```bash
pgcli
```

and it will connect using your configured defaults.