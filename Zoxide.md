## How It Looks

<img width="386" height="555" alt="Zoxide preview 1" title="Zoxide preview 1" src="https://github.com/user-attachments/assets/feb96cc4-ca31-4fd4-8458-c8d3beabe8e3" />
<img width="1440" height="900" alt="Zoxide preview 2" title="Zoxide preview 2" src="https://github.com/user-attachments/assets/00da074d-fa70-4c0f-bcca-77cda89f7480" />

## Official Repository

[https://github.com/ajeetdsouza/zoxide](https://github.com/ajeetdsouza/zoxide)

## Requirements

Everything required for zoxide is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

The classic `cd` works, but it’s limited—you need to type full paths or rely on fuzzy shell expansions. **zoxide** makes navigation smarter by learning which directories you use most often and letting you jump to them with just a few letters. It saves time, reduces keystrokes, and makes moving around the filesystem much more efficient.

## Setup

There are no extra config files needed. Installing via the Brewfile is enough to make it work.

## Usage

zoxide can be used just like `cd`, but with extra superpowers:

```bash
z              # cd into home directory
z foo          # cd into highest ranked directory matching "foo"
z foo bar      # cd into highest ranked directory matching "foo" and "bar"
z foo /        # cd into a subdirectory starting with "foo"

z ~/foo        # works like a normal cd into ~/foo
z foo/         # cd into relative path
z ..           # cd one level up
z -            # cd into previous directory

zi foo         # cd with interactive selection (using fzf)

z foo<SPACE><TAB>   # show interactive completions (zsh, fish, bash 4.4+)
```

With these commands, jumping around your filesystem becomes much faster and more intuitive than using plain `cd`.