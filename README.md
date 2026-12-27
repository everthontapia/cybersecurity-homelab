# Cybersecurity Homelab

A personal virtual lab where I practice IT security from the ground up, with a **Blue Team / SOC** focus: building the environment, hardening systems, simulating common attacks against my own machines, and detecting them.

> **Status:** Phase 0 (lab setup) completed in December 2026. The lab is built and documented phase by phase as I learn. Everything here runs on my own isolated virtual machines.

## Lab environment

| Component | Details |
|---|---|
| **Host** | Windows laptop, 32 GB RAM |
| **Hypervisor** | Oracle VirtualBox 7.2 |
| **Storage** | External hard drive for the Kali, Ubuntu and Metasploitable VMs |
| **Planned network** | VirtualBox NAT Network "LabNet", `10.10.10.0/24`, static IPs (domain controller and client connected; Ubuntu and Kali join in Phase 1) |

| Virtual machine | Role | Status |
|---|---|---|
| Kali Linux | Attacker machine (scanning, brute force) | Ready |
| Ubuntu | Target to harden and monitor | Ready |
| Metasploitable | Intentionally vulnerable target | Isolated (internal network only) |
| Windows Server 2025 (evaluation) | Domain controller (Active Directory) | Planned |
| Windows 11 Enterprise (evaluation) | Domain-joined client | Ready |
| Wazuh server | SIEM | Planned |

## Roadmap

| Phase | Topic | Status |
|---|---|---|
| 0 | Lab setup: storage, updates, snapshots | ✅ Done |
| 1 | LabNet network with static IPs | Planned |
| 2 | Ubuntu hardening | Planned |
| 3 | Network scanning with nmap (before and after hardening) | Planned |
| 4 | SSH brute force with Hydra, detection with `auth.log` and Fail2ban | Planned |
| 5 | Vulnerability assessment on Metasploitable / DVWA, with report | Planned |
| 6 | Wazuh SIEM: agents, alerts and detection | Planned |
| 7 | Active Directory security: attacks and detection | Planned |

Active Directory administration (users, groups, permissions, GPO) is covered in a separate help desk project.

## Phase 0: Lab setup

- Moved the Kali, Ubuntu and Metasploitable virtual machines to an external hard drive to free up space on the laptop.
- Isolated Metasploitable on an internal network: a vulnerable machine must never be reachable from the home network or the internet.
- Updated Ubuntu and Kali, and took baseline snapshots after the updates.
- Tested snapshot restore on Ubuntu before relying on it.

**Troubleshooting notes**

- `apt upgrade` on Kali held back 217 packages. Kali is a rolling distribution, and upgrades that need to install or remove packages require `apt full-upgrade`.
- The automatic PostgreSQL cluster upgrade (17 to 18) failed during the Kali update. I checked the clusters with `pg_lsclusters`, removed the old unused clusters with `pg_dropcluster`, created a clean version 18 cluster with `pg_createcluster`, and uninstalled the old server packages. PostgreSQL is used later by the Metasploit Framework.

## Lab rules

- All attacks are run only against my own virtual machines, inside the lab.
- Vulnerable machines are never connected to a bridged network.
- I take a snapshot before every major change.

## Author

**Everthon Tapia**, IT support and cybersecurity student based in Peru. [LinkedIn](https://www.linkedin.com/in/everthon-tapia)
