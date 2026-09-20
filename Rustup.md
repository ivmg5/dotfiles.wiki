## How It Looks

<img width="1440" height="900" alt="Rustup and Cargo terminal preview" title="Rustup and Cargo terminal preview" src="https://raw.githubusercontent.com/wiki/ivmg5/dotfiles/images/rustup.png" />

## Official Repository

[https://github.com/rust-lang/rustup](https://github.com/rust-lang/rustup)

## Requirements

Install Rustup with the command published at [rustup.rs](https://rustup.rs). Rustup installs both the Rust toolchain and Cargo under `~/.cargo`.

## Why I Use It

Rustup keeps compilers, targets, and components versioned independently from the operating system. Cargo then provides one consistent place for Rust builds, tests, dependencies, and installed binaries.

## Setup

The shared `.zshrc` loads `~/.cargo/env` and adds `~/.cargo/bin` to `PATH`. Completions can be generated locally without committing version-specific output:

```zsh
mkdir -p "$HOME/.zfunc"
rustup completions zsh rustup > "$HOME/.zfunc/_rustup"
rustup completions zsh cargo > "$HOME/.zfunc/_cargo"
exec zsh
```

## Usage

```zsh
rustup update
rustup show
rustup component add rustfmt clippy
cargo build
cargo test
cargo install <crate>
```
