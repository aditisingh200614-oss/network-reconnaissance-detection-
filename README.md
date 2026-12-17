# Network Reconnaissance Detection & Investigation

## Project Overview
This project investigates network reconnaissance and traffic analysis in an isolated virtual lab environment using Kali Linux and Metasploitable 2.

Nmap was used to identify active services, open ports and software versions. Wireshark was used to capture and analyse network traffic to understand TCP communication and identify scan-like activity.

## Lab Environment

| Machine | Role | IP Address |
|---|---|---|
| Kali Linux | Testing machine | 192.168.56.102 |
| Metasploitable 2 | Target machine | 192.168.56.101 |

**Network:** VirtualBox Host-Only Network

## Tools Used
- Kali Linux
- Metasploitable 2
- Nmap
- Wireshark
- Netcat
- cURL
- Oracle VirtualBox

## Investigation Performed
- TCP SYN scanning and TCP Connect scanning
- Identification of open, closed and filtered ports
- Nmap service and version detection
- TCP three-way handshake analysis
- TCP connection termination analysis
- Wireshark analysis of scan-like traffic
- Service banner and HTTP header inspection
- Security risk assessment and defensive recommendations

## Key Findings
- Identified exposed services and their software versions.
- Observed TCP SYN, SYN-ACK and RST-ACK responses.
- Analysed how firewall filtering affects network communication.
- Identified information disclosed through FTP, SSH, MySQL and HTTP services.
- Evaluated potential risks associated with unencrypted communication, outdated software and exposed services.

## Defensive Recommendations
- Replace unencrypted protocols with secure alternatives.
- Keep software and services updated.
- Restrict access to unnecessary exposed ports.
- Apply firewall rules and network access controls.
- Monitor network traffic for suspicious scanning activity.

## Project Report
The detailed project report and supporting screenshots will be available in this repository.

## Scope and Disclaimer
This investigation was conducted in an isolated virtual lab using an intentionally vulnerable target machine. It was performed for educational purposes. Actual exploitation and unauthorised access were not established.
## Project Documentation

- [Detailed Project Report](Network_Reconnaissance_Report.pdf)
- [Lab Setup Evidence](Evidence/01-Lab-Setup/)
- [Nmap Scanning Evidence](Evidence/02-Nmap-Scans/)
- [Wireshark Analysis Evidence](Evidence/03-Wireshark-Analysis/)
- [Service Enumeration Evidence](Evidence/04-Service-Enumeration/)
- [Security Findings](Evidence/05-Security-Findings/findings-summary.md)

## Project Status

Completed – December 2026.
