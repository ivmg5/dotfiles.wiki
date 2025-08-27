## How It Looks

<img width="1440" height="900" alt="Screenshot 2025-08-27 at 12 10 27" src="https://github.com/user-attachments/assets/619c9cae-b3f9-4f9d-bbf0-5891ba57779e" />

## Official Repository

[https://github.com/sharkdp/fd](https://github.com/sharkdp/fd)

## Requirements

Everything required for fd is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

`find` is powerful but verbose—its syntax is long, inconsistent across platforms, and often tricky to remember. **fd** is a simpler, faster alternative that comes with:

* Intuitive syntax and shorter commands.
* Colored, user-friendly output.
* Built-in parallelism for speed.

It makes searching for files and directories much smoother compared to `find`.

## Setup

I recommend copying the `.zshrc` from my dotfiles first. That’s where I define the alias:

```bash
alias fd='fd --hidden --no-ignore --follow --color=always --list-details'
```

This alias ensures hidden files are included, `.gitignore` rules are bypassed, symbolic links are followed, and results are colorized with extra details.

Other than this alias, there are no configuration files needed for fd.

## Usage

Some useful options (for advanced usage, check the official repo):

* **`-p, --full-path`** → Match against the full absolute path instead of just the filename.

  ```bash
  fd -p 'src/.*/main.rs'
  ```

* **`-t <filetype>, --type <filetype>`** → Filter results by type.
  Values: `f` (file), `d` (directory), `l` (symlink), `x` (executable), `e` (empty).

  ```bash
  fd -t f -e rs   # find all regular .rs files
  ```

* **`-e <ext>, --extension <ext>`** → Filter by file extension.

  ```bash
  fd -e md   # only .md files
  ```

* **`-d <depth>, --max-depth <depth>`** → Set max search depth.

  ```bash
  fd -d 2   # search only 2 levels deep
  ```

* **`-S <size>, --size <size>`** → Filter by file size.
  Prefixes: `+` greater than, `-` less than, `=` exactly. Units: `b, k, m, g, t, ki, mi, gi, ti`.

  ```bash
  fd -S +10M   # files larger than 10 MB
  ```

* **`--changed-within <date|dur>`** → Files modified within given time.
  Durations: `2d, 3h, 15min, 1w`. Dates: `YYYY-MM-DD`.

  ```bash
  fd --changed-within 2d   # files changed in the last 2 days
  ```

* **`--changed-before <date|dur>`** → Files modified before given time.

  ```bash
  fd --changed-before 2024-01-01   # files changed before Jan 1, 2024
  ```

* **`-o <user:group>, --owner <user:group>`** → Filter by owning user and/or group.

  ```bash
  fd -o alice
  fd -o :developers
  fd -o alice:developers
  ```