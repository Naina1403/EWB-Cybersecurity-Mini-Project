
# Cybersecurity Mini Project
## Security Assessment – Reconnaissance, Scanning and Vulnerability Analysis

**Submitted by:** Sowmiya  
**Course:** Cybersecurity  
**Batch:** 4  
**Trainer:** Bhanu Prakash  

## Project Overview
This project demonstrates a basic security assessment of a deliberately vulnerable Linux system using Kali Linux and Metasploitable 2 in an isolated VirtualBox lab environment.

The assessment covers passive reconnaissance, host discovery, port scanning, service identification, vulnerability analysis and security recommendations.

## Objectives
- Perform passive reconnaissance.
- Identify live hosts and open ports.
- Detect running services and versions.
- Identify potential security weaknesses.
- Research publicly documented vulnerabilities.
- Recommend security improvements.

## Tools and Technologies
- Kali Linux
- Metasploitable 2
- Oracle VirtualBox
- Nmap
- WHOIS
- dig / nslookup
- WhatWeb
- Nikto
- SearchSploit

## Project Methodology
1. Lab environment setup.
2. Passive reconnaissance.
3. Host discovery.
4. TCP port scanning.
5. Service and version detection.
6. Vulnerability analysis.
7. Security recommendations.
8. Documentation and reporting.

## Key Findings
The assessment identified 30 open TCP ports on the lab target.

Major observations included:
- Anonymous FTP access.
- Broad NFS export configuration.
- Telnet service availability.
- Port 1524 root-shell listener identification.
- Outdated Apache and PHP versions.
- Samba configuration concerns.

These findings represent observed exposures and potential risks. No exploitation was performed.

## Lab Environment
- Attacker: Kali Linux
- Target: Metasploitable 2
- Network: VirtualBox Host-Only
- Target IP: 192.168.56.103

## Safety and Ethical Considerations
All active scanning was restricted to the authorised, isolated Metasploitable 2 lab environment. No unauthorised systems were tested. No exploitation or password brute forcing was performed.

## Project Deliverables
- Completed Security Assessment Report (PDF)
- Practical screenshots included in the report
- Nmap scanning results
- Service and version detection results
- Vulnerability analysis
- Security recommendations

## Project Evidence

The practical screenshots captured during the cybersecurity assessment are available below:

[View Project Screenshots](Report/Screenshots/)


  ## Project Report

[View Cybersecurity Mini Project Report](EWB_Sowmiya_MiniProject.pdf)

## Project Status
Completed – December 2026.

## Conclusion
This project provided practical experience in network reconnaissance, port scanning, service detection and vulnerability assessment. It also helped develop an understanding of common security misconfigurations and their remediation.

