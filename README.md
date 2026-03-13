# Network Traffic Investigation with Wireshark

## Overview

This project demonstrates a basic network traffic investigation using Wireshark on a Linux (Ubuntu) environment.

The goal of the investigation was to capture and analyze live network traffic in order to identify active network protocols, observe packet behavior, and understand how systems communicate over a network.

Network packet analysis is a critical skill used by Security Operations Center (SOC) analysts to investigate suspicious activity, troubleshoot network issues, and detect potential threats.

---

## Objective

The objective of this project was to:

- Capture live network traffic
- Identify common network protocols
- Observe packet communication between hosts
- Practice basic packet analysis techniques
- Document investigation findings

---

## Technologies Used

- **Linux (Ubuntu)**
- **Wireshark**
- **Command Line Interface**
- **Basic Network Analysis Techniques**

---

## Project Structure


network-traffic-investigation
│
├── capture
│ └── network_capture.pcap
│
├── analysis
│ └── findings.txt
│
├── screenshots
│ ├── 01-project-workspace.png
│ ├── 02-wireshark-installed.png
│ ├── 03-network-protocols.png
│ └── 04-investigation-findings.png
│
└── README.md


---

# Investigation Process

## 1. Creating the Investigation Workspace

The first step was to create a structured workspace to organize packet captures, screenshots, and analysis notes.

Commands used:


mkdir network-traffic-investigation
cd network-traffic-investigation

mkdir capture
mkdir screenshots
mkdir analysis


Screenshot:

![Project Workspace](screenshots/01-project-workspace.png)

---

## 2. Installing and Verifying Wireshark

Wireshark was installed to capture and analyze live network packets.

Command used:


sudo apt install wireshark


Wireshark installation was verified using:


wireshark --version


Screenshot:

![Wireshark Installed](screenshots/02-wireshark-installed.png)

---

## 3. Capturing Network Traffic

Wireshark was used to capture live packets from the system’s active network interface.

During the capture process, normal system network activity was observed, including communication with network services and local infrastructure.

The packet capture revealed several common network protocols.

Screenshot:

![Captured Network Protocols](screenshots/03-network-protocols.png)

---

## Observed Protocols

The following protocols were identified during the packet capture:

**ICMPv6**

Used for network diagnostics and connectivity testing.

**DHCP**

Used by systems to automatically obtain an IP address from the network.

**MDNS (Multicast DNS)**

Used for local network service discovery.

These protocols are commonly observed in normal network traffic.

---

## 4. Investigation Findings

After capturing and reviewing the network traffic, the investigation findings were documented in a report.

Command used:


cat findings.txt


Screenshot:

![Investigation Findings](screenshots/04-investigation-findings.png)

---

## Security Assessment

Based on the packet analysis performed during the investigation:

- No suspicious external connections were identified
- Observed traffic was consistent with normal system network activity
- All detected protocols were legitimate and expected

The captured traffic represents standard communication between the host system and the local network environment.

---

## Skills Demonstrated

This project demonstrates several key cybersecurity skills:

- Network traffic analysis
- Packet inspection
- Protocol identification
- Linux command-line usage
- Wireshark packet capture
- Security investigation documentation

These skills are commonly used by analysts working in Security Operations Centers (SOC).

---

## Conclusion

This project demonstrates how Wireshark can be used to capture and analyze live network traffic in a Linux environment.

Understanding how to inspect packets and identify network protocols is an essential skill for cybersecurity professionals performing threat investigations and network monitoring.

Packet analysis allows security analysts to detect suspicious activity, investigate alerts, and gain deeper visibility into how systems communicate across a network.

