## Official Repository

[https://github.com/orf/gping](https://github.com/orf/gping)

## Requirements

Everything required for gping is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

`ping` works, but reading plain text isn’t always helpful. **gping** makes things much easier by showing latency as a **live graph**, supporting **multiple hosts at once**, and even letting you **graph command execution times** with `--cmd`.

## Setup

There’s no separate configuration file. Just install via the Brewfile and you’re good to go.

## Usage

The main idea: open a terminal and run `gping` against a host, IP, or command. You can also run **several at once** to compare them side by side.

**Basic (host or IP):**

```bash
gping example.com
gping 8.8.8.8
```

**Compare multiple hosts (including IPs):**

```bash
gping 8.8.8.8 1.1.1.1 example.com
```

**Graph and compare commands with `--cmd`:**

```bash
gping --cmd "curl -s https://example.com" "wget -qO- https://example.org"
```