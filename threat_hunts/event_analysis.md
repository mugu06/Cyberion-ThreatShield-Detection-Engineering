# Event Analysis Findings

## Event ID 4769

Description:
Kerberos Service Ticket Request

Observation:
Multiple Kerberos service ticket requests were observed within the dataset.

Relevant Fields:
- Service Name
- Ticket Encryption Type
- Target User Name
- Logon GUID

MITRE ATT&CK:
T1558.003 (Kerberoasting)

Status:
Observed

---

## Event ID 4724

Description:
Password Reset Attempt

Observation:
Password reset activity was identified involving domain accounts.

Relevant Fields:
- Subject User Name
- Target User Name
- Target SID

MITRE ATT&CK:
T1484.001

Status:
Observed

---

## Event ID 4662

Description:
Directory Service Access

Observation:
Directory Service access events were identified.

Relevant Fields:
- Subject User Name
- Object Type
- Access Mask
- Operation Type

MITRE ATT&CK:
T1003.006 (DCSync Related Activity)

Status:
Observed

---

## Event ID 5140

Description:
Network Share Access

Observation:
No relevant Event ID 5140 logs were identified within the collected dataset.

MITRE ATT&CK:
T1552.001

Status:
Not Observed
