# Threat Hunt Report 01: Kerberos Service Ticket Activity

## Hunt Hypothesis

An attacker may request Kerberos service tickets for service accounts to perform credential attacks.

## Data Source

- Windows Security Event Logs
- Event ID 4769

## Investigation Steps

1. Reviewed Kerberos Service Ticket events.
2. Examined account information.
3. Analyzed ticket encryption details.
4. Checked activity timing and frequency.

## Findings

Multiple Event ID 4769 records were observed.

Relevant Fields:
- Target User Name
- Service Name
- Ticket Encryption Type
- Logon GUID

## MITRE ATT&CK

T1558.003 - Kerberoasting

## Conclusion

Kerberos ticket activity was successfully identified and documented for further monitoring and threat detection development.