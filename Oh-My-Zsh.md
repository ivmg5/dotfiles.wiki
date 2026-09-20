## How It Looks

<img width="600" height="526" alt="Oh My Zsh preview 1" title="Oh My Zsh preview 1" src="https://github.com/user-attachments/assets/f5f0e25c-f7a9-47a9-9932-01628562ae6a" />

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

Clone the four custom plugins expected by the shared `.zshrc`:

```zsh
git clone https://github.com/Aloxaf/fzf-tab "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/fzf-tab"
git clone https://github.com/zsh-users/zsh-completions "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/zsh-completions"
git clone https://github.com/zsh-users/zsh-autosuggestions "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/zsh-autosuggestions"
git clone https://github.com/zsh-users/zsh-syntax-highlighting "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting"
```

The shared `.zshrc` enables them:

Plugin list:

  * `fzf-tab` → Smart fuzzy completions with previews
  * `zsh-completions` → Extended completions for many CLI tools
  * `zsh-autosuggestions` → Inline command suggestions based on history
  * `zsh-syntax-highlighting` → Colors for valid/invalid commands as you type

It also combines completions supplied by Homebrew, Oh My Zsh, generated functions, and the tools themselves. This covers Git, GitHub CLI, Docker, kubectl, .NET, Gem, NVM, Rustup, Cargo, Go, Brew, rbenv, npm, LuaRocks, Poetry, Node, Lua, Neovim, ripgrep, fd, tmux, Yazi, Codex, SDKMAN!, Atuin, Starship, and Zoxide. Pyenv initializes its own shell integration; Rustup and Cargo completion files are generated as described on the Rustup page.

## Usage

**Fzf-Tab**

`<command><TAB>` o `<command><SPACE><TAB>` → Activates fuzzy completion

  * `Ctrl + Space` → Select multiple results
  * `Enter` → Select highlighted result
  * `/` → Continuous completion mode

**Zsh-Autosuggestions**

`→` (Right arrow) → Accept full suggestion
