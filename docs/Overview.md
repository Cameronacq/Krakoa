## Project Summary

Krakoa is a self-contained homelab that simulates a small corporate office running entirely on a private LAN. Ten virtual machines run on a single physical server, each hosting an autonomous AI agent with a unique identity and job function. A manager agent (Carmichael) orchestrates all activity using Claude Sonnet 4.6 via the Anthropic API. Associate agents execute tasks using local LLMs served by Ollama. An adversarial agent (Victor von Doom) continuously tests the security of the environment. The administrator (Cameron) connects exclusively via SSH and Proxmox Web UI from a ThinkPad.

All traffic stays on the local area network. No VM has direct internet access. Only OpenClaw (Carmichael) has web access for external data retrieval.

---

## Goals

- **Cybersecurity Training** — Operate a continuous attack-defense cycle with automated red team activity, real-time monitoring, and incident response documentation.
- **AI Agent Research** — Deploy autonomous LLM-powered agents that make independent decisions, perform real tasks, and communicate inside isolated virtual machines.
- **Portfolio / Resume** — Document the full architecture on GitHub with configs, network diagrams, and incident write-ups as a professional artifact.

---

## Hardware

### Primary Server — Minisforum MS-S1 Max

|Spec|Detail|
|---|---|
|CPU|AMD Ryzen AI Max+ 395 — 16 cores, 32 threads, up to 5.1GHz|
|RAM|128GB LPDDR5x-8000 (soldered, unified memory)|
|GPU|Radeon 8060S iGPU — up to 96GB allocatable as VRAM|
|Storage|2x M.2 NVMe (one PCIe 4.0 x4, one PCIe 4.0 x1)|
|Networking|Dual 10GbE LAN, WiFi 7, Bluetooth 5.4|
|USB|2x USB4 40Gbps (front), 2x USB4 V2 80Gbps (rear)|
|PSU|320W internal — no external brick|
|Cluster|Cascade power-on header for multi-node clustering|
|Noise|Quiet mode available — 6 heatpipes, dual fans|
|TDP|160W peak, 130W sustained|
|Operation|Always on — 24/7|
|Price|~$2,919 (as of March 2026)|
|Status|Out of stock — awaiting restock|

### Admin Workstation — Lenovo ThinkPad X1 Carbon Gen 10

|Spec|Detail|
|---|---|
|RAM|32GB|
|Role|SSH + Proxmox Web UI access only|
|Network|Not a member of the simulated network|

---

## Hardware Research — Why MS-S1 Max

### The Core Requirement

The project needs 128GB RAM minimum. 10 VMs at ~8GB each = 80GB, plus Ollama LLM inference at ~20GB, plus Proxmox overhead at ~4GB = ~104GB minimum. 128GB is the floor.

The Ryzen AI Max+ 395 is the only chip that provides 128GB unified memory usable as both system RAM and VRAM for LLM inference. All serious candidates use this chip.

### The RAM Crisis (March 2026)

DRAM prices are up ~400% from 2025 lows. Every 128GB Ryzen AI Max+ 395 machine now costs $2,400–$3,200 regardless of brand. SK Hynix stated publicly the DRAM crisis may last until 2028. Google's TurboQuant algorithm (announced March 25, 2026) caused a short-term stock dip in memory manufacturers and minor consumer price softening on DDR5 kits, but analysts called it "evolutionary, not revolutionary" and it does not change the structural shortage.

### Machines Evaluated

|Device|Price|Verdict|
|---|---|---|
|Minisforum MS-S1 Max 128GB|~$2,919|**Selected** — best I/O (dual 10GbE, USB4 V2 80Gbps), cluster support, proven reviews, out of stock|
|Framework Desktop 128GB|~$3,489 (configured)|Strong alternative — modular, Linux-first, Noctua cooling, in stock. $570 more than MS-S1 Max. No 10GbE, no clustering.|
|Corsair AI Workstation 300 128GB|~$2,299|In stock, cheaper. WiFi 6E (not 7), 2.5GbE only (not 10GbE), no cluster support. Same chip.|
|HP Z2 Mini G1a 128GB|~$3,342–3,856|PRO chip with ECC, WiFi 7, Thunderbolt 4, ISV certified, MIL-STD 810H. Most expensive. 2.5GbE only. No clustering.|
|Beelink GTR9 Pro 128GB|~$3,000+|Was $1,500–2,000 at launch, price inflated due to RAM crisis. Eliminated — too expensive at current pricing.|
|GMKtec EVO-X2 128GB|~$1,499–1,799|High Amazon return rate, reliability concerns. Eliminated.|
|Acemagic M1A Pro+ 128GB|~$2,499|Cube form factor, newer brand, less proven for 24/7.|
|Lenovo ThinkCentre Neo Ultra Gen 2|~$2,149|RTX 5060 with only 8GB VRAM — too small for LLM work. Eliminated.|
|Lenovo ThinkStation P3 Tiny Gen 2|~$1,369|RTX A1000 8GB VRAM — same problem. Eliminated.|
|ASUS ROG Flow Z13 128GB|~$2,799|Laptop — same chip, built-in battery, but not a mini PC form factor.|
|Mac Mini / Mac Studio|$599–$3,999|Apple Silicon is ARM — Proxmox does not run on it. x86 VMs not supported. Eliminated.|
|Minisforum MS-A2 (Ryzen 9 9955HX)|~$870 barebones|96GB max DDR5, upgradeable. Great for VMs but no iGPU VRAM for LLMs without the 3080 workstation (which was lost). Eliminated.|

### DIY Option

The Ryzen AI Max+ 395 is a mobile chip — it does not exist as a standalone desktop CPU. Cannot be bought separately. The Minisforum BD395i MAX is a Mini-ITX motherboard with the chip soldered on (CPU + 128GB RAM included), announced at CES 2026, expected mid-2026. No pricing yet. Would require adding a case, cooler, PSU, and SSD.

### Final Decision

MS-S1 Max. Set stock alerts at minisforum.com, Amazon, and Micro Center. Save to $2,920. Buy immediately when available.

---

## Software

|Software|Role|Runs On|
|---|---|---|
|Proxmox VE|Type-1 hypervisor — bare metal, manages all 10 VMs|MS-S1 Max|
|Ollama|Local LLM inference engine — serves all agent requests|MS-S1 Max|
|OpenClaw|Multi-agent orchestrator — routes tasks between Carmichael and associate agents|MS-S1 Max|

### Key Details

- Carmichael uses **Claude Sonnet 4.6 via Anthropic API** — the only component with an API key.
- Associate agents use **local LLMs via Ollama** — candidates include Gemma 4, Llama 4 Scout, and Qwen. Final model-per-agent assignments TBD.
- OpenClaw is the **sole component with web access** for external data retrieval.
- All other VMs are **LAN-only** with no internet access.

---

## Workflow — Manager-Associate Model

Krakoa operates on a manager-associate model. Carmichael is the manager. All other agents are associates.

### Task Execution Flow

1. **Administrator** — Issues a request or a scheduled trigger fires. All input enters through Carmichael.
2. **Carmichael (Claude Sonnet 4.6)** — Interprets the request, determines which associate is responsible, formulates a task directive.
3. **OpenClaw** — Routes the directive from Carmichael to the target agent's VM over the internal LAN.
4. **Associate Agent VM (Local LLM via Ollama)** — Receives the directive, executes the task, returns the result.
5. **Carmichael** — Receives the result, validates or refines it, delivers the final output to the administrator.

### API Key Management

Carmichael holds the sole Anthropic API key. No associate agent has direct access to external APIs. All outbound API calls are made exclusively by Carmichael. Associate agents operate entirely on local inference with zero cloud dependency.

---

## Agent Registry

|VM|Agent Name|Role|LLM|Description|
|---|---|---|---|---|
|1|Carmichael|Manager + Personal|Claude Sonnet 4.6 (Anthropic API)|Orchestrator. Delegates all tasks. Manages OpenClaw config via home-of-carmichael. Also serves as personal assistant.|
|2|Josh Allen|Sports News|TBD (local)|NFL and Buffalo Bills coverage. Scores, roster moves, game analysis, team updates.|
|3|Jordan Belfort|Finance & Trading|TBD (local)|Cryptocurrency and stock markets. Positions, trends, trade analysis.|
|4|J. Jonah Jameson|Cybersecurity News|TBD (local)|CVEs, data breaches, APT activity, industry developments.|
|5|Kelda|IT Practitioner|TBD (local)|Snort rules, Linux admin, subnetting, hardening, lab configs.|
|6|Chthon|Career Development|TBD (local)|Job search, resumes, application tracking, interview prep.|
|7|Goom|Overflow & Experimental|TBD (local)|Anything that doesn't fit other agents. Testing ground.|
|8|Victor von Doom|Red Team Attacker|TBD (local)|Adversarial agent on Parrot OS. Automated scanning and exploitation against VMs 1–7 on admin-defined schedule.|
|9|—|Reserved|—|Future expansion.|
|10|—|Reserved|—|Future expansion.|

---

## Network Architecture

|Network|Bridge|CIDR|Who Uses It|Internet|
|---|---|---|---|---|
|Admin|vmbr0|192.168.1.0/24|Proxmox host, ThinkPad SSH|Yes — admin only|
|Corp LAN|vmbr1|10.10.0.0/24|All agent VMs, Ollama|No — isolated|

- No VM has direct internet access.
- OpenClaw (Carmichael) is the sole component with web access.
- Administrator connects via SSH and Proxmox Web UI from the ThinkPad.
- Victor von Doom (red team) operates on an administrator-controlled schedule and targets only internal VMs.

---

## My Role

Network administrator. I provision virtual machines, assign tasks to agents, set access policies, and monitor the environment. I connect via SSH and Proxmox Web UI from the ThinkPad. I have full control over every machine. Agents operate independently once assigned their roles, but I can intervene, reconfigure, or shut down any VM at any time.

---

## LLM Performance Reference (Ryzen AI Max+ 395, 128GB)

|Model|Parameters|RAM Needed|Speed|Notes|
|---|---|---|---|---|
|Llama 3.1 8B|8B|~5GB Q4|~45–60 tok/s|Lightweight agents|
|Mistral Small 24B|24B|~14GB Q4|~25–30 tok/s|Fast, capable|
|Qwen 3 32B|32B|~20GB Q4|~15–20 tok/s|Strong reasoning, good at code|
|Llama 4 Scout 109B|109B (17B active MoE)|~20GB loaded|~40–60 tok/s|Best balance — MoE architecture|
|DeepSeek R1 70B|70B|~40GB Q4|~5–9 tok/s|Deepest reasoning — heavy|
|GPT-OSS 120B|120B MoE|~40GB loaded|~31 tok/s|MoE — fast for size|

Ollama loads one model at a time by default. With 128GB you can keep two models loaded simultaneously and switch between them.

---

## Project Phases

- **Phase 0 — Planning** — Hardware selected, VM layout designed, software stack chosen, agent registry defined.
- **Phase 1 — Infrastructure** — Install Proxmox on bare metal. Configure virtual bridges. Create base VM templates. Establish SSH access. Deploy directory services.
- **Phase 2 — Agent Deployment** — Deploy Ollama. Install OpenClaw. Bring each agent VM online. Configure personas, tool access, and task queues. Run first agent loop.
- **Phase 3 — Security Operations** — Deploy SIEM monitoring. Activate Victor von Doom. Configure attack schedules. Validate end-to-end alert pipeline.
- **Phase 4 — Documentation** — Publish GitHub repo. Write incident reports. Create network diagrams. Finalize as portfolio artifact.

---

## Security Boundaries

- Only Carmichael holds API credentials.
- No associate agent can reach the internet.
- OpenClaw is the sole component with web access.
- Victor von Doom operates on an administrator-controlled schedule targeting only internal VMs.
- All traffic remains on the local area network.
- The administrator connects exclusively via SSH and Proxmox Web UI.

---

## Resume Line

> "Designed and operated Krakoa — a 10-node autonomous adversarial simulation environment running on Proxmox VE with LLM-powered agent personas, continuous red team attack cycles, and real-time monitoring. Documented incident response workflows and published full architecture on GitHub."

---

## Documents Created

- `Krakoa_Overview.docx` — Single-page hardware/software/VM/goals overview (CISO-grade)
- `Krakoa_Workflow.docx` — Workflow architecture and agent registry (CISO-grade)
- `Krakoa_Workflow.html` — Visual interactive version of the workflow document

---

## Tags

#krakoa #homelab #proxmox #ollama #openclaw #agents #cybersecurity #AI #portfolio