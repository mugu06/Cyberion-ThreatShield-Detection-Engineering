# MITRE ATT&CK Mapping

| Activity | Technique ID | Technique Name |
|-----------|-------------|---------------|
| User Enumeration | T1087.002 | Domain Account Discovery |
| Credential Discovery | T1552.001 | Unsecured Credentials |
| Kerberoasting | T1558.003 | Kerberoasting |
| Password Reset Abuse | T1484.001 | Domain Policy Modification |
| DCSync | T1003.006 | DCSync |
| Account Creation | T1136 | Create Account |
| Account Deletion | T1531 | Account Access Removal |
| Group Membership Changes | T1098 | Account Manipulation |
| SMB Share Access | T1021.002 | SMB/Windows Admin Shares |
| Privileged Logon | T1078 | Valid Accounts |
| PowerShell Execution | T1059.001 | PowerShell |
| Service Installation | T1543.003 | Windows Service |
| Failed Logons | T1110 | Brute Force |
| Security Log Clearing | T1070.001 | Clear Windows Event Logs |

## Detection Coverage Summary

- Total Sigma Rules: 16
- MITRE Techniques Covered: 14
- Threat Hunts Planned: 3
- Incident Response Playbooks Planned: 3

## Evidence-Based Findings

Observed Events:
- 4769 Kerberos Service Ticket Request
- 4724 Password Reset Attempt
- 4662 Directory Service Access

Dataset Limitations:
Certain Sigma rules were developed as proactive detection content and were not directly observed within the analyzed EVTX dataset.