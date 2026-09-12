Management/Cluster uplink (x.x.8.0/24):

PVE1–PVE4: x.x.8.x (static)
OPNsense WAN: x.x.8.x (static)
Switch admin: x.x.8.x (static)
GL.iNet: x.x.8.1 (gateway)

Lab VLANs (10.10.x.x):

VLAN 10 (Assistants): x.x.10.0/24, gateway x.x.10.1
VLAN 20 (SOC): x.x.20.0/24, gateway x.x.20.1 ← Wazuh goes here
VLAN 30 (Gotham): x.x.30.0/24, gateway x.x.30.1
VLAN 40 (Management): x.x.40.0/24, gateway x.x.40.1
VLAN 50 (Inference): x.x.50.0/24, gateway x.x.50.1
VLAN 60 (Edge): x.x.60.0/24, gateway x.x.60.1

OPNsense IP Static (100) - x.x.8.x/24
Mintbox DHCP (101) - x.x.40.x/24
Ollama Static (1000) - x.x.50.x/24
Openclaw (1001) - x.x.10.x/24
Hermes (1003) - x.x.10.x/24
Wazuh (3000) - x.x.20.x/24
Tailscale - 100.x.x.x (redacted)

