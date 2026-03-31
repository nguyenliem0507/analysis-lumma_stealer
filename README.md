# LummaC2 (Lumma Stealer) Malware Analysis Project

## 📝 Executive Summary
This project provides a detailed technical analysis of a **LummaC2 (Lumma Stealer)** malware sample (Build Date: 2023-11-28). The analysis covers the full lifecycle from static string de-obfuscation to dynamic behavior monitoring and network traffic inspection within a controlled sandbox environment.

## 🛠 Analysis Environment & Tools
*   **Environment:** Isolated Windows 10 Virtual Machine (VMware)
*   **Static Analysis:** FLOSS (FireEye Labs Obfuscated String Solver)
*   **Dynamic Analysis:** Process Monitor (Procmon), Process Explorer
*   **Network Analysis:** Wireshark

---

## 🔍 Phase 1: Static Analysis
Using **FLOSS**, I successfully extracted 31 de-obfuscated "stack strings" that revealed the core identity and command structure of the malware:
*   **Malware Family:** LummaC2
*   **Build Version:** 2023-11-28
*   **C2 Communication Parameters:** `act=life`, `act=recive_message`, `act=send_message`, `ver=4.0`
*   **Attribution:** Associated with Telegram handle `@lummanowork`.

---

## ⚙️ Phase 2: Dynamic Behavioral Analysis
Observations via **Procmon** and **Process Explorer** provided insights into the malware's execution flow:
*   **Anti-Analysis/Evasion:** The sample attempted to access `C:\Windows\System32\wow64log.dll`, a known technique to detect 32-bit/64-bit translation layers (Heaven's Gate) or monitoring tools.
*   **Process Injection & Failure:** The parent process `lumma-stealer.exe (PID: 6688)` spawned a child process `(PID: 9696)`, which immediately triggered `WerFault.exe` (Windows Error Reporting). 
*   **Finding:** The malware encountered a critical error or self-terminated, likely due to the Command & Control (C2) infrastructure being unreachable, preventing the final stage of data exfiltration.

---

## 🌐 Phase 3: Network Analysis
**Wireshark** logs confirmed the malware's attempts to establish external communication despite the local process crash:
*   **DNS Queries:** Multiple queries were observed targeting various `.pw` and `.shop` domains.
*   **Targeted Domains:**
    *   `wriggleregisterycos.pw`
    *   `tirechinecarpett.pw`
    *   `musclefarelongea.pw`
    *   `fanlumpactiras.pw`
*   **Analysis:** The DNS responses returned `No such name` (NXDOMAIN) or `Destination Unreachable`, indicating that the C2 infrastructure for this specific build has been decommissioned or taken down.

---

## 🛡️ Indicators of Compromise (IOCs)
The following indicators were extracted during the analysis:

| Category | Indicator | Description |
| :--- | :--- | :--- |
| **Network (C2)** | `tirechinecarpett.pw` | Command & Control Domain |
| **Network (C2)** | `musclefarelongea.pw` | Command & Control Domain |
| **Network (C2)** | `frequentlydecide.shop`| Static C2 Domain |
| **User-Agent** | `Mozilla/5.0...` | Hardcoded Bot Communication Agent |
| **Registry** | `HKLM\...\wow64log.dll` | Anti-Analysis Check Artifact |
| **Artifact** | `WerFault.exe` | Indicator of injection/execution failure |

---

## 📂 Repository Structure
*   `/Screenshots`: Visual evidence of Procmon logs, Wireshark traffic, and Process Tree.
*   `IOCs.txt`: Plain text list of all extracted indicators for easy consumption.
*   `Report.md`: Full technical write-up of the analysis.

---

## ⚠️ Disclaimer
**For educational and research purposes only.** This repository contains logs and analysis of live malware. No malicious binaries are hosted here. Always perform analysis in a secure, isolated sandbox environment.