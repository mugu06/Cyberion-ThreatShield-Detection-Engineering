# Cyberion ThreatShield - Detection Engineering & Threat Hunting Platform

## Overview

Cyberion ThreatShield is a Detection Engineering and Threat Hunting project focused on improving Security Operations Center (SOC) visibility through Windows Security Event Log analysis, Sigma rule development, MITRE ATT&CK mapping, incident investigation, and response planning.

The project utilizes Windows Security telemetry generated during the Nexora Active Directory Red Team Simulation to identify, investigate, and document potential security incidents.

---

## Objectives

- Analyze Windows Security Event Logs
- Develop Sigma Detection Rules
- Perform Threat Hunting Investigations
- Map Findings to MITRE ATT&CK
- Create Incident Response Playbooks
- Assess Detection Coverage

---

## Dataset

Primary Dataset: nexora_attack_logs.evtx

## Source:

- Nexora Systems Active Directory Red Team Simulation

### Observed Event IDs:

- 4769 – Kerberos Service Ticket Request
- 4724 – Password Reset Attempt
- 4662 – Directory Service Access

---

## Project Structure

```text
Cyberion-ThreatShield-Detection-Engineering
│
├── case_reports
├── datasets
├── IOC_notes
├── MITRE
├── playbooks
├── report
├── screenshots
├── sigma_rules
├── threat_hunts
└── README.md
```
# Deliverables

## Detection Engineering
- 16 Sigma Detection Rules
- Detection Coverage Assessment

## Threat Hunting
- Kerberos Activity Investigation
- Password Reset Investigation
- Directory Service Access Investigation

## Incident Response
- Kerberoast Playbook
- Password Reset Playbook
- DCSync Playbook

## MITRE ATT&CK Mapping

Mapped Techniques Include:

- T1087.002 Domain Account Discovery
- T1552.001 Unsecured Credentials
- T1558.003 Kerberoasting
- T1003.006 DCSync
- T1098 Account Manipulation

# Key Findings

- Kerberos Service Ticket Activity (Event ID 4769)
- Password Reset Activity (Event ID 4724)
- Directory Service Access Activity (Event ID 4662)

Additional Sigma rules were developed to improve future detection coverage across Active Directory and Windows security monitoring use cases.

# Skills Demonstrated

- Detection Engineering
- Threat Hunting
- Windows Event Log Analysis
- Active Directory Security Monitoring
- Sigma Rule Development
- MITRE ATT&CK Mapping
- Incident Investigation
- Incident Response Planning

# Related Project

This project is the defensive blue-team continuation of the Nexora Systems Active Directory Red Team Simulation. Attack activity generated during the Red Team assessment was used as the basis for log analysis, Sigma rule development, threat hunting investigations, MITRE ATT&CK mapping, and incident response planning.

# Project Statistics

- Dataset Analyzed: 1 EVTX Dataset
- Security Events Investigated: 3
- Sigma Detection Rules Developed: 16
- Threat Hunt Reports: 3
- Incident Case Reports: 2
- Incident Response Playbooks: 3
- MITRE ATT&CK Techniques Mapped: 5

# Project Deliverables

- Cyberion_ThreatShield_Detection_Engineering_Report.pdf
- Cyberion_ThreatShield_Presentation.pptx
- Sigma Detection Rule Library
- Threat Hunt Reports
- Incident Case Reports
- Incident Response Playbooks
- Detection Coverage Assessment

# Author

Mugundhan

Cybersecurity Internship Project 