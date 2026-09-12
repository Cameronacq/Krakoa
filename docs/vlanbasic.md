Management/Cluster uplink (192.168.8.x):

PVE1: 192.168.8.11
PVE2: 192.168.8.12
PVE3: 192.168.8.13
PVE4: 192.168.8.14
OPNsense WAN: 192.168.8.116
Switch admin: 192.168.8.247
GL.iNet: 192.168.8.1 (gateway)

Lab VLANs (10.10.x.x):

VLAN 10 (Assistants): 10.10.10.0/24, gateway 10.10.10.1
VLAN 20 (SOC): 10.10.20.0/24, gateway 10.10.20.1 ← Wazuh goes here at 10.10.20.20
VLAN 30 (Gotham): 10.10.30.0/24, gateway 10.10.30.1
VLAN 40 (Management): 10.10.40.0/24, gateway 10.10.40.1
VLAN 50 (Inference): 10.10.50.0/24, gateway 10.10.50.1
VLAN 60 (Edge): 10.10.60.0/24, gateway 10.10.60.1

OPNsense IP Static (100) - 192.168.8.116/24
Mintbox DHCP (101) - 10.10.40.*/24 
Ollama Static (1000) - 
Openclaw (1001) - 10.10.10.10/24
Hermes (1003) - 10.10.10.11/24 
Wazuh (3000) - 10.10.20.20/24
Tailscale - 100.104.43.106 

