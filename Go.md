## How It Looks

<img width="1440" height="900" alt="Go terminal preview" title="Go terminal preview" src="https://raw.githubusercontent.com/wiki/ivmg5/dotfiles/images/go.png" />

## Official Repository

[https://github.com/golang/go](https://github.com/golang/go)

## Requirements

Go is installed through the repository's Brewfile.

## Why I Use It

Go gives me a fast, simple toolchain for small utilities and larger services. Its built-in formatter, test runner, module support, and straightforward binary installation keep the workflow pleasantly small.

## Setup

The shared `.zshrc` sets `GOPATH` to `~/.go` and adds `~/.go/bin` to `PATH`. The Brewfile also installs `goimports`.

## Usage

```zsh
go version
go mod init <module>
go mod tidy
go test ./...
go install <module>@latest
go fmt ./...
```
