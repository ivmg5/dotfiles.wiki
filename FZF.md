## How It Looks

<img width="1440" height="900" alt="Screenshot 2025-08-22 at 15 17 06" src="https://github.com/user-attachments/assets/0d6f6ee9-dc53-4287-b5dd-5c8c870fc332" />
<img width="1440" height="900" alt="Screenshot 2025-08-22 at 15 17 44" src="https://github.com/user-attachments/assets/59744fe4-6df6-422a-a581-d1173be636cd" />
<img width="1440" height="900" alt="Screenshot 2025-08-22 at 15 18 47" src="https://github.com/user-attachments/assets/974a3e61-fb7b-401a-b8eb-b0f5d7b0d653" />
<img width="1440" height="900" alt="Screenshot 2025-08-22 at 15 19 18" src="https://github.com/user-attachments/assets/7276ce2a-47d5-4fd9-a881-3a0d0a035a47" />
<img width="1440" height="900" alt="Screenshot 2025-08-22 at 15 19 49" src="https://github.com/user-attachments/assets/5bbce8f1-3249-4520-ac1e-e8a20c4dd9a8" />
<img width="1440" height="900" alt="Screenshot 2025-08-22 at 15 20 25" src="https://github.com/user-attachments/assets/6dc9c284-e680-4847-9c7e-3ac5fdc7ac85" />
<img width="1440" height="900" alt="Screenshot 2025-08-22 at 15 21 02" src="https://github.com/user-attachments/assets/c6e82249-53fa-4053-ac92-2725eb94ed13" />
<img width="1440" height="900" alt="Screenshot 2025-08-22 at 15 32 49" src="https://github.com/user-attachments/assets/493fdbfa-def6-4a10-ae64-4a49243f7f93" />
<img width="1440" height="900" alt="Screenshot 2025-08-22 at 15 33 24" src="https://github.com/user-attachments/assets/28eb1718-e968-4a6f-95b5-f267be0c7026" />
<img width="1440" height="900" alt="Screenshot 2025-08-22 at 15 33 44" src="https://github.com/user-attachments/assets/084d1c6c-a129-4ea1-8c04-230abdae26ec" />



## Official Repository

[https://github.com/junegunn/fzf](https://github.com/junegunn/fzf)

## Requirements

Everything required for fzf is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

My first encounter with fuzzy finding was through **Telescope** in Neovim. With it, I could quickly search across files or even inside their content. That experience showed me how powerful it is to have instant, interactive search.

Later I discovered **fzf**, and realized I could bring that same power to my entire shell. With a few tweaks, it went beyond simple file finding—I built two commands that I use daily:

* **`fzff`** → A file finder with live previews. It lets me jump into any file or folder instantly, opening code in Neovim or documents with the right app.
* **`fzfr`** → A ripgrep-powered searcher. It shows every text match across the project with context, color highlighting, and previews, so I can open the exact line in Neovim in one keystroke.

On top of that, fzf integrates seamlessly with **command autocompletion**. Instead of relying on the default shell completion, I can preview directories, filter processes, pick SSH hosts, and even inspect environment variables. All with the same fuzzy UI. This flexibility makes fzf feel less like a plugin and more like a universal search layer for my terminal.

## Setup

To get everything working, I recommend copying the `.zshrc` file from my dotfiles. All the configuration, custom commands, and keybindings for fzf are already included there. No extra steps are required.

## Usage

**Inside the Finder**

* `↓` → Move down in the list
* `↑` → Move up in the list
* `ENTER` → Select the current item
* `CTRL-C` → Cancel without selecting
* `CTRL-A` → Jump to the beginning
* `CTRL-E` → Jump to the end
* `CTRL-W` → Delete previous word
* `CTRL-U` → Delete everything before the cursor
* `CTRL-Y` → Paste the last deleted text

**Command Autocompletion**

* `cd **<TAB>` → Navigate directories with previews
* `rmdir **<TAB>` / `pushd <TAB>` → Same as `cd`, but for directory management
* `kill **<TAB>` → Fuzzy-search processes by name or PID
* `ssh **<TAB>` / `telnet <TAB>` → Pick a host with live DNS info
* `export **<TAB>` / `unset <TAB>` → Browse environment variables and inspect values
* `unalias **<TAB>` → List and remove aliases
* `Default fallback` → If no special case applies, it uses a generic fuzzy preview

**Custom Commands**

* **`fzff`** → File finder with preview.

  * Lists files and folders
  * Previews code with syntax highlighting, or directories as a tree
  * Smart open: launches files in Neovim or system apps depending on type

* **`fzfr`** → Ripgrep + fzf integration.

  * Searches text across the project
  * Shows file, line, and highlighted match
  * Preview opens with **bat**, highlighting the current line
  * Enter jumps straight into Neovim at the right line