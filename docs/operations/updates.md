# Updates & Scheduling

**`lab`** shows which containers have newer images, and **xyOps** runs scheduled jobs against the homelab.

## 🔔 Update Check

The [`lab`](management.md) interface compares running containers with their registries when it opens, every six hours after that, and when a task finishes. It downloads no images. An arrow marks each stack that has something newer:

- **Blue**: press `p` to get it.
- **Purple**: the compose file asks for an older version, so change the tag first.

!!! note "Show, Don't Auto-Update"
    The check only *shows* available updates. Applying them is a deliberate step, keeping upgrades under manual control.

## ⏰ xyOps — Job Scheduler

[xyOps](https://github.com/pixlcore) (with its `xysat` satellite agent) provides scheduled task orchestration for the homelab.

| Container | Role |
| :--- | :--- |
| `xyops` | Scheduler UI and job engine |
| `xysat` | Satellite agent that executes jobs |

- **Docker Exec**: Jobs that operate on containers reach Docker through [`socket-proxy-xyops`](../infrastructure/socket-proxy.md), which permits `exec` (see the write-access trade-off on that page).
- **Access**: [xyops.ts.debdut.in](http://xyops.ts.debdut.in)

## 🩹 Autoheal

Complementing scheduled maintenance, **Autoheal** watches container healthchecks and restarts any container that reports unhealthy — via a dedicated `socket-proxy-autoheal` limited to the restart endpoint. Containers opt in with the `autoheal=true` label.
