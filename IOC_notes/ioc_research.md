# Indicators of Compromise (IOC) Research Notes

## Kerberoasting Activity

Associated Events:
- Event ID 4769

Potential Indicators:
- High volume Kerberos Service Ticket requests
- Requests targeting service accounts
- Unusual ticket encryption activity

MITRE ATT&CK:
T1558.003

---

## Unauthorized Password Resets

Associated Events:
- Event ID 4724

Potential Indicators:
- Administrative password reset events
- Unexpected account modifications
- Resets involving privileged accounts

MITRE ATT&CK:
T1484.001

---

## Directory Replication Abuse (DCSync)

Associated Events:
- Event ID 4662

Potential Indicators:
- Directory Service Access activity
- Replication-related permissions usage
- Unexpected object access patterns

MITRE ATT&CK:
T1003.006

---

## General Windows Security Monitoring

Relevant Event IDs:

- 4624 Successful Logon
- 4625 Failed Logon
- 4672 Privileged Logon
- 4720 Account Creation
- 4726 Account Deletion
- 4740 Account Lockout
- 5140 Network Share Access

Purpose:
Support future detection engineering and threat hunting initiatives.