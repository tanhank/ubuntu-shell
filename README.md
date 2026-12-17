# ubuntu-shell

A tiny CLI wrapper around **rootless Podman** that gives you an Ubuntu container shell:

- **Persistent by default** — just run `ubuntu-shell`; installed packages, files, and shell history survive between runs.
- **Temporary when you want** — `ubuntu-shell -t` gives a fresh throwaway Ubuntu container that is removed on exit.
- **No Docker daemon** — Podman runs rootless with zero idle background overhead.
- Supports multiple named environments, bind mounts, one-off commands, and management commands.

## Requirements

- Linux with **Podman** installed (`podman` on `PATH`). On Ubuntu:

  ```bash
  sudo apt update && sudo apt install -y podman
  ```

- No root required to use the script (rootless Podman).

## Install

```bash
git clone https://github.com/tanhank/ubuntu-shell.git
cd ubuntu-shell
install -Dm755 ubuntu-shell ~/.local/bin/ubuntu-shell
```

Make sure `~/.local/bin` is on your `PATH` (it is by default on Ubuntu desktop once it exists; otherwise add `export PATH="$HOME/.local/bin:$PATH"` to `~/.bashrc`).

## Usage

```bash
ubuntu-shell                  # persistent default shell (state is kept)
ubuntu-shell -t               # temporary shell, discarded on exit
ubuntu-shell -t -c 'apt update && apt install -y vim'
ubuntu-shell -c 'uname -a'    # one-off command in the persistent container
ubuntu-shell -- ls -la /root  # command args form
```

### Options

```
-t, --temp              Ephemeral shell: fresh container, removed on exit
-r, --recreate          Wipe and recreate the persistent container (fresh state)
-n, --name NAME         Persistent container name (default: default)
-i, --image IMAGE       Ubuntu image (default: ubuntu:26.04)
-W, --workspace         Mount current directory at /workspace and cd there
-v, --volume SPEC       Extra bind mount HOST:CONTAINER[:OPTS] (create only, repeatable)
-w, --workdir DIR       Working directory inside container (default: /root)
-e, --env KEY=VALUE     Environment variable for this invocation (repeatable)
-c, --command CMD       Run CMD through the shell inside the container, then exit
    --shell PATH        Shell to use (default: /bin/bash)
    --pull              Force-pull the image first
-l, --list              List persistent containers
-D, --delete NAME       Delete a persistent container (all state is lost)
    --delete-all        Delete all persistent containers
-q, --quiet             Suppress informational messages
    --dry-run           Print podman commands without running them
-h, --help              Show help
-V, --version           Show version
```

### Examples

```bash
# Separate persistent environment for a project
ubuntu-shell -n work

# Persistent shell with current directory mounted at /workspace
ubuntu-shell -W

# One-off test in a throwaway Ubuntu container
ubuntu-shell -t -c 'cat /etc/os-release'

# Reset the default persistent container
ubuntu-shell --recreate

# See and clean up persistent containers
ubuntu-shell --list
ubuntu-shell --delete work
ubuntu-shell --delete-all
```

## How it works

- **Persistent mode** (default): creates a named container (`ubuntu-shell-default`, or `ubuntu-shell-<name>`) running `sleep infinity`, then opens a shell with `podman exec`. Exiting the shell does not delete the container, so state persists. You can enter the same persistent container from multiple terminals at once.
- **Temporary mode** (`-t`): runs a one-shot `podman run --rm` container; everything is discarded when it exits.
- **Workspace mounts** (`-W`, `-v`) are applied when a persistent container is created. Use `--recreate` if you need to change mounts or the image for an existing container.

## Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `UBUNTU_SHELL_IMAGE` | `ubuntu:26.04` | Default container image |
| `UBUNTU_SHELL_SHELL` | `/bin/bash` | Default shell inside container |

## License

MIT
