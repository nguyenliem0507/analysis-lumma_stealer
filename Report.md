# Detailed Malware Analysis Report: LummaC2 Stealer

**Date:** March 31, 2026  
**Analyst:** `Nguyễn Ngọc Liêm`  
**Sample Name:** `lumma-stealer.exe`  
**Malware Family:** LummaC2 (Infostealer)  
**Build Date:** 2023-11-28  

---

## 1. Introduction
The purpose of this report is to document the behavior of a LummaC2 Stealer sample. LummaC2 is a notorious Information Stealer that targets sensitive data such as browser cookies, login credentials, cryptocurrency wallets, and system information.

## 2. Static Analysis (Code & Strings)
Using **FLOSS (FireEye Labs Obfuscated String Solver)**, 31 stack strings were de-obfuscated. These strings provided critical insights into the malware's identity and configuration.

### Key Findings:
*   **Version Identification:** The strings explicitly mentioned `LummaC2` and a build timestamp of `2023-11-28`.
*   **Command & Control (C2) Syntax:** Hardcoded parameters such as `act=life`, `act=send_message`, and `ver=4.0` were identified, which are characteristic of LummaC2’s communication protocol.
*   **Targeted Data:** Strings related to browser paths (Chrome, Edge) and credential storage files (`Login Data`, `Cookies`) were detected.

## 3. Dynamic Analysis (System Behavior)
The sample was executed in an isolated Windows 10 environment while being monitored by **Process Monitor (Procmon)** and **Process Explorer**.

### Execution Flow:
1.  **Process Creation:** The main process `lumma-stealer.exe` (PID: 6688) was launched.
2.  **Self-Injection Attempt:** The parent process spawned a child process with the same name (`lumma-stealer.exe`, PID: 9696).
3.  **Anti-Analysis Trigger:** The malware queried `C:\Windows\System32\wow64log.dll`. This is a known "Heaven's Gate" technique used to detect if the malware is being debugged or monitored in a 64-bit environment.
4.  **Process Crash:** Immediately after the child process creation, the Windows Error Reporting process (`WerFault.exe`, PID: 9652) was triggered. 

**Conclusion:** The malware failed to complete its execution cycle. This "silent crash" is likely due to the C2 servers being offline, causing the malware to terminate after failing to receive an initial configuration (heartbeat).

## 4. Network Analysis (Traffic Inspection)
Despite the process crash, **Wireshark** captured significant outbound network activity initiated during the startup phase.

### DNS Query Results:
The malware attempted to resolve multiple domains associated with its C2 infrastructure:
*   `wriggleregisterycos.pw` -> **NXDOMAIN** (No such name)
*   `tirechinecarpett.pw` -> **Resolved to IP 40.91.x.x**, but followed by `ICMP Destination Unreachable`.
*   `musclefarelongea.pw` -> **NXDOMAIN**

### Analysis of Traffic:
The prevalence of `NXDOMAIN` responses confirms that the attacker's infrastructure for this specific 2023 build has been decommissioned. The malware's inability to establish a TCP/HTTPS handshake explains why no data exfiltration occurred during the capture session.

## 5. Indicators of Compromise (IOCs)
The following artifacts were identified as unique indicators of this malware sample.

### Sample File Hashes
Below is a screenshot of the computed MD5 and SHA256 hashes for the analyzed `lumma-stealer.exe` file:

![MD5 and SHA256 Hashes of lumma-stealer.exe](Screenshots/hashfile.jpg)

### Network IOCs
| Category | Value | Description |
| :--- | :--- | :--- |
| **C2 Domain** | `wriggleregisterycos.pw` | Primary C2 server |
| **C2 Domain** | `tirechinecarpett.pw` | Secondary C2 server |
| **C2 Domain** | `shivering-tight.shop` | Static C2 Domain |

### Behavioral IOCs
| Category | Value | Description |
| :--- | :--- | :--- |
| **User-Agent** | `Mozilla/5.0...` | Hardcoded Bot Communication Agent |
| **Registry Path** | `HKLM\...\wow64log.dll` | Anti-Analysis Check Artifact |
| **Trigger** | `WerFault.exe` | Indicator of injection failure |

## 6. Final Conclusion
The analyzed sample is a confirmed **LummaC2 Stealer**. While the malware remains potent in its design—employing obfuscation (stack strings) and evasion (Heaven's Gate)—it is currently **inactive** due to the teardown of its C2 servers. 

For an organization, this sample would be blocked by modern EDR/Antivirus solutions. However, the techniques used (process hollowing and DNS beaconing) highlight the importance of monitoring for unusual `WerFault.exe` activity and unauthorized DNS queries to `.pw` or `.shop` TLDs.

---
