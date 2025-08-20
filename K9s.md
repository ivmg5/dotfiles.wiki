# K9s

## How It Looks

<img width="1440" height="900" alt="Screenshot 2025-08-20 at 16 47 46" src="https://github.com/user-attachments/assets/d08325d8-2fe2-493c-a06f-a1d891af91eb" />

## Official Repository

[https://github.com/derailed/k9s](https://github.com/derailed/k9s)

## Requirements

Everything required for Atuin is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

K9s is my favorite way to work with Kubernetes in the terminal. Instead of typing long `kubectl` commands, I can explore resources interactively, with a clean, keyboard-driven interface. Combined with my custom **Catppuccin skins** (Mocha, Macchiato, Frappe, Latte), it gives me a consistent look across my terminal tools. What really makes the difference is how natural it feels. Moving between clusters and namespaces or exploring pods takes no effort, and suddenly Kubernetes stops being a struggle and starts feeling like home.

## Setup

Before setting up K9s, I recommend copying my .zshrc from the dotfiles. In it, K9s is already configured to use ~/.k9s as its configuration directory instead of the default Application Support path. I prefer this approach because I don’t like having app configs there. Keeping it inside ~/.k9s makes the setup cleaner and easier to manage under version control.

* `~/.k9s/config.yaml` → Main configuration (refresh rate, log behavior, UI settings, thresholds, etc.)
* `~/.k9s/skins/` → Catppuccin skins (Mocha, Macchiato, Frappe, Latte, each with normal and transparent variants).

Once the dotfiles are copied, K9s automatically applies this configuration on startup.

## Usage

**CLI Commands:**

* `k9s help` → Show all available CLI options
* `k9s info` → Show runtime info (logs, configs, etc.)
* `k9s -n mycoolns` → Start in namespace `mycoolns`
* `k9s -c pod` → Start directly in the pods view
* `k9s --context coolCtx` → Start in kubeconfig context `coolCtx`
* `k9s --readonly` → Start in read-only mode

**Keybindings:**

* `?` → Show all shortcuts
* `Ctrl-a` → Show all resource aliases
* `:q` or `Ctrl-c` → Quit K9s
* `Esc` → Exit view/command/filter
* `d` → Describe selected resource (`kubectl describe`)
* `v` → View resource YAML (`kubectl get -o yaml`)
* `e` → Edit resource (`kubectl edit`)
* `l` → View logs of selected pod
* `Ctrl-d` → Delete resource (confirm with `Tab` + `Enter`)
* `Ctrl-k` → Force delete resource immediately (`kubectl delete --now`) — ⚠️ dangerous!

**Prompt Commands:**

* `:pod` → Open pods view
* `:pod ns-x` → Show pods in namespace `ns-x`
* `:pod /fred` → Filter pod names by “fred”
* `:pod app=fred,env=dev` → Filter pods by label selectors
* `:pod @ctx1` → Switch to context `ctx1` and show its pods
* `:ctx` → List contexts and switch interactively
* `:ctx my-context` → Switch directly to `my-context`
* `:ns` → List and switch namespaces
* `screendump` or `:sd` → Show saved/marked resources
* `:pulses` or `:pu` → Open “Pulse” view (summary of active resources by type)
* `:xray RESOURCE [NAMESPACE]` → Open “XRay” graph of relationships (e.g. `:xray po`, `:xray svc my-namespace`)

**Inside the Prompt:**

* `↑ / ↓` → Navigate suggestions
* `Ctrl-w` / `Ctrl-u` → Clear current command
* `Tab`, `Ctrl-f`, `→` → Accept selected suggestion

**Filters:**

* `/filter` → Filter resources by regex
* `/! filter` → Inverse filter (show everything except matches)
* `/-l label-selector` → Filter by labels (e.g. `/-l app=api`)
* `/-f fuzzy` → Fuzzy search filter (e.g. `/-f redis`)
