# Endpoint & Network Threat Detection Lab

**Tools:** Wazuh SIEM + Wireshark  
**Environment:** VirtualBox  
**MITRE ATT&CK:** T1078, T1548.003

---

## Project Documentation

[Click here to view full project report](Wazuh-Wireshark-Detection-Lab.pdf)

---

## Scenario

Built a local Wazuh SIEM environment, deployed a Windows endpoint agent, monitored live security telemetry, and complemented findings with Wireshark network traffic analysis.

---

## Part 1 — Wazuh Endpoint Detection

Setup:
- Deployed Wazuh using VirtualBox OVA
- Configured Windows endpoint agent: DESKTOP-7JVDKNA
- Monitored live telemetry — generated 94 real alerts

Threats Detected:

| MITRE ID | Technique | Detail |
|----------|-----------|--------|
| T1078 | Valid Accounts | PAM login anomalies detected |
| T1548.003 | Privilege Escalation | Unauthorized Sudo to ROOT execution |

---

## Part 2 — Wireshark Network Analysis

- Analyzed malware PCAP file in Wireshark
- Identified suspicious traffic from IP 10.2.28.88
- Performed protocol hierarchy analysis
- Mapped conversation flows to identify C2 communication patterns

---

## Tools

Wazuh SIEM | Wireshark | VirtualBox | MITRE ATT&CK | Windows Event Monitoring
