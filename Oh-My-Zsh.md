## How It Looks

<img width="592" height="564" alt="Screenshot 2025-08-21 at 20 46 08" src="https://github.com/user-attachments/assets/02f8f9e7-6724-499e-b785-52b26365e220" />

## Official Repository

[https://github.com/ohmyzsh/ohmyzsh](https://github.com/ohmyzsh/ohmyzsh)

## Requirements

First, install everything included in the Brewfile to ensure dependencies.

Then install **Oh My Zsh** with the official script:

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

## Why I Use It

Zsh by itself is a great shell, but it shines when extended. That’s exactly what Oh My Zsh provides: a plugin framework that makes your shell smarter and more pleasant to use.

The main reason I use it is the **plugins**. They add intelligent autocompletions, syntax highlighting, suggestions as you type, and even tight integrations with tools like Git, Docker, Kubernetes, and many more. Instead of juggling dozens of small scripts, Oh My Zsh gives me a clean way to load them and keep them organized.

## Setup

The installation script sets up the initial Oh My Zsh environment.

The second part is copying the `.zshrc` from my dotfiles, where I’ve already configured everything:

Plugin list:

  * `fzf-tab` → Smart fuzzy completions with previews
  * `zsh-completions` → Extended completions for many CLI tools
  * `zsh-autosuggestions` → Inline command suggestions based on history
  * `zsh-syntax-highlighting` → Colors for valid/invalid commands as you type

In short: the script gets Oh My Zsh installed, and my `.zshrc` applies all the customizations.

## Usage

**Fzf-Tab**

`<command><TAB>` o `<command><SPACE><TAB>` → Activates fuzzy completion

  * `Ctrl + Space` → Select multiple results
  * `Enter` → Select highlighted result
  * `/` → Continuous completion mode

**Zsh-Autosuggestions**

`→` (Right arrow) → Accept full suggestion
