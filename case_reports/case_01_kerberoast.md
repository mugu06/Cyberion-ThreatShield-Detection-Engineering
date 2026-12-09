# Incident Case Report 01: Kerberos Service Ticket Activity

## Incident Summary

During log analysis, multiple Event ID 4769 records were identified within Windows Security Logs.

## Severity

Medium

## Data Source

- Windows Security Event Logs
- Event ID 4769

## MITRE ATT&CK

T1558.003 - Kerberoasting

## Investigation

The investigation focused on Kerberos Service Ticket Request activity.

Reviewed Fields:

- Target User Name
- Service Name
- Ticket Encryption Type
- Logon GUID

## Impact Assessment

Kerberos ticket abuse may be leveraged by attackers to obtain service account credentials.

## Detection

Sigma Rule:

- kerberoast_detection.yml

## Recommendations

- Monitor high-volume TGS requests
- Review service account permissions
- Enforce strong passwords for service accounts

## Conclusion

Kerberos authentication activity was successfully investigated and documented.