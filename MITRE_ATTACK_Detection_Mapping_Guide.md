# MITRE ATT&CK Detection Mapping Home Lab Guide

**Practical Detection Coverage Mapping for SOC Analysts**  
Version 1.0 | August 2026

---

## 1. Overview & Objectives

This guide focuses on **mapping detections to the MITRE ATT&CK framework**. After building telemetry sources (Sysmon, Windows Event Logs, Wazuh) and generating activity with Atomic Red Team, the next professional step is to systematically record which techniques you can actually detect.

**Primary Goals:**
- Understand the ATT&CK matrix structure relevant to SOC work
- Map existing telemetry and detections to specific techniques
- Use Atomic Red Team results to validate coverage
- Maintain a simple detection coverage matrix
- Visualise coverage (ATT&CK Navigator style)
- Produce portfolio-ready evidence of detection engineering practice

**Why this matters for SOC roles:**
- Employers increasingly expect analysts to speak the language of ATT&CK
- Mapping detections shows proactive detection engineering ability
- It turns isolated labs into a coherent capability narrative
- Useful for gap analysis and prioritising new detection work

---

## 2. Recommended Lab Context

This mapping exercise uses the labs you have already built:

| Lab Component | Contribution to Mapping |
|---------------|-------------------------|
| **Sysmon** | High-fidelity process, network, DNS, file telemetry |
| **Windows Event Logs** | Authentication, account management, basic process events |
| **Wazuh SIEM** | Centralised alerts and rule-based detections |
| **Atomic Red Team** | Controlled generation of technique activity for validation |
| **Active Directory** | Realistic identity and authentication context |
| **Wireshark** | Network visibility for relevant techniques |

---

## 3. Core ATT&CK Concepts for Mapping

### Key Components
- **Tactics** – the adversary’s tactical goal (e.g. Execution, Persistence, Credential Access)
- **Techniques** – how the goal is achieved (e.g. T1059.001 PowerShell)
- **Sub-techniques** – more specific variations
- **Data Sources / Data Components** – what telemetry is required to detect the technique
- **Detections** – your actual rules, analytics, or manual investigation capability

### Priority Tactics for a SOC Lab
Focus first on techniques that appear frequently in real investigations and that your current telemetry can support:

- Execution
- Persistence
- Privilege Escalation
- Defence Evasion
- Credential Access
- Discovery
- Lateral Movement
- Command and Control

---

## 4. Practical Mapping Workflow

### Step 1 – Inventory Your Telemetry
List what you can currently collect:

| Data Source | Available? | Notes |
|-------------|------------|-------|
| Process Creation (command line) | Yes (Sysmon ID 1) | Strong |
| Network Connection | Yes (Sysmon ID 3) | Strong |
| DNS Query | Yes (Sysmon ID 22) | Strong |
| Authentication / Logon | Yes (Security 4624/4625) | Strong |
| Account & Group Changes | Yes (Security 4720 etc.) | Good |
| File Creation | Yes (Sysmon ID 11) | Good |
| Registry | Partial (Sysmon) | Moderate |
| PowerShell Script Block | Optional (if enabled) | Valuable |

### Step 2 – Select Techniques to Map
Start with techniques you have already exercised with Atomic Red Team or that naturally appear in your labs:

Examples:
- T1082 – System Information Discovery
- T1033 – System Owner/User Discovery
- T1087 – Account Discovery
- T1059.001 – PowerShell
- T1003 – OS Credential Dumping (careful validation only)
- T1053 – Scheduled Task/Job
- T1547.001 – Registry Run Keys
- T1021 – Remote Services (RDP/SMB related)

### Step 3 – Record Detection Status
For each technique create a simple record:

| Field | Example |
|-------|---------|
| Technique ID | T1033 |
| Technique Name | System Owner/User Discovery |
| Data Sources Used | Process Creation (Sysmon) |
| Detection Method | Wazuh rule / manual review / planned |
| Validation Method | Atomic Red Team test |
| Status | Detected / Partially Detected / Not Detected |
| Notes | Full command line visible; no dedicated alert yet |

### Step 4 – Maintain a Coverage Matrix
Keep a living table (spreadsheet or markdown):

| Technique | Tactic | Telemetry | Detection Exists? | Validated with ART? | Notes |
|-----------|--------|-----------|-------------------|---------------------|-------|
| T1082 | Discovery | Sysmon 1 | Partial | Yes | Visible in logs |
| T1033 | Discovery | Sysmon 1 | Partial | Yes | whoami clearly logged |
| T1059.001 | Execution | Sysmon 1 + PS logs | Partial | Yes | Needs dedicated rule |

### Step 5 – Visualise (Optional but Powerful)
- Use the free MITRE ATT&CK Navigator
- Create a layer that colours techniques according to your coverage (e.g. green = detected, yellow = telemetry only, red = gap)
- Export the layer JSON or a screenshot for your portfolio

---

## 5. Suggested Mapping Exercises

1. **Map all discovery techniques** you have already run with Atomic Red Team.
2. Take one technique (e.g. T1059.001) and write a full detection mapping entry including data sources, logic idea, and validation result.
3. Identify three high-value techniques you cannot currently detect and note what telemetry or rules would be required.
4. Create a simple ATT&CK Navigator layer reflecting your current lab coverage.
5. Review a Wazuh alert (if available) and map the triggered rule back to one or more ATT&CK techniques.

---

## 6. Portfolio Documentation Tips

Strong portfolio artefacts for this lab include:

- A clean coverage matrix (even if only 8–12 techniques)
- Before/after screenshots of ATT&CK Navigator
- One fully worked detection mapping example (technique → telemetry → rule idea → validation)
- Short reflection on the biggest coverage gaps and next priorities

This demonstrates structured detection engineering thinking rather than just “I ran some tools”.

---

## 7. Next Steps

- Expand the matrix as you test more Atomic Red Team techniques
- Write new Wazuh rules for techniques that currently have telemetry but no alert
- Re-test after adding rules and update the coverage status
- Link the mapping work back to real alert triage practice
- Keep the matrix under version control in your GitHub portfolio

---

## 8. References

- MITRE ATT&CK: https://attack.mitre.org
- ATT&CK Navigator: https://mitre-attack.github.io/attack-navigator/
- Atomic Red Team technique pages
- Your existing Sysmon, Wazuh, Windows Event Log, and Atomic Red Team lab documentation
- MITRE Engenuity / Center for Threat-Informed Defense resources

---

**Document prepared for practical detection engineering and SOC skill development.**
