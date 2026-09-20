## How It Looks

<img width="1440" height="900" alt="Rbenv, Ruby, and Gem terminal preview" title="Rbenv, Ruby, and Gem terminal preview" src="https://raw.githubusercontent.com/wiki/ivmg5/dotfiles/images/rbenv.png" />

## Official Repository

[https://github.com/rbenv/rbenv](https://github.com/rbenv/rbenv)

## Requirements

The Brewfile installs rbenv and its Ruby build support.

## Why I Use It

Rbenv selects Ruby versions per project without replacing macOS's system Ruby. Gem and Bundler then install exactly the tooling I need for that runtime.

## Setup

Copy `.config/managers/Gemfile`. The shared `.zshrc` initializes rbenv and includes its completion directory.

```zsh
rbenv install <ruby-version>
rbenv global <ruby-version>
gem install bundler
bundle install --gemfile "$HOME/.config/managers/Gemfile"
```

## Usage

```zsh
rbenv versions
rbenv local <ruby-version>
rbenv rehash
ruby --version
gem list
bundle update --gemfile "$HOME/.config/managers/Gemfile"
```
