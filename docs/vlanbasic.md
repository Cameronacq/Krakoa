Management/Cluster uplink (192.168.8.0/24):

PVE1–PVE4: 192.168.8.x (static)
OPNsense WAN: 192.168.8.x (static)
Switch admin: 192.168.8.x (static)
GL.iNet: 192.168.8.1 (gateway)

Lab VLANs (10.10.x.x):

VLAN 10 (Assistants): 10.10.10.0/24, gateway 10.10.10.1
VLAN 20 (SOC): 10.10.20.0/24, gateway 10.10.20.1 ← Wazuh goes here
VLAN 30 (Gotham): 10.10.30.0/24, gateway 10.10.30.1
VLAN 40 (Management): 10.10.40.0/24, gateway 10.10.40.1
VLAN 50 (Inference): 10.10.50.0/24, gateway 10.10.50.1
VLAN 60 (Edge): 10.10.60.0/24, gateway 10.10.60.1

OPNsense IP Static (100) - 192.168.8.x/24
Mintbox DHCP (101) - 10.10.40.x/24
Ollama Static (1000) - 10.10.50.x/24
Openclaw (1001) - 10.10.10.x/24
Hermes (1003) - 10.10.10.x/24
Wazuh (3000) - 10.10.20.x/24
Tailscale - 100.x.x.x (redacted)

