# DNS Security Analysis Lab

## Overview
This repository contains two comprehensive DNS security experiments demonstrating real-world attack vectors and defensive measures in DNS infrastructure. The lab explores DNS Cache Poisoning and DNS Reflection Amplification attacks, providing hands-on experience with both offensive techniques and defensive configurations. Kindly refer to "Lab1-DNS Cache Poisoning" for detailed steps.

## Lab Contents

### 🔥 Experiment 1: DNS Cache Poisoning Attack

**Objective**: Demonstrate how attackers can corrupt DNS cache records to redirect users to malicious sites.

**Key Techniques**:
- DNS protocol analysis and TXID prediction
- BIND9 server configuration manipulation
- Scapy packet crafting for DNS spoofing
- Nginx reverse proxy setup for credential harvesting
- Multi-threaded attack implementation

**Attack Flow**:
1. Configure BIND9 to use fixed query ports
2. Craft forged DNS responses using Scapy
3. Execute TXID collision attacks
4. Set up phishing site with reverse proxy
5. Capture victim credentials transparently

### 💥 Experiment 2: DNS Reflection Amplification Attack 

**Objective**: Show how DNS infrastructure can be abused for DDoS attacks through traffic amplification.

**Key Techniques**:
- DNS ANY query exploitation
- EDNS0 extension manipulation
- Traffic amplification measurement
- Rate limiting defense implementation
- Multi-server attack coordination

**Attack Flow**:
1. Craft DNS ANY queries with spoofed source IP
2. Measure amplification factor (97.33x in lab)
3. Implement rate limiting defenses
4. Compare attack effectiveness with/without protections

## Technical Skills Demonstrated

- **Protocol Analysis**: Deep understanding of DNS header fields and transaction flow
- **Tool Proficiency**: Scapy, Wireshark, BIND9, Nginx, iftop
- **Attack Crafting**: Multi-threaded attacks, packet manipulation, social engineering
- **Defensive Strategies**: Rate limiting, DNSSEC awareness, server hardening
- **Network Monitoring**: Traffic analysis, amplification measurement, attack detection

## Lab Environment

The experiments were conducted in a controlled environment with:
- Attackers hosts running custom Scapy scripts
- BIND9 recursive DNS servers
- Authoritative DNS servers for test domains
- Victim machines with automated query scripts
- Phishing servers with Nginx reverse proxies

## Educational Value

This lab provides practical experience in:
- DNS protocol vulnerabilities and exploitation
- DDoS attack vectors and mitigation strategies
- Web application security through reverse proxy analysis
- Network defense implementation and effectiveness testing
- Ethical hacking methodologies in controlled environments

## Disclaimer

These experiments are for educational purposes only. The techniques demonstrated should only be used in authorized environments for security research and defensive training. Unauthorized use of these methods against systems you don't own or have explicit permission to test is illegal.

## Files Included
- DNS cache poisoning attack scripts
- DNS reflection amplification scripts  
- BIND9 configuration examples
- Nginx reverse proxy configurations
- Lab documentation and analysis