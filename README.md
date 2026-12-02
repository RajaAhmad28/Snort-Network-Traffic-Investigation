# Snort Log Investigation & Network Forensics Using Wireshark

## Project Overview
This project involves investigating a network capture file named `snort.log.1425572414` using Wireshark as part of hands-on cybersecurity training with Edversity.

The objective was to analyze network traffic, examine communication between internal and external hosts, identify unusual activity, and document findings using packet-level evidence.

## Tools Used
- Wireshark
- Snort Log File
- Network Protocol Analysis
- Wireshark Display Filters

## Investigation Details
- **Capture File:** snort.log.1425572414
- **File Size:** 10.55 MB
- **Total Packets:** 15,444
- **Capture Duration:** Approximately 7 hours, 40 minutes
- **Primary Tool:** Wireshark

## Investigation Methodology

### 1. Protocol Analysis
Used Wireshark's Protocol Hierarchy feature to examine network protocols and packet distribution.

Protocols examined:
- IPv4
- TCP
- UDP
- IGMP
- ARP
- IPv6

### 2. IP Address & Traffic Analysis
Used Endpoints and Conversations to identify internal and external hosts and examine their communication patterns.

Key observations:
- Identified internal hosts: `192.168.0.2` and `192.168.0.51`.
- Examined communication with external IP addresses.
- Identified a major conversation involving approximately 6.25 MB of traffic.

### 3. Network Traffic Investigation
Applied Wireshark display filters to investigate network activity:

```text
dns
http
tcp.flags.syn == 1 && tcp.flags.ack == 0
tcp.flags.reset == 1
ip.addr == 192.168.0.2
ip.addr == 192.168.0.51
```

### 4. Key Findings
- Observed DNS requests related to Google Safe Browsing.
- Examined HTTP POST and GET requests.
- Investigated HTTP 200 OK# Snort-Network-Traffic-Investigation
