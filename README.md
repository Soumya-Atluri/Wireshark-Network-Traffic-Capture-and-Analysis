# Task : Wireshark Network Traffic Capture and Analysis

## 📋 Description

Captured and analyzed network traffic using Wireshark to understand real-time packet communication. This task focused on identifying common network protocols through packet filtering and inspection and provided practical experience in network traffic analysis and troubleshooting.

## 📡 Protocols Observed

* **TLSv1.2** – Used for encrypted web communication
* **TCP** – Reliable, connection-oriented transport protocol
* **UDP** – Connectionless transport protocol
* **NBNS** – NetBIOS Name Service used for local network name resolution
* **ICMP** – Used for network diagnostics and error reporting
* **ARP** – Used to resolve IP addresses to MAC addresses on the local network

## 🧪 What Was Done

* Installed and launched Wireshark
* Selected the active network interface for packet capture
* Captured network traffic
* Generated network traffic by browsing websites and performing network diagnostic activities
* Applied Wireshark display filters such as:

  * `tcp`
  * `udp`
  * `tls`
  * `arp`
  * `icmp`
* Identified and analyzed different network protocols
* Inspected packet details and communication information
* Saved the captured traffic as a `.pcapng` file
* Documented the observations and findings

## 🔍 Key Observations

### TCP

TCP packets were observed during communication between the local device and remote servers. The capture included TCP traffic associated with port 443.

### UDP

UDP traffic was observed between the local device and remote destinations. The capture also contained UDP-based network traffic associated with port 443.

### TLSv1.2

TLSv1.2 packets were observed during encrypted web communication. The captured traffic included TLS application data associated with HTTPS connections.

### ARP

ARP requests and replies were observed on the local network. These packets demonstrated the process of resolving IP addresses to MAC addresses.

### ICMP

ICMP packets were observed during network diagnostic communication, including destination-unreachable messages present in the capture.

### NBNS

NBNS traffic was observed for local network name-resolution activity.

## 📁 Files Included

* `network-capture.pcapng` – Captured network traffic file
* `README.md` – Task documentation and analysis
* `screenshots/` – Screenshots showing protocol filtering and analysis

## 📸 Evidence

The following screenshots were captured during the analysis:

* `01-capture-overview.png` – Overall Wireshark capture
* `02-tcp.png` – TCP packet filtering
* `03-udp.png` – UDP packet filtering
* `04-tls.png` – TLSv1.2 packet filtering
* `05-arp.png` – ARP request and reply analysis

## 🛡️ Security & Learning

This task provided practical experience in:

* Network packet capture
* Protocol identification
* Wireshark display filters
* Packet inspection
* Network troubleshooting
* TCP/IP communication
* Encrypted traffic analysis
* Local network protocol analysis

## ✅ Outcome

Successfully captured and analyzed network traffic using Wireshark. Multiple protocols including TCP, UDP, TLSv1.2, ARP, NBNS, and ICMP were identified and analyzed using Wireshark display filters.

This task improved practical understanding of network communication, packet inspection, protocol behavior, and basic network troubleshooting.

---

✅ Submitted as part of a cybersecurity internship task.
