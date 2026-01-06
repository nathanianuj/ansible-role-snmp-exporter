Note: This installation Step can be done in Virtual machine or on containers. I manuall created 4 containers using incus.

Use below command inside your VM
Command: ssh-keygen -t ed25519 -C "router"
By default, this creates two files:

~/.ssh/id_ed25519 (private key)

~/.ssh/id_ed25519.pub (public key)

Copy the public key to your container:
Add the contents of your public key (id_ed25519.pub) to the container’s ~/.ssh/authorized_keys

Change Permission:
chown -R ubuntu:ubuntu /home/ubuntu/.ssh
chmod 700 /home/ubuntu/.ssh
chmod 600 /home/ubuntu/.ssh/authorized_keys

# Ansible Role: snmp_exporter

This Ansible role installs and configures the **Prometheus SNMP Exporter** on a Linux host. It supports generating `snmp.yml` using the upstream **snmp_exporter generator**, including **SNMPv3 authPriv** configuration, and runs the exporter as a **systemd service**.

Typical use case: scrape SNMP-enabled devices (switches/routers/servers) via Prometheus using the SNMP Exporter endpoint.

---

## ✅ Features

- Installs SNMP Exporter binary (versioned release)
- Installs Go + generator dependencies
- Clones upstream `prometheus/snmp_exporter` repo (for generator)
- Generates `/etc/snmp_exporter/snmp.yml` from `generator.yml`
- Supports **SNMPv3** authPriv credentials in `generator.yml`
- Configures exporter options via `/etc/default/snmp_exporter`
- Creates and enables a systemd service
- Idempotent and safe to re-run (with `git force` enabled)

---

## ✅ Supported Platforms

- Ubuntu 20.04+
- Debian-based systems
- Works well in VMs and containers (Incus/LXD)

---

## 📦 Requirements

- SSH access to the target host
- `sudo` privileges
- Ansible ≥ 2.12
- Outbound internet access (to download GitHub release + clone repo)

---

## 🔧 Role Variables

Define these in `roles/snmp_exporter/vars/main.yml` or override via inventory/group_vars.

| Variable | Description | Example |
|---------|-------------|---------|
| `snmp_exporter_version` | SNMP Exporter release version | `0.29.0` |
| `snmp_exporter_port` | Exporter listen port | `9116` |
| `snmp_user` | SNMPv3 username | `Hero` |
| `snmp_auth_password` | SNMPv3 auth password | `Hero12345` |
| `snmp_priv_password` | SNMPv3 privacy password | `Hero12345` |

> **Security note:** Store passwords using **Ansible Vault** in real environments.

---

## 📁 Inventory Example

```ini
[exporters]
snmp-exporter ansible_host=10.12.242.206 ansible_user=ubuntu
