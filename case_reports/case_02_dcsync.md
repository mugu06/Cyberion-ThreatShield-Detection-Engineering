# Incident Case Report 02: Directory Service Access Investigation

## Incident Summary

Directory Service Access events were identified during security log analysis.

## Severity

High

## Data Source

- Windows Security Event Logs
- Event ID 4662

## MITRE ATT&CK

T1003.006 - DCSync

## Investigation

The investigation focused on Active Directory object access activity.

Reviewed Fields:

- Subject User Name
- Object Type
- Object Name
- Access Mask

## Impact Assessment

Misuse of directory replication permissions can expose sensitive Active Directory credential information.

## Detection

Sigma Rule:

- dcsync_detection.yml

## Recommendations

- Monitor directory replication activity
- Limit privileged account access
- Review Active Directory permissions regularly

## Conclusion

Directory Service Access events were documented and analyzed for potential credential access risks.
