# Network-Based Threat Detection using Wazuh SIEM

## Overview

This project focuses on detecting and analyzing network-based threats using Wazuh SIEM in a controlled SOC lab environment.

Covered attack indicators:

- ARP Spoofing / ARP Cache Poisoning
- Man-in-the-Middle Activity
- Cleartext Credential Exposure
- DNS Spoofing / DNS Poisoning
- Attack-Chain Correlation

A simulated network attack log file was uploaded through a Windows 10 Wazuh Agent. Custom Wazuh rules were created to detect the attack indicators and generate alerts in Wazuh Discover.

## Lab Environment

- Wazuh SIEM Server
- Windows 10 Client
- Wazuh Agent
- Simulated network attack log file
- Custom Wazuh rules
- Wazuh Dashboard / Discover

## Log Source

`C:\soc-lab\soc_network_attacks_simulated.log`

## Custom Wazuh Rules

| Rule ID | Detection |
|---|---|
| 100810 | ARP cache poisoning activity detected |
| 100811 | Adversary-in-the-middle activity detected |
| 100812 | Possible cleartext credential exposure during MITM |
| 100813 | DNS spoofing or DNS poisoning activity detected |
| 100815 | Multiple network intrusion indicators detected from the same attack chain |

## Key Findings

- Wazuh successfully ingested the simulated network attack log file.
- Custom rules detected ARP spoofing, MITM activity, DNS spoofing, and attack-chain indicators.
- ARP spoofing logs showed suspicious gateway MAC address changes.
- MITM alerts showed traffic routed through an attacker-controlled path.
- DNS spoofing alerts showed domains resolving to the attacker IP address.
- The attack-chain alert connected multiple events into one related intrusion sequence.

## MITRE ATT&CK Mapping

| Attack Stage | MITRE Technique |
|---|---|
| ARP Spoofing | T1557.002 - ARP Cache Poisoning |
| Man-in-the-Middle | T1557 - Adversary-in-the-Middle |
| Cleartext Credential Exposure | T1557 - Adversary-in-the-Middle |
| DNS Spoofing / Poisoning | T1557 - Adversary-in-the-Middle |
| Attack Chain | T1557, T1557.002 |

## Skills Practiced

- Wazuh log ingestion
- Windows agent configuration
- Custom Wazuh rule creation
- Network attack analysis
- MITRE ATT&CK mapping
- SOC-style investigation and reporting

## Report

The full project report is included in this repository:

`Network-Attack-Analysis.pdf`

## Disclaimer

This project was created for educational and defensive security learning purposes in a controlled SOC lab environment. The log file used in this project was simulated.
