# Security Findings

This document summarises the potential security risks identified during the network reconnaissance and traffic analysis investigation.

## 1. Exposed Network Services
**Observation:** Multiple services were identified running on the target machine through Nmap scanning.

**Potential Risk:** Unnecessary or publicly accessible services can increase the attack surface.

**Recommendation:** Restrict access to required services and close unused ports.

## 2. Outdated Software Versions
**Observation:** Service enumeration revealed older software versions running on the target machine.

**Potential Risk:** Outdated software may contain known vulnerabilities.

**Recommendation:** Regularly update software and apply security patches.

## 3. Information Disclosure
**Observation:** FTP, SSH, MySQL and HTTP responses exposed service identification and version information.

**Potential Risk:** Attackers could use this information to identify potential weaknesses.

**Recommendation:** Minimise unnecessary banner and version disclosure.

## 4. Unencrypted Communication
**Observation:** The FTP service was available for investigation, and network traffic was analysed using Wireshark.

**Potential Risk:** If credentials or other sensitive information are transmitted without encryption, they may be exposed to network interception.

**Recommendation:** Prefer secure alternatives such as SFTP or SSH-based file transfer.

## 5. Network Reconnaissance Activity
**Observation:** TCP SYN and TCP Connect scan traffic was generated and analysed.

**Potential Risk:** Similar scanning activity against a network may indicate reconnaissance by an unauthorised party.

**Recommendation:** Monitor network traffic and investigate unusual connection patterns.

## Scope and Limitation
These findings represent potential security risks based on observations in an isolated lab environment. Successful exploitation or unauthorised access was not demonstrated.
