## How It Looks

<img width="1440" height="900" alt="TheFuck preview 1" title="TheFuck preview 1" src="https://github.com/user-attachments/assets/c450e155-cbd1-49c8-ad3e-759dd30a6dbd" />

## Official Repository

[https://github.com/nvbn/thefuck](https://github.com/nvbn/thefuck)

## Requirements

Everything required for thefuck is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

Thefuck is incredibly useful when you can’t remember exactly how to type a command, or when you mistype one and don’t feel like re-writing it. Instead of searching for the right syntax or starting over, it just fixes it for you.

## Setup

There is a config file located at:

```
~/.config/thefuck/settings.py
```

I didn’t add it to my dotfiles because the default version (which is generated automatically) works perfectly fine, and I don’t think it needs any changes.

## Usage

When you run a command and it fails, simply type:

```bash
fuck
```

From there:

* Use `↑` / `↓` → Navigate through correction suggestions
* `Enter` → Select and execute the highlighted correction
* `Ctrl + X` → Cancel

That’s all you need—fast fixes without retyping commands.