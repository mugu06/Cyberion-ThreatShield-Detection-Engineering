# Threat Hunt Report 02: Password Reset Activity

## Hunt Hypothesis

An attacker with elevated privileges may attempt to reset passwords for user accounts.

## Data Source

- Windows Security Event Logs
- Event ID 4724

## Investigation Steps

1. Reviewed password reset events.
2. Identified the initiating account.
3. Identified the affected account.
4. Validated account relationships.

## Findings

Password reset activity was observed.

Relevant Fields:
- Subject User Name
- Target User Name
- Target SID

## MITRE ATT&CK

T1484.001

## Conclusion

User account password reset events were identified and documented as a potential privilege misuse scenario.