# Krakoa-Lab

> **This is my home lab** (Proxmox, OPNsense, Wazuh). My FortiGate work is in a separate enterprise lab.

- This is my first attempt at a homelab. 
The goal of this lab is to deepen my understanding of networking, systems administration, and cybersecurity. As well as prove my hands-on skills, not just certifications. 
## Krakoa: 
- 3 nodes are dedicated to this portion of the lab. 
- Vlans separating Vms based on tasks and goals of each vlan. 
- Some are AI Agents to do daily tasks. SIEM Logging and Networking skills. 
## Gotham:
- 1 node dedicated to become a safe place to learn and experiment for red team and blue team activities. Break it and restart. 

## Hardware: 
- 4x Lenovo ThinkCentre M720q Tiny 32gb DDR4, 1 Tb NVMe SSD
- Raspberry pi 4 8gb, 2tb SanDisk SSD
- Netgear GS308EP 8-port managed switch (PoE, Advanced 802.1Q)
- GL.iNet travel router 
- Cyber power SL950U UPS
- Lenovo Carbon X1 - admin access

> Planned upgrade: consolidating onto a single Minisforum MS-S1 Max (128GB) — see [Overview](docs/Overview.md#hardware-research--why-ms-s1-max) for the hardware research.

## Software:
- Proxmox VE
- OPNsense
- Openclaw
- Ollama
- Tailscale 
- Caddy
- Claude
- Wazuh 
- Wiregaurd 

## Build Progress
- Module 1 — Cluster + Network
- Module 2 — Agents Online
- Module 3 — Watchtower
- Module 4 — Gotham + AD
- Module 5 — The Fight
- Module 6 — Adversarial AI
- Module 7 — Harden

## Docs
- [Overview](docs/Overview.md) — full project summary: hardware research, agent registry, workflow, security boundaries
- [Network Topology](docs/networkTopology.md)
- [VLAN IDs](docs/VlanIDs.md) / [VLAN Basics](docs/vlanbasic.md)
- [Build Logs](docs/Build_Logs.md) — day-by-day build journal
- [Krakoa_Labs_Status.pdf](Krakoa_Labs_Status.pdf) — status snapshot
