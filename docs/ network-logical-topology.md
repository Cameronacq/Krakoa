# Network Logical Design

## Physical Hardware
| Device | Role |
|--------|------|
| Node 1 | Core services + Carmichael |
| Node 2 | Associate agents + Ollama |
| Node 3 | Wazuh SIEM |
| Node 4 | Gotham range |
| TP-Link TL-SG108PE | Managed switch — builds the VLAN zones |
| GL.iNet travel router | WiFi to wired uplink — 192.168.8.x |
| CyberPower SL950U | UPS — clean shutdowns |
| Lenovo X1 Carbon | Admin workstation — SSH + Proxmox UI only |
| Raspberry Pi 4 8GB | OpenClaw host — Assistants VLAN |

## Network Zones
| VLAN | Zone | Contains | Internet |
|------|------|----------|---------|
| 40 | Management | Proxmox UIs, Git, Vault | Reaches all, nothing reaches it |
| 10 | Assistants | Carmichael + associates | No |
| 50 | Inference | Ollama | No |
| 20 | SOC | Wazuh SIEM | No |
| 60 | Edge | Reverse proxy, WireGuard | Yes |
| 30 | Gotham | Entire cyber range | Walled off |

## Addressing
- GL.iNet uplink: 192.168.8.x
- Admin plane: 192.168.1.0/24
- Lab LAN: 10.10.0.0/24

## Inter-Zone Rules
- Management reaches all zones
- Nothing reaches Management
- Gotham cannot reach any Krakoa zone
- Default-deny everywhere else
- OpenClaw is the only component with internet access
