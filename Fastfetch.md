## How It Looks

<img width="1440" height="900" alt="Fastfetch preview 1" title="Fastfetch preview 1" src="https://github.com/user-attachments/assets/2bdd1940-745a-4ad5-a84f-4fc4fd9dd649" />

## Official Repository

[https://github.com/fastfetch-cli/fastfetch](https://github.com/fastfetch-cli/fastfetch)

## Requirements

Everything required for fastfetch is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

Fastfetch is a modern alternative to `neofetch`, but with more flexibility and speed. It shows useful system information at startup in a clean, styled layout.

On my setup it displays details like the host, OS version, Git user info, installed packages, processes, Python/Node/Java/Docker/Colima versions, Wi-Fi status, local and public IPs, disk usage, memory, and swap. It basically gives me a full snapshot of the system and development environment every time I open the terminal—more informative and visually polished than a plain prompt.

## Setup

There are four files related to fastfetch in my dotfiles:

* `~/.config/fastfetch/left.jsonc` → Defines the left block of system info and development tools.
* `~/.config/fastfetch/right.jsonc` → Defines the right block for network, environment, and storage details.
* `~/bin/fastfetch-dual` → Script that renders both configs side by side.
* `.zshrc` → Loads the script on terminal startup (with some conditions).

With these files in place, everything works out of the box.

## Usage

Fastfetch is configured to run **only in WezTerm**, where the terminal dimensions are tuned almost pixel-perfect for this layout. It won’t auto-run inside tmux panes or Neovim terminals—mainly because the spacing looks off in those contexts and it would get distracting to see it every time you split a pane.

If you want to enable it in a different terminal, you can edit the conditional in `.zshrc`.

For display tweaks, you can adjust the **padding values** in `left.jsonc` and `right.jsonc` if the layout doesn’t align on your screen the same way it does in the screenshots.

⚠️ **Note:** Be careful when sharing screenshots of fastfetch, since it includes sensitive details like your public IP.
