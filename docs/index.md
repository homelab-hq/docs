# Homelab Infrastructure

!!! warning "Public Disclaimer"
    This repository and documentation site describe a **private homelab infrastructure**. Most services are reachable only over an encrypted, zero-trust mesh network (Tailscale) and are **not** exposed to the public internet. A small number of services are published to the internet through a **Cloudflare Tunnel**, gated by **Cloudflare Access (Google OAuth SSO)** — even then, no inbound ports are opened on the home router.

    This documentation is provided as a "Build in Public" initiative for educational purposes, sharing architectural patterns and operational insights.

Welcome to the **Homelab HQ** technical wiki. This project serves as the central documentation hub for a highly automated, containerized homelab environment.

## 🚀 Vision

The goal of this homelab is to provide a robust, enterprise-grade environment for personal services, media, and monitoring, while keeping the home network free of inbound port forwarding — public access, where it exists, is brokered exclusively through an identity-aware **Cloudflare Tunnel**.

## 🏗️ Architecture at a Glance

Our infrastructure is built on four core pillars:

1.  **Zero-Trust Networking**: Powered by [Tailscale](https://tailscale.com), providing a private, encrypted mesh network.
2.  **Internal Reverse Proxy**: [Nginx Proxy Manager](https://nginxproxymanager.com) handles SSL/TLS and domain routing *within* the private network.
3.  **Infrastructure as Code**: Everything is containerized and managed via `docker compose` with a unified CLI, [`lab`](operations/management.md).
4.  **Observability**: A full Prometheus/Grafana stack for real-time monitoring and alerting.

## 💻 Hardware & Host Environment

The homelab runs on a high-performance, small-form-factor host designed for 24/7 reliability and silent operation.

| Component | Specification |
| :--- | :--- |
| **Host System** | Mac mini (M4, 2024) |
| **Processor** | Apple M4 (10-core CPU, 10-core GPU) |
| **System Memory** | 16 GB Unified Memory |
| **Primary Storage** | 256 GB NVMe SSD (System & Configurations) |
| **External Storage** | 1 TB Dedicated Volume (`/Volumes/homelab`) |
| **Docker Resources** | 4 CPUs, 4 GB Memory Limit, 64 GB Virtual Disk |
| **Virtualization** | OrbStack (VirtioFS enabled) |
| **Host OS** | macOS 15.3.1 |

---

## 🚦 Quick Start for Maintainers

If you are setting up this lab for the first time:

1.  **Initialize Submodules**:
    ```bash
    git submodule update --init --recursive
    ```
2.  **Environment Setup**:
    ```bash
    cp .envrc.example .envrc
    # Edit .envrc with your secrets
    direnv allow
    ```
3.  **Install the CLI** (needs [uv](https://docs.astral.sh/uv/)):
    ```bash
    uv tool install --managed-python --python 3.14 --editable ./cli
    ```
4.  **Deploy Stack**:
    ```bash
    lab up
    ```

[Read the full Security Model :octicons-arrow-right-24:](security.md)
