# MITRE ATT&CK Detection Mapping Lab Report

**Structured Detection Coverage Analysis for SOC Skills**

| Field | Details |
|-------|---------|
| **Author** | Thomas Christoforidis |
| **Role Target** | Junior SOC Analyst / Cyber Security Analyst |
| **Date** | August 2026 |
| **Focus** | Mapping lab telemetry and detections to MITRE ATT&CK |

---

## 1. Executive Summary

Practical MITRE ATT&CK detection mapping against the home lab. Telemetry from Sysmon, Windows Event Logs, Wazuh, and Atomic Red Team used to evaluate visibility and detection coverage for selected techniques.

---

## 2. Evidence – Telemetry Inventory

| Data Source | Status | Strength |
|-------------|--------|----------|
| Sysmon Process Creation (ID 1) | Available | High – full command line |
| Sysmon Network Connection (ID 3) | Available | High |
| Sysmon DNS Query (ID 22) | Available | High |
| Security Logon (4624/4625) | Available | High |
| Account Management events | Available | Good |
| PowerShell Script Block (4104) | Available | High |
| Wazuh rule-based alerting | Available | Depends on rules |

---

## 3. Evidence – Coverage Matrix (Sample)

| Technique ID | Name | Tactic | Telemetry | Detection Status | Validated with ART? |
|--------------|------|--------|-----------|------------------|---------------------|
| T1082 | System Information Discovery | Discovery | Sysmon 1 | Partial | Yes |
| T1033 | System Owner/User Discovery | Discovery | Sysmon 1, 4688 | Partial | Yes |
| T1087 | Account Discovery | Discovery | Sysmon 1 | Partial | Yes |
| T1016 | System Network Config Discovery | Discovery | Sysmon 1 | Partial | Yes |
| T1059.001 | PowerShell | Execution | Sysmon 1 + 4104 | Detected (custom rule) | Yes |
| T1110 | Brute Force | Credential Access | Security 4625 | Detected (threshold logic) | Lab simulated |

**Status definitions:**
- **Detected** – Dedicated rule exists and validated
- **Partial** – Strong telemetry; no dedicated high-confidence alert yet
- **Gap** – Insufficient telemetry or no reliable detection path

---

## 4. Evidence – Case Study T1033

| Item | Detail |
|------|--------|
| Technique | T1033 – System Owner/User Discovery |
| Test | whoami /all via Atomic Red Team / manual |
| Sysmon Event ID 1 | Image=whoami.exe, CommandLine=whoami /all, Parent=powershell.exe |
| Security 4688 | Present |
| Wazuh alert | No dedicated rule at time of initial test |
| Final status | Partial → candidate for command-line rule |

---

## 5. Evidence – Detection Improvements Made

| Technique | Action Taken | Result |
|-----------|--------------|--------|
| T1059.001 | Custom Wazuh rule for -enc PowerShell | Status → Detected |
| T1110 | Threshold logic on 4625 | Status → Detected (lab) |

---

## 6. Conclusion

ATT&CK mapping completed with inventory, coverage matrix, validation evidence, and clear gap-to-rule path demonstrated.

---

**End of Report**
