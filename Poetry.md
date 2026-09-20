## How It Looks

```console
$ poetry env info --path
/path/to/project/.venv
```

## Official Repository

[https://github.com/python-poetry/poetry](https://github.com/python-poetry/poetry)

## Requirements

Poetry is installed through the Brewfile. Pyenv is optional but useful when a project needs a specific Python version.

## Why I Use It

Poetry keeps project metadata, dependency resolution, locking, and publishing in one workflow. I keep its virtual environments inside each project so they are visible, disposable, and easy for editors to discover.

## Setup

Copy `Library/Application Support/pypoetry/config.toml` to the same path under your home directory. It sets `virtualenvs.in-project = true`, which creates environments as `.venv`.

## Usage

```zsh
poetry new <project>
poetry install
poetry add <package>
poetry run <command>
poetry env info
poetry lock
```
