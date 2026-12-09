# Threat Hunt Report 03: Directory Service Access Investigation

## Hunt Hypothesis

An attacker with elevated permissions may access directory replication functions to obtain credential information.

## Data Source

- Windows Security Event Logs
- Event ID 4662

## Investigation Steps

1. Reviewed Directory Service Access events.
2. Identified involved accounts.
3. Examined object access operations.
4. Investigated access permissions.

## Findings

Directory Service Access events were observed involving privileged accounts.

Relevant Fields:
- Subject User Name
- Object Type
- Access Mask
- Operation Type

## MITRE ATT&CK

T1003.006

## Conclusion

Directory Service access activity was detected and documented for active directory monitoring use cases.