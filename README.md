# SOC-L1-Homelab-Splunk
End-to-end SOC home lab | Attack simulation &amp; threat detection using Splunk SIEM, Sysmon, Metasploit
# SOC L1 Home Lab — Attack Detection Using Splunk SIEM

## Overview
End-to-end SOC home lab simulating a real attack chain and detecting every step using Splunk SIEM and Sysmon — built on 8GB RAM with a pirated Arabic Windows 7 ISO.

## Lab Environment
| Role | System |
|------|--------|
| Attacker | Kali Linux 2026.1 |
| Victim | Windows 7 (Arabic ISO) |
| SIEM Console | Ubuntu + Splunk Enterprise |

## Tools Used
**Attacker Side:** Nmap, Metasploit, msfvenom  
**Defender Side:** Splunk Enterprise, Sysmon, Universal Forwarder

## Attack Chain
1. Reconnaissance — discovered exposed Splunk REST API on port 8089
2. Vulnerability discovery — critical misconfiguration identified
3. Payload creation — reverse TCP shell via msfvenom
4. Attack execution — meterpreter shell established
5. Post exploitation — persistent backdoor with admin privileges

## Detection Results
| EventCode | Description |
|-----------|-------------|
| Sysmon 1 | Process creation — pain.exe detected |
| 4720 | New user account created |
| 4732 | Member added to Administrators group |
| 4672 | Admin logon detected |
| 4624 | Successful login |

## Real World Challenge
Only available Windows ISO was entirely in Arabic. Adapted by using Google Lens for translation and shifting analysis to universal identifiers — EventCodes, SIDs, IP addresses, timestamps.

> "Effective threat detection relies on log structure and field values, not display language."

## Key Findings & Remediation
- Restricted Splunk port 8089 to localhost only
- Identified need for AV/EDR solution
- Documented critical EventCodes for SOC monitoring

## Author
**Sayantan Sardar**  
BSc Digital Forensics | TryHackMe SOC Analyst Path  
Open to SOC Analyst L1 opportunities
