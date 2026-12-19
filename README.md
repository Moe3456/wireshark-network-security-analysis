# Network Traffic Analysis & Security Investigation with Wireshark

## Project Overview

A hands-on cybersecurity lab designed to develop practical skills in network traffic analysis, protocol inspection, network troubleshooting, firewall validation and threat detection.

The project consists of 11 experiments using a VMware-based virtual lab and offline security packet captures.

## Objectives

- Understand normal network protocol behaviour.
- Analyse packets using Wireshark display filters.
- Diagnose network and application connectivity failures.
- Validate firewall rules and observe their effects on traffic.
- Identify reconnaissance and potential DNS tunneling activity.
- Document technical findings and security recommendations.

## Tools and Technologies

- Wireshark
- Kali Linux
- Windows
- VMware Workstation
- UFW Firewall
- Nginx
- TCP/IP, ICMP, ARP, HTTP, DNS and TLS
- ping, curl, dig and ss

## Lab Architecture

| Device | Interface | IP Address |
|---|---|---|
| Windows Host | VMnet1 (Host-only) | 192.168.197.1 |
| Kali Linux | eth1 (Host-only) | 192.168.197.128 |
| Kali Linux | eth0 (NAT) | 192.168.237.129 |

## Experiments

| No. | Experiment |
|---|---|
| 01 | ICMP Packet Analysis |
| 02 | ARP Resolution |
| 03 | TCP Three-Way Handshake |
| 04 | HTTP Traffic Inspection |
| 05 | DNS Resolution |
| 06 | TLS Encryption Analysis |
| 07 | Web Service Failure Troubleshooting |
| 08 | DNS Failure Troubleshooting |
| 09 | Firewall Configuration and Validation |
| 10 | TCP SYN Scan Investigation |
| 11 | Suspicious DNS Traffic Investigation |

## Key Findings

- Verified host-only network connectivity with zero packet loss.
- Identified normal TCP connection establishment and termination.
- Compared plaintext HTTP traffic with encrypted TLS application data.
- Distinguished connection refusal from silent firewall packet drops.
- Analysed 100 initial TCP SYN probes, with three SYN/ACK and 97 reset responses.
- Identified 27,936 TXT query packets and other indicators consistent with potential DNS tunneling in an offline capture.

## Technical Report

[View the Full Technical Report](reports/Wireshark_Network_Security_Report.pdf)

## Skills Demonstrated

- Network protocol analysis
- Packet capture and filtering
- Network security troubleshooting
- Linux system administration
- Firewall rule validation
- Threat detection and investigation
- Technical documentation

## Disclaimer

All live experiments were conducted in a controlled personal virtual lab. Reconnaissance and suspicious DNS investigations were performed using existing offline training captures. Suspicious traffic indicators do not establish evidence of an actual compromise or data exfiltration.

## References

- [Wireshark Documentation](https://www.wireshark.org/docs/)
- [Nmap and Wireshark Lab](https://github.com/Ryan-Sapone/Nmap-and-Wireshark-Lab)
- [DNS Tunneling Dataset](https://github.com/onetwogleb/dns-tunneling)
