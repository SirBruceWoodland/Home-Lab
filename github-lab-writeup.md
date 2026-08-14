# Home Cybersecurity Lab

This is a home lab I built to practice network security, threat detection, and penetration testing in a segmented, controlled environment. The goal was to build something close to what you would find in a real SOC setup, using hardware I already had available.

## Hardware

- Raspberry Pi 5 (ELK stack / SIEM)
- Raspberry Pi 4 (IDS sensor)
- Proxmox host (virtualization)
- MacBook Pro 2017 (attack machine, Kali Linux USB boot)
- Netgear managed switch
- GL-AXT1800 travel router (remote access)
- pfSense firewall (Protectli appliance)

## Network Design

The network is segmented into four VLANs, each serving a distinct purpose. pfSense handles routing between them and enforces firewall rules to keep traffic isolated where it should be.

| VLAN | Subnet | Purpose |
|------|--------|---------|
| 10 | 10.0.10.0/24 | Management (pfSense, Proxmox, switch) |
| 30 | 10.0.30.0/24 | Attack (Kali Linux) |
| 40 | 10.0.40.0/24 | Victim (Metasploitable 2) |
| 60 | 10.0.60.0/24 | Security (SIEM, IDS) |

The attack and victim VLANs are intentionally separated from the rest of the network. The security VLAN has visibility into traffic but is not a target.

## Stack

### pfSense
pfSense runs as the perimeter firewall and internal router. It handles VLAN tagging, DHCP for each segment, and firewall rules between VLANs. Syslog from pfSense ships to the Pi 5 for ingestion into Elasticsearch.

### Raspberry Pi 5 - ELK Stack
The Pi 5 runs Elasticsearch and Kibana and acts as the central log aggregation point for the lab. Filebeat on pfSense and the Pi 4 both forward logs here. Kibana has a custom dashboard set up with panels for log volume over time, top source IPs, destination ports, log severity breakdown, and top log sources.

### Raspberry Pi 4 - Suricata IDS + Filebeat
The Pi 4 runs Suricata in AF-packet mode on eth0, monitoring traffic on the lab network. Suricata rules are managed via suricata-update and HOME_NET is scoped to 10.0.0.0/8 to cover all lab VLANs. Filebeat ships the Suricata EVE JSON logs to Elasticsearch on the Pi 5.

### Proxmox - Metasploitable 2 VM
The Proxmox host runs a Metasploitable 2 VM on VLAN 40. The VM was imported from a VMDK and placed on a VLAN-aware bridge (vmbr0). Metasploitable 2 is intentionally vulnerable by design and serves as the target machine for penetration testing exercises.

### Kali Linux - MacBook 2017
Kali runs as a live USB boot on a 2017 MacBook Pro. The ISO was written to a 32GB USB drive using dd and the machine is connected to VLAN 30 for attack exercises. Using a live image keeps the attack environment clean and reproducible.

## How It Fits Together

The general workflow for a practice session is:

1. Boot Kali on the MacBook and connect to VLAN 30
2. Target the Metasploitable VM at 10.0.40.101 from Kali
3. Suricata on the Pi 4 detects and logs attack activity
4. Logs flow to Elasticsearch via Filebeat
5. Review alerts and traffic patterns in Kibana

This gives a full loop from attack to detection to analysis, which is the main point of the lab.

## Why I Built This

I am working toward a career in cybersecurity and wanted hands-on experience beyond what you can get in a course or a capture-the-flag environment. Building and operating the infrastructure myself means I have to understand every layer, not just the tools running on top of it. Troubleshooting a Suricata config or a VLAN tagging issue teaches you things that a pre-built lab environment does not.

## Still In Progress

- SPAN port configuration on the managed switch so the Pi 4 can see all traffic, not just its own VLAN
- Windows 10 VM in Proxmox for Windows-specific attack scenarios
- GL-AXT1800 VPN setup for remote lab access
