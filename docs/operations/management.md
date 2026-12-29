# Infrastructure Management

Every stack is managed with `lab`, a Python CLI with a full-screen terminal interface. It finds stacks automatically: any folder with a `compose.yaml`.

## 🖥️ Interface

Run `lab` on its own. A tree on the left lists the stacks with their containers and health. The tabs on the right show an overview, live logs, details and the progress of running tasks. Press `?` for the keys.

## 🚀 Key Commands

| Command | Role | Description |
| :--- | :--- | :--- |
| **lab up** | Start | Starts everything in dependency order. |
| **lab down** | Stop | Stops all services, infrastructure last. |
| **lab restart** | Reset | Replaces the containers. |
| **lab status** | Health | Shows the health and address of each container. |
| **lab update** | Update | Gets new images, then replaces only the containers that changed. |
| **lab logs** | Observability | Follows logs from one or all stacks. |
| **lab check** | Validation | Checks every compose file. |

## 🛠️ Usage Examples

```bash
lab up                # everything
lab restart servarr   # one stack
lab logs sonarr       # one container
lab update --dry-run  # show the steps without running them
```

## ⚙️ How It Works

- **Dependency order**: The firewall, Tailscale and Nginx Proxy Manager start before the applications, which wait until Tailscale is healthy.
- **Shared networks**: Containers that use another container's network are recreated when that container is replaced.
- **Parallel downloads**: Images for several stacks are pulled at once. Builds and starts run one at a time.
