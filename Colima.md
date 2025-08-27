## How It Looks

<img width="1440" height="900" alt="Screenshot 2025-08-27 at 13 56 00" src="https://github.com/user-attachments/assets/8bdf7967-dde2-4a8e-8d00-4cd0a0e2b73c" />

## Official Repository

[https://github.com/abiosoft/colima](https://github.com/abiosoft/colima)

## Requirements

Everything required for Colima is already included in the Brewfile, so you don’t need to install anything manually.

## Why I Use It

On macOS, Docker Desktop is heavy and closed-source. **Colima** provides a lightweight, open-source alternative for running Docker and Kubernetes in containers. It integrates directly with the Docker CLI, supports Kubernetes out of the box, and works smoothly with tools like Testcontainers, LazyDocker, and K9s.

In short: Colima is the layer that makes Docker and Kubernetes feel native on macOS without the overhead of Docker Desktop.

## Setup

In my dotfiles, Colima is configured through several files:

* `~/.colima/default/colima.yaml` → Main config (CPU, memory, disk, runtime = Docker, Kubernetes enabled, etc.).
* `~/.docker/config.json` → Ensures the default context is set to Colima and configures Docker aliases.
* `~/.testcontainers.properties` → Enables container reuse for Testcontainers.
* `.zshrc` → Exports environment variables so Docker and Testcontainers know to use Colima (`DOCKER_HOST`, `TESTCONTAINERS_HOST_OVERRIDE`, and sets the context).

### Recommended setup flow:

1. Copy the .zshrc from my dotfiles into place.
2. Run `colima start` once so Colima generates its default configuration files.
3. Stop it with `colima stop`.
4. Replace the generated `colima.yaml` with the one from my dotfiles.
5. Run `colima start` again—Colima will now use the customized settings (CPU, memory, Kubernetes, etc.).

Once Colima is active, you can run Docker and Kubernetes commands (`docker`, `kubectl`) normally.

Tools like **LazyDocker** and **K9s** will also automatically detect Colima as long as you have all the related configuration files (including the `.zshrc`) set up like in my dotfiles.

## Usage

With Colima running, simply use your terminal as you normally would:

```bash
docker ps
kubectl get pods
```

Everything is routed through Colima automatically.