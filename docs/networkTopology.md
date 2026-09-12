
# Network Topology

## Overview

Krakoa-Labs runs on a 4-node Proxmox cluster connected through a single managed
switch, with the internet provided by a GL.iNet travel router. A virtualized
OPNsense firewall (running as a VM on Node 1) governs all traffic between the
lab's VLAN zones. The cluster's own management traffic runs untagged on VLAN 1;
all lab zones ride tagged VLANs on top of the same cabling.

## Physical Layout

```
                 INTERNET
                    │
                    │  (building WiFi → wired uplink)
            ┌───────────────┐
            │  GL.iNet       │  BERRY AX
            │  192.168.8.1   │  hands out 192.168.8.x via DHCP
            └───────────────┘
                    │  Port 1 (untagged VLAN 1 only)
            ┌────────────────────────────────────┐
            │   NETGEAR GS308EP (managed switch) │
            │   Advanced 802.1Q VLAN mode        │
            │   192.168.8.x (fixed)              │
            └────────────────────────────────────┘
              │P2     │P3      │P4      │P5
              │       │        │        │
           ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
           │ PVE1 │ │ PVE2 │ │ PVE3 │ │ PVE4 │
           │ .11  │ │ .12  │ │ .13  │ │ .14  │
           └──────┘ └──────┘ └──────┘ └──────┘
            (OPNsense                  (future
             + jump box)                Gotham home)
```

All four nodes are Lenovo ThinkCentre M720q Tiny units (i5-8500T, 32GB RAM,
single onboard NIC). Each connects to the switch with one Cat6 cable. The
single-NIC design means each node port is a trunk carrying both untagged
management (VLAN 1) and the tagged lab VLANs.

## Traffic Path Examples

**A VM joining a zone (e.g. an Assistants VM on Node 4):**

```
VM (tagged VLAN 10)
  → Node 4 NIC → out switch port 5 (tagged 10)
  → switch (knows VLAN 10) forwards to port 2 (tagged 10)
  → Node 1 → vmbr0 (VLAN-aware) → OPNsense reads tag 10
  → OPNsense Assistants interface (10.10.10.1) applies rules
```

**A zone reaching the internet (e.g. Edge):**

```
Edge VM (tagged VLAN 60)
  → OPNsense (sorts VLAN 60, applies rules)
  → OPNsense WAN interface (untagged, 192.168.8.x)
  → GL.iNet → internet
```

The GL.iNet never sees lab VLAN tags — OPNsense translates all outbound traffic
to plain untagged 192.168.8.x before it reaches the uplink.

## Proxmox Bridges

A bridge is a virtual switch inside each node.

| Bridge | Bound to | VLAN aware | Purpose |
|--------|----------|------------|---------|
| vmbr0  | nic0 (physical port) | Yes | Carries node management + all VLAN traffic to the switch. The only bridge with a physical path out. |
| vmbr1  | nothing (no NIC) | Yes | Legacy/orphan. Originally held OPNsense's LAN; retired once OPNsense moved to vmbr0. Left in place, unused. |

For VLANs to span nodes, **both** the switch (Advanced 802.1Q, VLANs defined)
**and** the bridge (VLAN aware) must understand tags. A VM joins a zone by
setting its NIC to `bridge=vmbr0, tag=<vlan>`.

## Management Plane

- Cluster management + Proxmox Web UI run on **untagged VLAN 1** (192.168.8.x),
  gateway = GL.iNet (192.168.8.1).
- This is the cluster lifeline and is never tagged — it must stay untagged on
  every node port or the cluster loses contact with itself.
- OPNsense is reached via a Mint jump box (VM 101) placed on the Management
  VLAN (10.10.40.x), browsing to the OPNsense Management interface.

## Hardware Reference

| Device | Model | Role |
|--------|-------|------|
| Nodes ×4 | Lenovo ThinkCentre M720q Tiny | Proxmox cluster |
| Switch | Netgear GS308EP (8-port, managed, PoE) | VLAN segmentation |
| Router | GL.iNet (BERRY AX) | Internet uplink, DHCP for 192.168.8.x |
| UPS | CyberPower SL950U | Clean shutdowns |

## Remote Access — Tailscale

**Topology:** Subnet router (not full mesh) — OPNsense advertises lab subnets; clients reach them without Tailscale installed on every VM.

| Device       | Tailscale IP     | Role                          |
|--------------|-------------------|-------------------------------|
| opnsense     | 100.x.x.x (redacted) | Subnet router (advertises routes) |
| admin phone  | 100.x.x.x (redacted) | Client                        |
| admin laptop | 100.x.x.x (redacted) | Client                     |

**Approved subnet routes (on opnsense):**
- `10.10.0.0/16`  (covers all lab VLANs — Assistants, SOC, Gotham, Mgmt, Inference, Edge)
- `192.168.8.0/24` (home LAN / GL.iNet range)

**Client-side requirement (Linux only):**
Linux does not auto-accept advertised routes. Must bring Tailscale up with:
 sudo tailscale up --accept-routes
