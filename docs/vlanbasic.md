Management/Cluster uplink (x.x.8.x):

PVE1: x.x.8.11
PVE2: x.x.8.12
PVE3: x.x.8.13
PVE4: x.x.8.14
OPNsense WAN: x.x.8.116
Switch admin: x.x.8.247
GL.iNet: x.x.8.1 (gateway)

Lab VLANs (10.10.x.x):

VLAN 10 (Assistants): x.x.10.0/24, gateway x.x.10.1
VLAN 20 (SOC): x.x.20.0/24, gateway x.x.20.1 ← Wazuh goes here at x.x.20.20
VLAN 30 (Gotham): x.x.30.0/24, gateway x.x.30.1
VLAN 40 (Management): x.x.40.0/24, gateway x.x.40.1
VLAN 50 (Inference): x.x.50.0/24, gateway x.x.50.1
VLAN 60 (Edge): x.x.60.0/24, gateway x.x.60.1

OPNsense IP Static (100) - x.x.8.116/24
Mintbox DHCP (101) - 10.10.40.*/24 
Ollama Static (1000) - 
Openclaw (1001) - x.x.10.10/24
Hermes (1003) - x.x.10.11/24 
Wazuh (3000) - x.x.20.20/24
Tailscale - 100.x.x.x 

