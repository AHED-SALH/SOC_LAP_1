# SOC Incident Investigation Report
## Network Traffic Analysis & Malware Investigation

| Field | Details |
|---|---|
| Project Type | SOC Investigation / Incident Response |
| Analysis Tools | Wireshark, VirusTotal, Static Malware Analysis Tools |
| Investigation Status | Completed |
| Analyst | Ahad Saleh Al-khayati |
| Date | 2026-11-19, 10:47 PM |

---

## 1. Executive Summary

This investigation focuses on analyzing suspicious network traffic captured in a PCAP file to identify potential malicious activity and determine whether a compromised endpoint communicated with suspicious external infrastructure.

During the investigation, several suspicious network activities were identified, including communication with a potentially malicious IP address and the transfer of executable files to the victim machine.

The extracted executable files were further investigated using SHA-256 hashing, VirusTotal, and static malware analysis techniques.

The analysis revealed multiple indicators associated with potentially malicious files and suspicious network behavior.

---

## 2. Investigation Objectives

The main objectives of this investigation were:

- Analyze network traffic using Wireshark.
- Identify suspicious IP addresses and network connections.
- Investigate potentially malicious file transfers.
- Extract executable files transferred to the victim machine.
- Calculate SHA-256 hashes for extracted files.
- Analyze file reputation using VirusTotal.
- Perform static malware analysis.
- Identify Indicators of Compromise (IOCs).
- Provide recommendations for detection and mitigation.

---

## 3. Environment & Tools

| Tool | Purpose |
|---|---|
| Wireshark | Network traffic analysis |
| VirusTotal | File reputation and threat intelligence |
| SHA-256 | File integrity and identification |
| Static Analysis Tools | Executable file investigation |

---

## 4. Network Traffic Analysis

### 4.1 PCAP Investigation

The provided PCAP file was analyzed using Wireshark to identify suspicious communication patterns.

The investigation focused on:

- Unusual external connections.
- Suspicious source and destination IP addresses.
- HTTP/HTTPS communication.
- Executable file transfers.
- Potential command-and-control communication.

### 4.2 Suspicious Network Indicators

| Indicator | Value |
|---|---|
| Suspicious IP Address | `62.173.142.148` |
| Protocol | HTTP |
| Destination Port | `80` |

### 4.3 File Transfer Investigation

During packet analysis, executable files were identified and extracted from the network traffic.

The extracted files were preserved for further investigation.

---

## 5. Malware Analysis

### 5.1 Extracted Files

The following files were extracted from the PCAP investigation:

| File Name | File Type | SHA-256 |
|---|---|---|
| `login` | PHP | `847b4ad90b1daba2d9117a8e05776f3f902dda593fb1252289538acf476c4268` |
| `resources` | DLL | `2597322a49a6252445ca4c8d713320b238113b3b8fd8a2d6fc1088a5934cee0e` |

### 5.2 VirusTotal Analysis

The extracted files were submitted to VirusTotal for reputation analysis.

| File Name | Detection Count | Classification |
|---|---:|---|
| `login` | 32 | Malicious |
| `resources` | 57 | Malicious |

**Analysis:**

VirusTotal results indicated that multiple security engines identified the analyzed files as potentially malicious.

These detection results support further investigation but should be interpreted alongside additional technical evidence.

### 5.3 Static Malware Analysis

Static analysis was performed to investigate the structure and characteristics of the extracted files.

The following characteristics were examined:

- Imported libraries (DLL Imports).
- Exported functions.
- Suspicious API calls.
- PE file structure.
- Compilation information.
- Potential obfuscation indicators.
- Other suspicious executable characteristics.

**Technical Findings:**

[Document actual findings here, including suspicious API names, unusual imports/exports, and other observations.]

---

## 6. Indicators of Compromise (IOCs)

The following indicators were identified during the investigation:

| IOC Type | Indicator | Description |
|---|---|---|
| IP Address | `62.173.142.148` | Suspicious external IP address |
| SHA-256 | `2597322a49a6252445ca4c8d713320b238113b3b8fd8a2d6fc1088a5934cee0e` | Extracted DLL file |
| Filename | `resources` | Suspicious extracted file |

---

## 7. Incident Timeline

| Sequence | Activity | Description |
|---:|---|---|
| 1 | Initial Communication | Suspicious network connection identified |
| 2 | File Transfer | Executable file transferred |
| 3 | File Extraction | Files extracted from PCAP |
| 4 | Hash Calculation | SHA-256 hashes calculated |
| 5 | Threat Intelligence | VirusTotal investigation |
| 6 | Static Analysis | Suspicious PE characteristics investigated |

---

## 8. Recommendations

Based on the investigation, the following actions are recommended:

1. Investigate and isolate potentially compromised endpoints.
2. Block confirmed malicious IP addresses and domains.
3. Search the environment for matching SHA-256 hashes.
4. Perform endpoint forensic analysis.
5. Review firewall, proxy, and endpoint security logs.
6. Monitor suspicious outbound connections.

---

## 9. Conclusion

The investigation identified suspicious network activity and files transferred to the victim machine.

Further investigation of the extracted files using VirusTotal and static analysis revealed multiple indicators associated with potentially malicious behavior.

The collected evidence provides a foundation for incident response, threat hunting, and further forensic investigation.

---

## 10. Evidence & References

| Evidence ID | Description |
|---|---|
| E-01 | Wireshark PCAP analysis |
| E-02 | Suspicious network communication |
| E-03 | Extracted files and SHA-256 hashes |
| E-04 | VirusTotal analysis reports |
| E-05 | Static malware analysis screenshots |

---

**Disclaimer:** This project was conducted for educational and cybersecurity research purposes in a controlled analysis environment.
