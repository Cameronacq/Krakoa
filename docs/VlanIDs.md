## VLAN Table
 
| VLAN ID | Name | Subnet | Gateway (OPNsense) | Purpose |
|---------|------|--------|--------------------|---------|
| 1 | Default / Mgmt | 192.168.8.0/24 | 192.168.8.1 (GL.iNet) | **Untagged.** Node management + cluster heartbeat + Proxmox UI. The lifeline — never tag this. |
| 10 | Assistants | 10.10.10.0/24 | 10.10.10.1 | AI assistant agent containers |
| 20 | SecuritySOC | 10.10.20.0/24 | 10.10.20.1 | Wazuh SIEM / monitoring |
| 30 | Gotham | 10.10.30.0/24 | 10.10.30.1 | The attack range — walled off, cannot reach Krakoa |
| 40 | Management | 10.10.40.0/24 | 10.10.40.1 | Lab admin / jump box zone |
| 50 | Inference | 10.10.50.0/24 | 10.10.50.1 | Ollama local model serving |
| 60 | Edge | 10.10.60.0/24 | 10.10.60.1 | Reverse proxy / VPN — only internet-adjacent zone |
 
> Note: VLAN 1 ("Default/Mgmt") and VLAN 40 ("Management") are different things.
> VLAN 1 is the real, untagged network the physical cluster runs on (GL.iNet is
> the gateway). VLAN 40 is a designed admin zone *inside* the lab, tagged like
> the other lab VLANs (OPNsense is the gateway).
 
## Switch Configuration (Netgear GS308EP, Advanced 802.1Q)
 
The switch must have every VLAN explicitly defined or it will not carry tagged
frames. Basic 802.1Q mode ("Trunk = carry ALL") was insufficient because the
switch had no VLAN definitions — trunking a port for undefined VLANs cut off
traffic. Advanced 802.1Q mode allows per-port tagged/untagged control.
 
### Per-Port Membership
 
| Port | Device | VLAN 1 | VLANs 10,20,30,40,50,60 |
|------|--------|--------|--------------------------|
| 1 | GL.iNet (BERRY AX) | Untagged (U) | Exclude (E) |
| 2 | PVE1 | Untagged (U) | Tagged (T) |
| 3 | PVE2 | Untagged (U) | Tagged (T) |
| 4 | PVE3 | Untagged (U) | Tagged (T) |
| 5 | PVE4 | Untagged (U) | Tagged (T) |
| 6–8 | empty | Untagged (U) | Exclude (E) |
 
**The rule for each node port:** VLAN 1 untagged (native management lane) +
VLANs 10–60 tagged (lab traffic). One untagged VLAN + many tagged VLANs on one
cable. The uplink port (1) only needs untagged VLAN 1 — the GL.iNet does not
speak 802.1Q and never sees lab tags.
 
## Proxmox Side
 
Each node's `vmbr0` bridge must be **VLAN aware** so it reads tags coming off
the switch and sorts them to the right VMs. This is the Proxmox-side mirror of
the switch's tagging. A VM joins a zone via `bridge=vmbr0, tag=<vlan>`.
 
## Firewall Rules (per zone)
 
Rules are evaluated top-to-bottom, first match wins. OPNsense is default-deny:
anything not explicitly passed is blocked.
 
### Baseline three-rule stack (most zones)
 
1. **Pass** — `<zone> net → <own subnet>/24` — allow within the zone
2. **Block** — `<zone> net → 10.10.0.0/16` — block all other lab zones
3. **Pass** — `<zone> net → any` — allow internet (omitted for locked-down zones)
### Per-zone notes
 
| Zone | Internet? | Special |
|------|-----------|---------|
| Assistants (10) | Yes | Will add narrow allows to Inference (Ollama) + SOC (logs) when those services exist |
| SecuritySOC (20) | No | Receives logs from other zones (governed by sending zones); does not initiate outbound to lab |
| Gotham (30) | Yes | Hard-blocked from all other lab zones — the wall |
| Management (40) | Yes | Reaches all zones; nothing reaches it (enforced by other zones' /16 blocks) |
| Inference (50) | No | Locked down — serves Ollama, initiates nothing outbound |
| Edge (60) | Yes | Internet-adjacent; inbound NAT/proxy rules added when reverse proxy/VPN deployed |
 
> Cross-zone allow rules (e.g. Assistants → Inference) are only added when the
> target workload actually exists. No service = no rule. This keeps
> default-deny intact and avoids open holes pointing at nothing.
 
## DHCP
 
Served by Dnsmasq in OPNsense. Each lab VLAN has a range of `.100`–`.200`
(e.g. Assistants = 10.10.10.100–10.10.10.200). VLAN 1 (management) DHCP is
handled by the GL.iNet, not OPNsense.
 
## Verification (Module 1)
 
- All four nodes ping the Assistants gateway 10.10.10.1.
- Cross-node same-VLAN ping confirmed: PVE3 VM (10.10.10.104) ↔ PVE2 VM
  (10.10.10.160) on VLAN 10.
- Test VM on PVE4 pulled DHCP lease 10.10.10.170 from OPNsense on PVE1 —
  proving tagged traffic crosses nodes end to end.
- Zone isolation proven: Gotham cannot reach Assistants.
