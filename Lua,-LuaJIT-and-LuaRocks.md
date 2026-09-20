## How It Looks

```console
$ lua5.1 -v
LuaJIT 2.1.x
$ luarocks list
argparse  jsregexp  luacheck  luafilesystem
```

## Official Repository

- [Lua](https://github.com/lua/lua)
- [LuaJIT](https://github.com/LuaJIT/LuaJIT)
- [LuaRocks](https://github.com/luarocks/luarocks)

## Requirements

The Brewfile installs LuaJIT and LuaRocks. Lua may also be installed as a Homebrew dependency, but this setup deliberately targets LuaJIT's Lua 5.1-compatible runtime.

## Why I Use It

Neovim uses Lua for configuration, while LuaJIT keeps that environment fast and compatible with the ecosystem around it. LuaRocks supplies the few standalone modules and tools I want outside Neovim's plugin manager.

## Setup

Copy `.luarocks/config.lua`, `.config/managers/luarocks.txt`, and `bin/lua5.1`. The shared `.zshrc` selects the tracked LuaRocks configuration and loads its paths.

```zsh
chmod +x "$HOME/bin/lua5.1"
xargs -n1 luarocks install < "$HOME/.config/managers/luarocks.txt"
```

The portable config points LuaRocks directly at Homebrew's LuaJIT paths. If you also want the plain `lua` command to resolve to LuaJIT, unlink Homebrew Lua and create the symlink explicitly:

```zsh
brew unlink lua
ln -s /opt/homebrew/opt/luajit/bin/luajit /opt/homebrew/bin/lua
```

That last step is optional; `lua5.1` already provides an unambiguous wrapper without replacing Homebrew's command.

## Usage

```zsh
lua5.1
luarocks list
luarocks search <rock>
luarocks install <rock>
luacheck <path>
```
