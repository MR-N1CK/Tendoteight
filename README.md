<p align="center"><img src="docs/cover.svg" alt="TenDotEight private OpenVPN lab deployment cover" width="100%"></p>

**Visual guide:** The cover is an editorial project graphic. The topology below explains the lab network. New real deployment footage will be added when a fresh capture is available.

# 🛡️ VPNX (TenDotEight) — Automated OpenVPN Lab Network Deployer

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Protocol](https://img.shields.io/badge/Protocol-OpenVPN%20TLS-F34F29?style=for-the-badge)](https://openvpn.net)
[![Dependencies](https://img.shields.io/badge/Dependencies-Zero%20(Stdlib%20Only)-2EA043?style=for-the-badge)](#overview)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Cloud-E95420?style=for-the-badge&logo=linux&logoColor=white)](https://kernel.org)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

> [!NOTE]
> **Repository Scope:** This repository hosts the **architecture, capabilities, deployment demos, and documentation showcase** for **VPNX / TenDotEight (`10.8`)**. Source code is maintained privately.

**VPNX (TenDotEight)** is a zero-dependency, Python stdlib-only automation suite that transforms a fresh Debian/Ubuntu server into an isolated, **TryHackMe / Hack The Box-style OpenVPN security lab** with **passphrase-gated isolated lab rooms**, Easy-RSA 3 PKI provisioning, and pre-flight network diagnostics.

---

## ⚡ Key Capabilities

| Capability | Description |
| :--- | :--- |
| **Automated OpenVPN Provisioning** | Configures the OpenVPN daemon, `tun0` networking (`10.8.0.0/24`), IP forwarding, and `iptables` NAT routing automatically. |
| **Easy-RSA 3 PKI Lifecycle** | Initializes the Certificate Authority, server TLS certificates (`tls-crypt`), client certificates, and unified `.ovpn` bundles. |
| **Passphrase-Gated Isolated Rooms** | Partitions lab teams/targets into isolated virtual subnets with strict `iptables` inter-group isolation (zero cross-room leakage). |
| **Pre-Flight Network Diagnostics** | Audits `net.ipv4.ip_forward`, TUN device availability, OpenVPN daemon state, firewall rules, and route tables. |
| **Audit & Client Lifecycle Controls** | Supports interactive TUI and headless CLI modes for creating, listing, auditing, and revoking client profiles. |

---

## 🏗️ Architecture & Topology

```mermaid
flowchart TD
    subgraph Clients["Remote Lab Operators & Target VMs"]
        C1["VAPT Operator 1<br/>10.8.0.2"]
        C2["VAPT Operator 2<br/>10.8.0.3"]
        C3["Isolated Target Lab VM<br/>10.8.1.4"]
    end

    subgraph Gateway["VPNX OpenVPN Gateway"]
        TUN["tun0<br/>10.8.0.1"]
        PKI["Easy-RSA 3 PKI<br/>AES-256-GCM + tls-crypt"]
        FW["iptables<br/>NAT & Per-Room Isolation"]
    end

    C1 <== "TLS VPN Tunnel (UDP 1194)" ==> TUN
    C2 <== "TLS VPN Tunnel (UDP 1194)" ==> TUN
    C3 <== "TLS VPN Tunnel (UDP 1194)" ==> TUN

    TUN <--> FW
    PKI --> TUN
```

---

## 🎥 Deployment Demonstration & Artifacts

The [sanitized client profile example](poc/sample_client.ovpn) shows the output format. A new demo will document pre-flight checks, provisioning, profile issuance, and isolated connectivity.

---

## ⚖️ License & Security Policy

Distributed under the MIT License. Developed exclusively for private cybersecurity laboratories, isolated VAPT testing environments, and authorized infrastructure setups.

**Author:** Prince Gaur ([LinkedIn](https://www.linkedin.com/in/mr-n1ck/) · [GitHub](https://github.com/Mr-N1ck))
