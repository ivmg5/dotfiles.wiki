## How It Looks

<img width="1440" height="900" alt="Pyenv and pip terminal preview" title="Pyenv and pip terminal preview" src="https://raw.githubusercontent.com/wiki/ivmg5/dotfiles/images/pyenv.png" />

## Official Repository

- [pyenv](https://github.com/pyenv/pyenv)
- [pyenv-virtualenv](https://github.com/pyenv/pyenv-virtualenv)

## Requirements

The Brewfile installs `pyenv` and `pyenv-virtualenv`. Python builds may also use Homebrew libraries already present in the same file.

## Why I Use It

Pyenv keeps Python versions and virtual environments out of the system Python. I use a dedicated `nvim` environment for Neovim providers and keep each project's dependencies isolated.

## Setup

Copy `.config/managers/requirements.txt`. The shared `.zshrc` initializes both pyenv plugins, makes `pip` run as `python -m pip`, and keeps Homebrew from accidentally resolving through pyenv shims.

```zsh
pyenv install <python-version>
pyenv virtualenv <python-version> nvim
pyenv activate nvim
python -m pip install -r "$HOME/.config/managers/requirements.txt"
pyenv deactivate
```

## Usage

```zsh
pyenv install --list
pyenv versions
pyenv local <python-version-or-environment>
pyenv virtualenvs
python -m pip list
```

`pyenv local` writes `.python-version`, so the selected runtime activates when the project is entered.
