## How It Looks

<img width="1440" height="900" alt=".NET and NuGet terminal preview" title=".NET and NuGet terminal preview" src="https://raw.githubusercontent.com/wiki/ivmg5/dotfiles/images/dotnet.png" />

## Official Repository

[https://github.com/dotnet/sdk](https://github.com/dotnet/sdk)

## Requirements

The Brewfile installs the .NET SDK cask.

## Why I Use It

The .NET SDK provides the compiler, project system, test runner, package client, and local tool management in one CLI. A tool manifest makes the extra formatter reproducible without installing it globally.

## Setup

Copy `.config/dotnet-tools.json`. The shared `.zshrc` adds `~/.dotnet/tools` to `PATH` and enables CLI completion.

```zsh
dotnet tool restore --tool-manifest "$HOME/.config/dotnet-tools.json"
```

NuGet package dependencies belong in each project's project file and lock file, not in these dotfiles.

## Usage

```zsh
dotnet --info
dotnet new <template>
dotnet restore
dotnet build
dotnet test
dotnet tool run csharpier .
```
