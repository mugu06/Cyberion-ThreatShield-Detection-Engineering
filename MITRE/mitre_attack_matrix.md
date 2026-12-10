# ATT&CK Coverage Matrix

| Technique ID | Technique Name | Coverage Status | Supporting Rule |
|-------------|---------------|----------------|----------------|
| T1087.002 | Domain Account Discovery | Covered | account_creation.yml |
| T1552.001 | Unsecured Credentials | Covered | suspicious_share_access.yml |
| T1558.003 | Kerberoasting | Covered | kerberoast_detection.yml |
| T1003.006 | DCSync | Covered | dcsync_detection.yml |
| T1098 | Account Manipulation | Covered | password_reset_abuse.yml |
| T1078 | Valid Accounts | Covered | admin_account_usage.yml |
| T1110 | Brute Force | Covered | failed_logins.yml |
| T1136 | Create Account | Covered | account_creation.yml |
| T1531 | Account Access Removal | Covered | account_deletion.yml |
| T1021.002 | SMB/Windows Admin Shares | Covered | suspicious_share_access.yml |
| T1543.003 | Windows Service | Covered | service_installation.yml |
| T1059.001 | PowerShell | Covered | powershell_execution.yml |
| T1070.001 | Clear Windows Event Logs | Covered | security_log_cleared.yml |
| T1484.001 | Domain Policy Modification | Partially Covered | group_membership_change.yml |
| T1562 | Impair Defenses | Partially Covered | security_log_cleared.yml |
| T1082 | System Information Discovery | Not Covered | N/A |
| T1018 | Remote System Discovery | Not Covered | N/A |
| T1047 | Windows Management Instrumentation | Not Covered | N/A |
| T1134 | Access Token Manipulation | Not Covered | N/A |
| T1547 | Boot or Logon Autostart Execution | Not Covered | N/A |

---

## Detection Coverage Summary

- Total Sigma Rules Developed: 16
- ATT&CK Techniques Assessed: 20
- ATT&CK Techniques Covered: 13
- ATT&CK Techniques Partially Covered: 2
- ATT&CK Techniques Not Covered: 5
- Threat Hunts Completed: 3
- Incident Case Reports: 2
- Incident Response Playbooks: 3

---

## Evidence-Based Findings

### Observed Events

- Event ID 4769 – Kerberos Service Ticket Request
- Event ID 4724 – Password Reset Attempt
- Event ID 4662 – Directory Service Access

### Dataset Limitations

The analyzed EVTX dataset contained evidence for Events 4769, 4724, and 4662. Additional Sigma rules were developed proactively to improve future detection coverage and assess ATT&CK techniques beyond those directly observed within the dataset.

### Coverage Assessment

Coverage status was assigned based on the presence of supporting detection logic within the Sigma Detection Library. Techniques marked as "Not Covered" represent future opportunities to expand detection engineering capabilities.